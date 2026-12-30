# Patches for the Banana Pi BPI-R4 Pro (MT7988, BE14)

Fixes I made while testing hardware offload and Wi-Fi on a BPI-R4 Pro 8X with a BE14 card. They are for two trees by Mihai Ordean:

- [`linux-bpi/`](linux-bpi) for [meehien/linux-bpi](https://github.com/meehien/linux-bpi), main at `f658252e3097` of 30 December 2026
- [`tops-aqm/`](tops-aqm) for [meehien/tops-aqm](https://github.com/meehien/tops-aqm), `v0.1.6` (`bd35d3d6a8fa`)

One directory is one topic and applies to these versions on its own, with `git am`. The main branch of linux-bpi is rewritten now and then, so its commit may be gone when you read this. Take what is useful to you.

Most topics are one or two patches, `speed` has twelve. `npu-stop` is much larger: 4 patches that belong together, with about 800 new lines.

**How far they are tested.** All of them build. The numbers below come from my own kernel, which is based on 7.3.10, and from my own version of tops-aqm. Both have more changes than these patches. In exactly the form you find here, most of them have not run on the router. The tops-aqm patches were measured before v0.1.6 and are rebased onto it. Since then I only built them, ran the host tests and, for `speed`, a simulation of the five cores on a PC. Where something was measured, the commit message says how. I have one board and one Wi-Fi card.

I work with an AI assistant (Claude). It wrote the patches and found some of the bugs by reading the code. The tests run on my board.

The branch [`lab`](https://github.com/1904cruz-cell/bpi-r4-pro-patches/tree/lab/lab) has the rest: my whole version of tops-aqm as single patches, with a table of what worked, what did not, and what is only for my setup.

## Measured on the router

| Problem | Measured | Patch |
|---|---|---|
| After a full chip reset or a reload of mt7996e, the first channel switch gets no answer (`001a0034`). Further resets do not help, a power cycle does | 15 of 15 resets good, without it the next start failed every time | [pad-modes](linux-bpi/pad-modes) |
| The router hangs if something reads the interface counters during a cold reset of the frame engine (2 patches, the second one closes the same gap for the MDIO bus and was found by reading) | hung at the first reset; with an earlier version of the patches 10 cold and 17 warm resets good | [reset-readers](linux-bpi/reset-readers) |
| The TOPS cores and their DMA are not stopped safely, for example before a frame engine reset (4 patches). Found by reading, only the fix was tried | 3 resets and 3 unloads under load good, with an earlier version | [npu-stop](linux-bpi/npu-stop) |
| A TBF without ETS does not shape offloaded flows | limit 20 Mbit/s: 19.1 Mbit/s with the patch, 52.4 without any TBF. The offloaded TBF without the patch was not measured | [tbf-without-ets](linux-bpi/tbf-without-ets) |
| Not a bug, but speed (12 patches): tops-aqm uses only one of its two RX cores (patches 6, 7 and 12), and each frame costs more work than needed (the others) | 4561 to 8154 Mbit/s in a loop of test frames, from using all four rings alone (patch 7) | [speed](tops-aqm/speed) |

## Found by reading the code or in tests on a PC

I have not seen these on the router, except the first one.

| Problem | Patch |
|---|---|
| In a queue that does not empty, CoDel in tops-aqm works for 2.7 s and then pauses for 2.7 s, because its clock wraps. My own version has the same change, and there the pauses were gone in three runs | [codel-clock](tops-aqm/codel-clock) |
| mtk-npu loads firmware images without checking sizes and checksums | [npu-firmware-check](linux-bpi/npu-firmware-check) |
| mtk_eth_soc ends its counter work too late when the driver is removed | [stats-work-remove](linux-bpi/stats-work-remove) |
| The memory barrier on transmit is in the wrong place, and XDP has none | [tx-barrier](linux-bpi/tx-barrier) |

## How to apply

    cd linux-bpi
    git am /path/to/this/repo/linux-bpi/pad-modes/*.patch

- `speed` and `codel-clock` change the same places in `aqm.c` and `aqm.h`. Whichever comes second needs small adjustments.
- In `speed`, do not take patch 7 (all four RX rings) without patch 6 (order of the frames) and patch 12 (setting the rings back on stop).
- Patch 4 of `npu-stop` clears the same bit from the kernel, in case the program hangs. It does no harm without `speed`.
- `npu-stop` conflicts with `reset-readers` and `stats-work-remove` in a few lines of `mtk_eth_soc.c`. Keep both sides.
- The other kernel patches apply together.

Questions and test results are welcome as issues here.

## License

Each patch has the license of the files it changes:

| Files | License |
|---|---|
| tops-aqm, `mtk_eth_soc`, `mtk_ppe`, `mtk_tops.h` | [GPL-2.0-only](LICENSE) |
| `mtk-npu` | [GPL-2.0-or-later](LICENSE) |
| mt76 (`pad-modes`) | [BSD-3-Clause-Clear](LICENSES/BSD-3-Clause-Clear) |
