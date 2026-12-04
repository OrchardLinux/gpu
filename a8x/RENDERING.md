# iPad Air 2 (J81) GPU: rendering, display and touch demo (4 December 2026)

Follow-up to [FIRMWARE-BOOT.md](FIRMWARE-BOOT.md). Same device (`iPad5,3`, J81, A8X/T7001, GXA6850), but now on Orchard's own driver instead of our private module: the A8X is a second chip in the Apple Imagination driver (`pvr_apple_s8003.c`, the "t7000" path) with Apple's 19H394 firmware (sha256 `55018c7e…2c2f`, extracted by the user from their own kernelcache, never committed). Everything below was measured on one J81; E = measured on the device.

## Where the code is

| What | Where |
|---|---|
| Kernel: the A8X chip, power-up, compute/geometry/fragment jobs (14 commits, rebased on `main` 56c992e) | [OrchardLinux/linux#165](https://github.com/OrchardLinux/linux/pull/165) |
| Display pipe DT for J81 (adbe + DART bypass + 64 MiB CMA) | branch `j81-display-dt` on [mattonik/linux](https://github.com/mattonik/linux), not yet a PR |
| Test runner, replay generators, stage payload recipe, hardening scripts, results notes | [mattonik/ipad-nixos](https://github.com/mattonik/ipad-nixos): `boot/orchard-stage/`, `research/2026-12-04-j81-*.md` |
| Mesa: A8X device-info entry (BVNC 7.5.8.3, 8 clusters) | `mesa/` in ipad-nixos (patch against OrchardLinux/mesa `main`), not yet a PR |

## What works (E)

| Stage | Result |
|---|---|
| Firmware | boots under the driver, `CORE_REVISION 0x00070500`, "GFX firmware takes commands"; the A8X 3D record tail follows 19H394's layout (this fixed the post-3D wedge) |
| Compute, geometry, fragment | each submitted through the DRM driver (`/dev/dri/renderD128`), no fault lines; clear to a 32x32 and a full 1536x2048 target |
| Shading | flat, position-ramp and Gouraud triangles; nearest and bilinear texture sampling with per-frame texture rewrite; several triangles with depth test; frame loops and animation (rotating triangle and a depth-tested textured cube); frame cost 3.6-4.6 ms for a full panel |
| Display | `adbe` takes the panel over from simpledrm (DART bypass scanout, 64 MiB CMA), GPU frames are PRIME-imported as scanout buffers and flipped at 60.0 Hz (599 flips in 10 s, no missed vblank) |
| Touch | a touch-driven cube (`apple_z2` evdev, one finger drags, two fingers pinch): about 3.5-4 ms per frame, thousands of frames without error |
| Hardening | 20000-frame soak, 4 concurrent processes, 6 runtime-suspend cycles, 8 provoked hang/fault cases (each resets the GPU, the next render is correct), a healthy 15000-frame loop beside two faulting processes, 400 sequential runs without a leak. Re-run on the rebased series on 2026-12-04 except the suspend cycles |
| Mesa | with the A8X device entry, Orchard's Vulkan driver ran 46 of 47 rungs of our test ladder; depth16 fails, vkmark rungs not run |
| Userspace | NixOS and Orchard's Omarchy A (Arch Linux ARM + labwc) both boot on the Orchard kernel on J81; the Omarchy desktop runs from a disk image served by the Mac (`orchard install --disk`, `orchard launch --disk`), touch works and the desktop's Wi-Fi settings screen shows; it has no GPU yet on the stock kernel (Wi-Fi association was not tested there) |

## Limits and open items

- Scenes of about 10-15k small triangles exhaust the 32-block PM pool (no pool growth on this path): the job times out after about 5.8 s, the GPU resets and recovers.
- The test programs are hand-assembled USC/PDS words and replays, not compiler output; the Mesa path (Zink, a compositor on the A8X) is not done.
- Translated display scanout (`dart_scanout=1`) is untried; the display DART's PMGR gate numbers in the DT are unverified.
- No camera, audio card or Touch ID work.
- Orchard's `devices/j81/device.toml` still says `gpu = "missing"`; the kernel PR is what would change that.

## How to reproduce

The firmware and touch firmware are yours to extract ([`tools/a8x/`](../tools/a8x/README.md), `tools/a10/tools/extract-firmware.sh` for the pattern) and stay out of git. The recipe for the stage payload (kernel branch, our m1n1 with the ADT touch-calibration forwarding, `orchard build --device j81`) and the test commands are in `boot/orchard-stage/README.md` of ipad-nixos; the on-device commands are `j81-gpu-stage b` (load the driver) then `a8-gpu-drm compute|kms FILE.rpl`, or `j81-touch-demo`.
