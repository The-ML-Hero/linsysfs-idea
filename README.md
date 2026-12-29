# linsysfs: Add CPU topology, caches and NUMA nodes

<table><tr><td>

**TLDR:** Linux programs on FreeBSD cannot read the CPU layout, because linsysfs is
missing most of those files. For example, `lscpu` shows 0 cores. I want to add the
topology, cache and NUMA files, and I need advice on how to expose `topo_root`.

</td></tr></table>

This GSoC 2027 idea for FreeBSD is based on the "/sys/ emulation" entry on
[Warner Losh's idea page](https://wiki.freebsd.org/WarnerLosh/IdeaPage). I have
done some preliminary reading of the relevant source files for this project, and
this document contains my findings and my ideas on how to implement it.

All the experiments were done on my laptop (OS: Arch Linux), with FreeBSD 15.1
running in VirtualBox.

## Problem

Linux programs read the CPU layout from `/sys/devices/system/`. linsysfs has
almost none of those files, so `lscpu` on FreeBSD prints this:

|                          | FreeBSD 15.1 (VM)   | Arch Linux        |
| ------------------------ | ------------------- | ----------------- |
| Threads per core         | 0                   | 2                 |
| Cores per socket         | 0                   | 8                 |
| Sockets                  | 0                   | 1                 |
| L1 data / L1 instruction | not shown           | 256 KiB / 256 KiB |
| L2 / L3                  | not shown           | 4 MiB / 16 MiB    |
| NUMA nodes               | not shown           | 1                 |


`lscpu` is only an example. I use it as the test program because it reads most of these
files and prints them, but any Linux program that reads them has the same problem.
  
It can be seen that the cache information and NUMA nodes were not printed at all.
The VM has only 4 CPUs, so its numbers are not supposed to match the laptop, but
they should not be 0 either. This was with my PR (mentioned below) applied.

## Done so far (related to the idea)

- [PR #2662](https://github.com/freebsd/freebsd-src/pull/2662) adds `core_id`
  and `physical_package_id` (open, approved by kib). Like linprocfs, it reports
  every CPU as its own core in package 0.
- [Bug 302541](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=302541): a
  Linux signal handling bug I found by running `lscpu` as root.
- [PR #2688](https://github.com/freebsd/freebsd-src/pull/2688) a Linux signal handling bug.

## Main question

FreeBSD builds a tree of the CPU at boot called `topo_root`, but it is static in
`sys/x86/x86/mp_x86.c`, so linsysfs cannot read it. The same goes for the ID shifts.

The scheduler's `cpu_top` can be used from other files, but it has no core or
package IDs, leaves out a level where every group has one CPU, and merges cache
levels shared by the same CPUs, such as L1 and L2. On my VM it is a single group
of 4 CPUs, while `topo_root` has a separate core, L1 and L2 for each CPU.

**What's the best way to expose `topo_root` to linsysfs? Maybe a small lookup function
in `mp_x86.c`?**

## Plan

1. **Topology.** I would start with the four `topology/` files and fill them with
   the real values from `topo_root`. `thread_siblings` has to come first, because
   `lscpu` checks for it before it counts the cores. `core_id` needs one extra step:
   Linux numbers the cores inside each package, so I would keep only the
   `package shift - core shift` least significant bits of the core's `hwid`. When this
   is done, `lscpu` on my VM should show 1 thread per core, 4 cores per socket and
   1 socket, instead of all zeros.

2. **Caches.** The boot code already asks the CPU about each cache, but it only keeps
   the level and which CPUs share it. I would also retain the cache type, size, line size, associativity and number of sets, including the information for instruction caches. Then I would create the
   `cache/indexN/` directories from this, for both Intel and AMD. On successful completion
   `lscpu` should show the correct L1 data, L1 instruction, L2 and L3 sizes.

3. **NUMA.** FreeBSD already has the list of CPUs in each memory domain, so I would
   mostly have to create `node/nodeN/cpumap` and print it. Running `lscpu` should then show the correct  NUMA nodes and the CPUs belonging to each node.

I would use QEMU to test CPU topology and NUMA configurations that cannot be configured
through VirtualBox's standard settings. I would run the same `lscpu` binary on Linux and
FreeBSD VMs with the same settings, and both should show the same topology, cache and
NUMA lines.

**Scope**
- **Size:** I think this is a small project (90 hours). Does that seem OK?
- **In scope:** amd64, read-only.
- **If there is time:** `cpufreq/`.
- **Out of scope:** PCI, GPU, disks, cgroups, other architectures.

## What is missing

I traced `lscpu` on both systems. The table lists the topology, cache and NUMA
files it reads that exist on Linux. I left out others, such as `cpufreq/` and
`vulnerabilities/`.

| File                      | linsysfs                | Where FreeBSD has it                           |
| ------------------------- | ----------------------- | ---------------------------------------------- |
| **cpuN/topology/**        |                         |                                                |
| `core_id`                 | placeholder in PR #2662 | `topo_root`, CORE node, `hwid`, core bits only |
| `physical_package_id`     | placeholder in PR #2662 | `topo_root`, PKG node, `hwid`                  |
| `thread_siblings`         | no                      | `topo_root`, CORE node, `cpuset`               |
| `core_siblings`           | no                      | `topo_root`, PKG node, `cpuset`                |
| **cpuN/cache/indexN/**    |                         |                                                |
| `level`                   | no                      | `topo_root`, CACHE node, `subtype`             |
| `shared_cpu_map`          | no                      | `topo_root`, CACHE node, `cpuset`              |
| `id`                      | no                      | `topo_root`, CACHE node, `hwid`                |
| `type`                    | no                      | CPUID, read at boot but not kept               |
| `size`                    | no                      | CPUID, not kept                                |
| `coherency_line_size`     | no                      | CPUID, not kept                                |
| `ways_of_associativity`   | no                      | CPUID, not kept                                |
| `number_of_sets`          | no                      | CPUID, not kept                                |
| `physical_line_partition` | no                      | CPUID, not kept                                |
| **node/nodeN/**           |                         |                                                |
| `cpumap`                  | no                      | `cpuset_domain[]`, `vm_ndomains`               |

Three cases need extra care:

- If the CPU's ID layout has no separate core level, `topo_root` has no CORE
  node, so the PKG node has to be used instead.
- The L1 instruction cache is not in `topo_root` at all, because the probe code
  skips it. All of its values have to come from CPUID.
- The probe code reads CPUID on the boot CPU only and assumes the others are the
  same. On CPUs with two kinds of cores, the cache values have to be read on
  each CPU.

## How I checked this

- `strace -f -e trace=file lscpu` on Arch
- `ktrace -i -t n` and `kdump` on FreeBSD 15.1, with `lscpu` from Rocky Linux 9
- `sysctl kern.sched.topology_spec` for `cpu_top`
- A verbose boot, which prints the shifts, the APIC IDs and the `hwid` of each
  package and core. On my VM they match what the code does.
- The FreeBSD source for the last column of the table (the **Where FreeBSD has it**)

## AI use

I used AI to help trace the files, find where the values are kept, understand
unfamiliar code and proof read the writing. I ran all the experiments myself, and
checked what it told me against the output from my VM.
