# A7 / iPad Air 1 (J72) notes

This directory records the experimental GPU bring-up of an iPad Air 1 using
the existing Orchard and Mesa PowerVR work. It is a progress report, not an
installation guide or a claim that A7 support is ready for general use.

## Hardware-tested so far

The following passed on a J72. Early qualification used storage-fenced RAM
boots with the retained iOS installation read-only and unmounted. The final
checks used the same qualified driver installed in Omarchy's existing root:

- the kernel and firmware path started the Apple A7 / PowerVR G3 GPU;
- Vulkan compute verified its output words;
- clear and triangle tests verified their mapped linear targets pixel by pixel;
- a two-pass test preserved every checked pixel across a true colour attachment
  `LOAD` using the unchanged implementation from
  [OrchardLinux/mesa#25](https://github.com/OrchardLinux/mesa/pull/25);
- Mesa Zink rendered a 1536x2048 GLES frame through the Vulkan driver, exported
  it as a dma-buf, and scanned it out through simpledrm;
- the installed Omarchy Labwc and shell session produced a captured, non-black,
  non-uniform 2048x1536 GPU-rendered frame; and
- separate Vulkan clients before and after desktop startup each passed compute
  and triangle checks. Final receipts had no pending jobs or GPU faults, and
  runtime power management returned the device to suspend.

These tests reuse the repository's existing Vulkan triangle, GBM/KMS, ladder,
and framebuffer-capture work wherever possible. No Apple firmware, shaders,
device-tree captures, or private device data are included here.

## Attachment LOAD result

The first desktop frame used a deliberately narrow A7 compatibility rung. For
the observed single-colour-target, single-sample render shape, an attachment
whose initial operation was `VK_ATTACHMENT_LOAD_OP_LOAD` used the already
qualified zero-background path. That was sufficient to prove the wider
submission, rendering, scanout, and desktop path, but it did **not** implement
the preservation semantics required by Vulkan `LOAD`.

An independent local experiment attempted to replace that shortcut with Mesa's
existing Rogue load-operation shader. Its exact hardware-tested binary locked
the 3D job, so it was not retained.

Instead, testing moved to the common A7 implementation in Mesa PR #25. Its
`load2` rung clears and draws one half of an image, begins a second render pass
with `LOAD`, draws the other half, copies the result to CPU-visible memory,
and checks every pixel. All 4096 comparisons passed on J72. Both geometry and
fragment jobs completed, fault stayed zero, live jobs drained to zero, and
runtime power management suspended the GPU. No J72-specific Mesa change was
needed.

## Final installed-system check

The exact tested Mesa package was installed in the existing Omarchy root using
its normal package transaction. A later boot ran two independent checks around
the ordinary desktop startup:

1. Before the desktop, Mesa enumerated `PowerVR Apple A7`; a 32-word compute
   check and every checked triangle pixel passed.
2. Labwc then used the persistent PowerVR ICD to render the normal desktop.
3. After startup, a separate Vulkan client repeated the compute and triangle
   checks successfully.

Both phases ended with fault zero, no live jobs, clean filtered kernel logs and
runtime suspend. This qualifies the tested GPU path on this J72; it does not
make the experimental Vulkan driver conformant or establish support for every
A7 device and workload.

## Approach

The port aims to add only hardware differences demonstrated on A7:

- reuse Orchard's normal firmware, power, submission, and launch flow;
- reuse Mesa's Rogue load-operation machinery instead of introducing a new
  Apple shader or a second rendering design;
- keep CPU-mapped transfers bounded to the test shapes already demonstrated
  on this hardware; and
- qualify in RAM before considering installation or broader support claims.

The remaining work is to turn the already-tested common implementation into
reviewable merged packages and continue broader workload and endurance testing.
Storage installation and reliable charging under Linux are separate from the
GPU result above.
