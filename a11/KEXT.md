# A11 (T8015, G10P) GPU: what the iOS 16.7.16 kext and GFX firmware do

Offline RE of `kernelcache.release.iphone10b` from the iPhone10,3 IPSW
16.7.16 (20H392), fetched as a single zip member over HTTP ranges. The IM4P is
LZFSE; the payload is a FAT wrapper (`cafebabe`, one arm64 slice at offset 28)
around an old-style prelinked arm64 Mach-O, so `extract-kext-firmware.py`
helpers work on the thin slice. Everything extracted has been deleted again.

Addresses: kext VAs in this kernelcache; "fw+0x…" = offset into the GFX
firmware image (load base 0, absolute movw/movt = file offsets, as on A10).
Confidence: **high** = read directly from code; **medium** = code read but a
link in the chain is assumed; **inference** = my conclusion.

## 0. Answers

1. **RGX+0x18 / +0x20 are not how Apple identifies the A11 GPU.** The G10P
   kext never reads the RGX window at all (it maps it, stores the VA, prints
   it and releases it). The identity comes from **Fender+0x4000, +0x4010,
   +0x4014** (with a dummy read of +0x4008), read during probe **without any
   Fender power-state request** (high). In the firmware none of the 123
   references to the RGX VA global reads +0x18/+0x20 directly (medium: table-
   or register-offset-driven accesses are not excluded). Whether RGX+0x18
   still decodes on A11 is therefore unknown; nothing Apple ships relies on it
   (inference).
2. **The Fender power-state register works as on A10** (high): firmware
   writes `target | 0x10` to Fender+0x1000 and polls `(Fender+0x1000) & 0x1f
   == target`; the kext's state getter reads `+0x1000 & 0xf`.
3. Changes vs A10 worth knowing (high): the old AP "request" register moved
   from Fender+0x10 to **+0x1010** and its W1C status from +0x14 to
   **+0x1014**; the IOP class is **AppleA7IOPV4GFX** (not V2GFX), whose
   mailbox is the ASC-v4 layout at IOP+0x8000 (send +0x8800, receive
   +0x8830, control +0x8110/+0x8114), not the V2 layout at IOP+0x4000.

## 1. Kexts and firmware (high)

| Bundle | Role |
|---|---|
| `com.apple.AGXG10P` | accelerator; `__TEXT_EXEC,__text` 0xfffffff006b51000, size 0x61938 |
| `com.apple.AGXFirmwareKextG10PRTBuddy` | carries the GFX firmware |
| `com.apple.AGXFirmwareKextRTBuddy` | generic base class |
| `com.apple.driver.AppleA7IOP` | `AppleA7IOPV4GFX` matches `iop-gfx,t8015`; `AppleA7IOPV2GFX` matches only `iop-gfx,s8000/t8010/t8011` |

`AGXFirmwareKextG10PRTBuddy::requestFirmwareBinary` (0xfffffff005f28078):
only accepts core config revision 3 (B0; otherwise panic) and returns
ptr **0xfffffff00503bbe8** (9 bytes into `__TEXT,__const` at
0xfffffff00503bbdf), size **0x5d320** (381,728 bytes). Neighbouring getters:
boot-config offset 0, build string "", version "Release", runtime size
0x8f000. The image is **ARM32 raw, like A10's**: A32 vector table
(`060000ea feffffea …`) then Thumb-2, strings `RTKit-2062.142.1.release`,
`G10 Firmware initializing`. sha256 of the 0x5d320 bytes was not kept; the
whole `__const` section (0x5d329 bytes) had sha256 `a788c602…975c09c4`.
Suggested Linux name `apple/gfx-t8015.bin` (inference).

## 2. Register windows in the kext

### 2.1 Reg indices (high)

ProbeConfig (globals at 0xfffffff007bb7d68…) switches on the provider's
`getDeviceMemoryCount()` (vtable+0x3c0, jump table 0xfffffff00554c804). For
**2 reg entries** (the d22 `sgx` node) case 0xfffffff006b71368 sets RGX index
0, Fender index 1 — same as A10. Globals: 0x…7d80 RGX phys, 0x…7d88 Fender
phys, 0x…7d98 RGX `IOMemoryMap`, 0x…7da0 Fender `IOMemoryMap`. Both maps are
made with `mapDeviceMemoryWithIndex` (provider vtable+0x3d0) and so cover the
full ADT reg size (Fender 0x20000 on A11) (0xfffffff006b71504..154c).

### 2.2 IO-mapping table handed to the firmware (high)

`AGXAccelerator::configureDevice`, 0xfffffff006b5887c…: entries of 0x98
bytes at `this+0x5a0` (valid +0, flag +4, phys +8, size +0x88, name +0x90):

| # | Name | Base | Size |
|---|---|---|---|
| 0 | FenderRegs | Fender phys | **0x5000** (same as A10) |
| 1 | AICTimerRegs | `0x2_0e10_1000` & page mask (hard-coded constant; T8010's AIC value — oddity, not followed up) | page |
| 2 | AICSWIntRegs | `this+0x3a00` | page |
| 3 | RGXRegs | `[0x…7d80]` | **0x20000** (same as A10) |
| 4 | UVDRegs / Unused | | |
| 8 | PMPDoorbell "(unused)" | valid byte set to 1; base not traced | |

Firmware side: the table is read from P+0x640 (0x18-byte entries), as on A10;
entry 0 VA → fw global 0x321e8, entry 3 (RGX) VA → fw global 0x8e128,
entry 8 VA → fw global 0x322a8 (fw 0x1b634…, 0x19568…).

## 3. Identity read on A11 (high unless marked)

Probe function 0xfffffff006b7108c (`ProbeConfig`), path after mapping:

```
b715a0  ldrb w8,[x27,#0x12]; tbz w8,#2,skip    ; Fender reg present
b715a8  ldrb w8,[x27,#0xf] ; cbz w8,skip       ; = this->vtable+0xc00()
        ... if !has-kf: [F+0x10000]=0xffff0000; [F+0]=0x40000000   (A9/META path)
b715e4  [F+0x1000]=0x11 ; poll bit4 clear      (AP power kick)
b715f4  IODelay(10); ProbeConfig.powered=1
b71610  RGX map VA -> this+0x2e8; this->vtable+0xc08()   ; identity check
```

`vtable+0xc00` returns 0 in all three G10P accelerator vtables
(0xfffffff006fd38a0 / …4570 / …5240 → 0x…961bc, 0x…96bd4, 0x…93b10:
`mov w0,#0; ret`), so **on A11 iOS does not do the AP Fender kick at probe**:
the identity is read with only the provider's power/clock calls
(provider vtable+0x568/+0x570 with arg 1, 0xfffffff006b71568…; I assume
these enable the device's PMGR gates — inference) and no Fender state
request.

`vtable+0xc08` (0xfffffff006b71de4) calls `+0xc10` (supported-revisions
table: `{5,1}` = G10P A0 or `{5,3}` = G10P B0, per class; the base class
panics) and `+0xc18` = **0xfffffff006b93b4c**, shared by all three classes:

```
b93b5c  x0 = Fender map VA (global 0x…7da0)
b93b70  w10 = [F+0x4000] ; w9 = [F+0x4010] ; w8 = [F+0x4014] ; ldr wzr,[F+0x4008]
        if (w10>>16)==0x100        core = 5 (G10P)
        major=(w10>>12)&0xf, minor=(w10>>8)&0xf
        major=0,minor=0 -> rev 1 (A0); major=1,minor=0 -> rev 3 (B0); else bail
        Cores    = w9 & 0xff        Frags = (w9>>8)&0xff   IPFPipes = (w9>>16)&0xff
        VCEs     = w8 & 0xff        TEs   = (w8>>8)&0xff   GPs      = (w8>>16)&0xff
```

Field names come from the log format in 0xc08 (`%uCores`, `%uFrags`,
`%uIPFPipes`, `%uVCEs`, `%uTEs`, `%uGPs`); core enum names from the table at
0xfffffff006fd00e0 (`UnknownCore, G5P, G5G, G9P, G9G, G10P, …`), revision
names from 0x…0168 (`UnknownRev, A0, A1, B0, B1, C0, C1`).

Expected on an iPhone X (inference): `Fender+0x4000` = `0x0100_10xx`
(G10P B0, since the firmware kext only accepts B0), `Fender+0x4010` low byte
= 3 (three GPU cores).

**Caveat (inference):** on A10 (J71b) Fender+0x4000 faulted. The A11 kext
both maps Fender with its ADT size 0x20000 and reads +0x4000 with the core
not powered, so on A11 this page should be safe with the GFX PMGR domain on;
still read it alone first.

The kext has no other RGX access: the RGX map global is used only by probe
and teardown, `this+0x2e8` only by a debug print (0xfffffff006b76d94) and
release; the RGX sub-window map at 0xfffffff006b53570 is disabled on G10P
(vtable+0x828/+0x830 return 0/0) (high).

## 4. Fender power state (high)

### Firmware setter fw+0x172f4 (the A10 `0x16d40` equivalent)

```
1733c  agfPollFenderReg(io 0, off 0x1000, mask 0x10, timeout)   ; wait for previous request (bit 4 clear)
173fa  r1 = [0x321e8] (Fender VA)
17406  r2 = target | 0x10 ; str r2,[r1,#0x1000]
17414  if [0x32440]==0 && [0x3273c]!=0: [[0x322a8]+4] = 0x10000   ; IO entry 8 (PMP doorbell?)
1746c  loop: [Fender+0x1000] & 0x1f == target   (timeout → "agfPollFenderRegIgnoreRecovery" log)
17688  (doorbell path) agfPollFenderReg(io 8, off 4, mask 0x20000, 1000)
```

So: request = `0x10 | state` at +0x1000, ack = low 5 bits equal the state
(bit 4 = busy), same as A10. The extra entry-8 handshake runs only when
firmware flag 0x3273c is set (probably the PMP mode from `pmp-sw-interrupt`
— inference); the A10 AP-side test did without it.

### AP-side writes in the kext

- Probe kick (skipped on G10P, §3): `+0x1000 = 0x11`, poll bit 4 clear.
- Teardown (0xfffffff006b5f950, 0x…7114c, 0x…535fc): `+0x1000 = 0x10`, poll
  bit 4 clear (only if the kick ran).

### G10 AGXFender class (vtable 0xfffffff006fd2d58, 26 slots)

| Slot | Code | Access |
|---|---|---|
| 0 | 0x…93c20 | init: `this+0x10` = Fender VA |
| 3 | 0x…93c6c | `[+0x1000] & 0xf` (if enabled flag `this+0xc`) |
| 4 | 0x…93c8c | `+0x1010 |= bit(arg)` for arg 0/1/2, read back (**A10: +0x10**) |
| 5 | 0x…93cc4 | `+0x1014`: if non-zero write back `& 7` (W1C) (**A10: +0x14**) |
| 8 | 0x…93d04 | dummy reads `+0x1010 +0x1014 +0x1000 +0x2014 +0x2018 +0x201c +0x2020 +0x200c +0x2010` |
| 10 | 0x…93d34 | `[+0x1010] & 1` |
| 11–25 | | panic stubs (ConfigRAM, `G10::AGXFenderCommon::setGPCPerformanceState`, …) |

As on A10, the kext never writes ConfigRAM; the firmware owns power.

### IOP run bit (high for the offset, medium for the window)

`AppleA7IOPV4GFX` and `V2GFX` both set the run bit with
`[this+0x170] + 0x2048`, bit 0 (0xfffffff005767000, 0x…62cf8). `this+0x170`
is the second gfx-kf reg (Fender) on A10; I assume the same for V4 (gfx-kf
reg 1 = Fender in the ADT).

### Mailbox: V4 layout (medium-high)

V4 accessors use `[this+0x100]` (IOP reg 0) + **0x8800** (128-bit send),
**+0x8830** (128-bit receive), controls **+0x8110/+0x8114/+0x8108**
(0xfffffff005764b3c…b68). That is the M1-style ASC mailbox (mainline
`apple,asc-mailbox-v4`), not the A10's V2 at IOP+0x4000. The plan's
`gpu_mbox@204d24000` with the t8010 compatible is likely wrong; use the IOP
base `0x204d20000` with an ASC-v4 mailbox (inference; which functions belong
to V4GFX vs V4PMP was not separated).

## 5. Before the first power-up (offline view)

- Kext probe needs nothing but the device powered (provider calls) to read
  Fender+0x4000 (high for code, inference for meaning).
- No TVM, PLL, MiscACG or DWI strings in the G10P kext or firmware; only
  `DVMR`/`pmp-sw-interrupt` property names and the entry-8 PMP doorbell. The
  A8X-style PMGR steps are not visible from the GPU side (they may live in
  `AppleT8015PMGR`/`AppleS8000DWI`, not checked). Keeping `ps_dwi` on for the
  test stays a cheap precaution (inference).
- The firmware does the `0x10|state` request itself after RTKit init (A10
  model); the A10 showed the AP can issue it directly. Nothing in the G10P
  code says the firmware must run first, but nothing proves it isn't needed
  (open).
- The A9 pre-writes (`Fender+0x10000 = 0xffff0000`, `+0 = 0x40000000`) are
  for chips without `has-kf` only: **do not do them on A11** (high).

## 6. Suggested change to the device step (inference)

Read-only first, with GFX on: `devmem 0x204d04000 32`, then `+0x4010`,
`+0x4014`, then the A10 offsets but **+0x1010/+0x1014 instead of +0x10/+0x14**.
Expect `0x0100_10xx` at +0x4000. Then the `+0x1000 = 0x11` request with the
bounded poll, and only after the ack try RGX+0x18/+0x20 as a curiosity.

## 7. Method

Kernelcache: `RemoteFile` from `tools/catalog/generate` + `zipfile` (18 MB
member), `liblzfse` under uv, FAT slice cut by hand; kexts split with
`extract_kext()` from OrchardLinux/gpu `tools/a9/firmware/extract-kext-firmware.py`
(its `main()` assumes `AGX<gpu>` + `AGXFirmwareKext<gpu>` naming, which
doesn't fit G10P/G10PRTBuddy, so it was driven from a wrapper). Disassembly
with capstone (arm64 for kexts; Thumb with skipdata and movw/movt pair search
for the firmware). Not done: the A7IOP V4GFX `initialize()` and the full
mailbox class split, PMP doorbell entry base, the AICTimerRegs constant.
