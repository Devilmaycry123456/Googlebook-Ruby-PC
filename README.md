# Ruby PC

![Ruby PC: Googlebook OS research for Ryzen 5 8400F, RTX 5070 and NVK](assets/banner.svg)

We’re working to run Googlebook OS (Ruby) natively on an AMD Ryzen 5 8400F desktop with a GeForce RTX 5070.

**The RTX 5070 passed both Vulkan compute tests on Linux.** Each test returned all 64 expected values. The next step is to verify the Android boot chain in a virtual machine, then test whether Android can load its own build of NVK.

## What ran on the PC

| Test | Result |
| --- | --- |
| Native diagnostic boot | UEFI started a custom Linux kernel based on Android Common Kernel. Nouveau recognized the RTX 5070. |
| GPU compute | With that kernel and Fedora userspace, Mesa’s NVK driver ran two offscreen Vulkan workloads on the physical GPU. The test did not drive the monitor. |
| Fedora Live, separate test | Nouveau drove the DisplayPort monitor. Firefox reported WebGL 2 through Mesa Zink and NVK. |

The Linux tests show that this GPU can run the compute workloads. They do not establish that Googlebook OS can render an Android desktop on the same hardware.

## Android work

The Android x86-64 build of NVK compiles. We still need to verify that Android’s standard Vulkan loader selects it and that it runs on the RTX 5070 without software rendering. The [roadmap](PLAN.md) separates driver loading, hardware execution and visible output.

## Project scope

Ruby PC is an independent compatibility experiment, not a Google product or a released port. This preview contains documentation and original artwork only. It includes no installer, system images, firmware, keys or proprietary binaries.
