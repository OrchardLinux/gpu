# Apple A11 (T8015) GPU

The iPhone 8, 8 Plus and X GPU: Apple's G10P, the first GPU Apple designed
itself. Under Linux it has been reached, identified and powered up on an
iPhone X (D22); nothing runs on it yet.

## State

| Step | Result |
|---|---|
| GPU power domains (`ps_gfx`, `ps_dwi`) | On, kept on by `apple,always-on` in a test kernel; PMGR GFX reads `0x1F0003FF`, DWI `0x000000FF` |
| Identity, read without powering the core | Fender+0x4000 = `0x01001000`: G10P, core config revision 3 (B0), the only revision Apple's G10P firmware kext accepts |
| Core power-up | Fender+0x1000 = `0x11` (state 1) is acknowledged at once, and `0x10` takes it back to state 0 |
| Core registers | RGX+0x18 reads `0x000007E1`, RGX+0x0, +0x8, +0x10 and +0x20 read 0: no PowerVR Rogue CORE_ID or CORE_REVISION |
| GFX coprocessor (RTKit) | Not started yet |

Every read and the power-up ran without a fault, from a RAM boot on the
iPhone X on 2026-12-02. [KEXT.md](KEXT.md) is the offline analysis of
iOS 16.7.16's G10P kexts and GFX firmware that told us where to look.

## Readings

From [tools/a11/a11-gpu-id](../tools/a11/a11-gpu-id) (read-only):

```
gfx    on
dwi    on
PMGR GFX                   0x1F0003FF
PMGR DWI                   0x000000FF
Fender+0x10 .. +0x2048     0x00000000 (every A10-safe offset)
Fender+0x4000 (id)         0x01001000
Fender+0x4008 (dummy)      0x00010704
Fender+0x4010              0x00090303
Fender+0x4014              0x00020202
```

From [tools/a11/a11-gpu-power](../tools/a11/a11-gpu-power) (one write each
way):

```
before: Fender+0x1000 0x00000000
after request: Fender+0x1000 0x00000001 after 0 polls
Fender+0x1010 0x00000000  +0x1014 0x00000002  +0x2000 0x00000000
RGX+0x18  0x000007E1
RGX+0x20  0x00000000
RGX+0x0   0x00000000
RGX+0x8   0x00000000
RGX+0x10  0x00000000
back to state 0: Fender+0x1000 0x00000000 after 0 polls
```

## What it means

- **The identity block moved into Fender.** On the A10, CORE_ID came from
  the RGX window (`0x011b0602`). The G10P kext never reads the RGX window; it
  reads Fender+0x4000, +0x4010 and +0x4014 during probe, with the core off,
  and the iPhone X answers there.
- **Fender's power-state handshake works as on the A10**, at the same
  register (+0x1000, request `0x10 | state`, acknowledge in the low 5 bits).
  The AP request and status registers moved from +0x10/+0x14 to
  +0x1010/+0x1014; after the power-up +0x1014 holds `0x2` (inference: the
  power-state change event, write-1-to-clear as in the kext).
- **The core has no Rogue identity registers.** What RGX+0x18 = `0x7E1`
  encodes is unknown. The core is Apple's own design, so the PowerVR-based
  path of the A7-A10 (this repository's powervr backend and the G9P Mesa
  driver) carries over only where Apple kept its firmware interface: the GFX
  firmware is still an ARM32 RTKit image like the A10's (KEXT.md), so the
  coprocessor boot is the next thing to try. The shader ISA and command
  formats are expected to be closer to the later AGX GPUs (M1 and newer)
  than to Rogue (inference).

## Next

1. Extract the GFX firmware (`apple/gfx-t8015.bin`, 0x5d320 bytes from
   `AGXFirmwareKextG10PRTBuddy`, KEXT.md section 1) with an orchard
   firmware step.
2. Boot the GFX coprocessor as on the A10: the ASC-v4 mailbox at IOP+0x8000
   (`apple,t8015-asc-mailbox`), the run bit, then RTKit HELLO and the
   endpoint map. Success is "RTKit: Initializing" from the GFX coprocessor.
3. Only then look at the firmware's init data and the first job.

## How to repeat it

[tools/a11/](../tools/a11/README.md) has the two scripts and the kernel
change they need.
