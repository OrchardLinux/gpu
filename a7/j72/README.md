# A7 / iPad Air 1 (J72) progress

This directory records the experimental GPU bring-up of an iPad Air 1 using
the existing Orchard and Mesa PowerVR work. It is a progress report, not an
installation guide or a claim that A7 support is ready for general use.

## Hardware-tested so far

The following passed on a J72 from a storage-fenced RAM boot, with its retained
iOS installation left read-only and unmounted:

- the kernel and firmware path started the Apple A7 / PowerVR G3 GPU;
- Vulkan compute verified all 256 output words;
- clear and triangle tests verified their mapped linear targets pixel by pixel;
- Mesa Zink rendered a 1536x2048 GLES frame through the Vulkan driver, exported
  it as a dma-buf, and scanned it out through simpledrm;
- the normal Omarchy Labwc and shell session produced a captured, non-black
  GPU-rendered frame; and
- final receipts had no pending work or GPU faults, and runtime power management
  returned the device to suspend.

These tests reuse the repository's existing Vulkan triangle, GBM/KMS, ladder,
and framebuffer-capture work wherever possible. No Apple firmware, shaders,
device-tree captures, or private device data are included here.

## Current limitation: attachment LOAD

The first desktop frame used a deliberately narrow A7 compatibility rung. For
the observed single-colour-target, single-sample render shape, an attachment
whose initial operation was `VK_ATTACHMENT_LOAD_OP_LOAD` used the already
qualified zero-background path. That was sufficient to prove the wider
submission, rendering, scanout, and desktop path, but it did **not** implement
the preservation semantics required by Vulkan `LOAD`.

The current local Mesa experiment replaces that shortcut with Mesa's existing
Rogue load-operation shader and uploads its background state through the G5P
path used by A7. It also keeps A7 clear on its already-qualified shader and
does not attempt to execute the A8 texture-load program. The change compiles,
passes the G3 host self-test, and links the PowerVR Vulkan driver; it has not
yet passed the hardware preservation test.

The next device gate is the existing `tools/a8/ladder/a8-vk-ladder.c` `load2`
rung. It clears and draws one half of an image, begins a second render pass
with `LOAD`, draws the other half, copies the result to CPU-visible memory,
and checks every pixel. Passing that test, with clean kernel counters and no
fault, is required before claiming real attachment preservation.

## Approach

The port aims to add only hardware differences demonstrated on A7:

- reuse Orchard's normal firmware, power, submission, and launch flow;
- reuse Mesa's Rogue load-operation machinery instead of introducing a new
  Apple shader or a second rendering design;
- keep CPU-mapped transfers bounded to the test shapes already demonstrated
  on this hardware; and
- qualify in RAM before considering installation or broader support claims.

After `load2`, the remaining work is a sustained desktop run, restart and
power-management checks, cleanup into reviewable Orchard/Mesa changes, and
review of the exact hardware evidence. Storage installation and reliable
charging under Linux are separate gates and are not established by the GPU
results above.
