# Ruby PC: roadmap to native Googlebook OS

**Target:** One x86-64 desktop with a Ryzen 5 8400F, an RTX 5070 and a DisplayPort monitor. The finish line is an interactive Android desktop rendered by the physical GPU after a cold boot.

## 1. Establish the Linux baseline (complete)

Two separate tests answered different questions:

- **Can the GPU run Vulkan compute?** Yes. A diagnostic Linux kernel based on Android Common Kernel, paired with Fedora userspace, ran two offscreen workloads through Nouveau and Mesa NVK. Both matched all 64 reference values. The passive connector check was inconclusive and did not attempt to drive the display.
- **Can the card drive this monitor?** Yes, under Fedora Live. Nouveau enabled DisplayPort output, and Firefox reported WebGL 2 through Zink and NVK.

Neither test ran the Googlebook desktop. There is no reason to repeat them unless a relevant component changes.

## 2. Verify the Android boot chain in a VM (next)

Use an isolated x86-64 Android guest. Confirm that Android Verified Boot accepts the intended signed build and rejects an invalid signature. Check that dm-verity protects the mounted partitions and that SELinux is enforcing. Trust in this lab build is separate from the original Googlebook signing chain.

## 3. Check how Android loads NVK

The Android build of NVK compiles. In the verified guest, confirm that a normal Android process loads the intended Vulkan hardware abstraction layer (HAL) through the system Vulkan loader. Check the actual driver and its dependencies. A VM without a physical GPU can establish loader compatibility, not hardware acceleration.

## 4. Run both workloads on the physical RTX 5070 from Android

Verify the native PC boot path separately. Confirm that the Android process selects NVK on the physical RTX 5070, then compare both sets of 64 results with the reference values. A software renderer or an incomplete workload does not count.

## 5. Show an interactive desktop

Verify a visible test frame through DisplayPort. Check that Android can share and synchronize graphics buffers, then confirm that Hardware Composer and SurfaceFlinger present frames on the monitor. Test keyboard and mouse input and repeat the cold boot to check stability.

Keep test media isolated from installed systems. Each physical test should answer a specific open question. This roadmap covers one PC, not an installer or a general compatibility claim.

[Back to the project overview](README.md)
