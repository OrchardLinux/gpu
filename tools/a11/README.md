# A11 GPU probe tools

Two shell scripts for an A11 (T8015) device running a RAM payload that has
BusyBox `devmem` (orchard's `examples/hardware-check` does), with a kernel
that keeps the GPU's power domains on. No payload of its own yet.

| Script | Does |
|---|---|
| `a11-gpu-id` | Reads only: the GFX and DWI power domains, the Fender registers the A10 could read safely, and the identity words at Fender+0x4000..0x4014 |
| `a11-gpu-power` | Requests Fender power state 1, reads the RGX core registers only if the request is acknowledged, then returns to state 0 |

## Kernel

The test kernel adds to the board's `.dts` (never for merging):

```dts
&ps_gfx { apple,always-on; };	/* probe only: no GPU driver yet */
&ps_dwi { apple,always-on; };	/* A8X: GPU voltage requests reach the PMIC only with DWI on */
```

## Run

```sh
orchard build examples/hardware-check --device d22 --kernel ~/trees/linux-with-the-change
orchard run examples/hardware-check --device d22 --kernel ~/trees/linux-with-the-change
orchard push tools/a11/a11-gpu-id /run/a11-gpu-id
orchard exec -- sh /run/a11-gpu-id
orchard push tools/a11/a11-gpu-power /run/a11-gpu-power
orchard exec -- sh /run/a11-gpu-power
```

Run `a11-gpu-id` first and `a11-gpu-power` only after it finished: each
prints a value as soon as it is read, so a fault still leaves the earlier
lines. On the iPhone X neither faulted (results in [a11/](../../a11/README.md)).
