# Lab: the whole tops-aqm program that runs on my router

The main branch has the separate fixes. This directory is the rest: my working version of [tops-aqm](https://github.com/meehien/tops-aqm), as single patches, and three kernel patches that some of it needs. Much of it is for my setup or is an experiment, and not everything worked. It is here to look at and to take single ideas from, not to merge as it is.

- [`tops-aqm/`](tops-aqm): 42 patches on `v0.1.6` (`bd35d3d6a8fa`) plus the twelve of [`speed`](../tops-aqm/speed)
- [`linux-bpi/`](linux-bpi): 3 patches for [meehien/linux-bpi](https://github.com/meehien/linux-bpi), main at `f658252e3097` of 30 December 2026

## What was tested

- The program was written on v0.1.5 and is rebased here. The image for the four data cores built from this series is bit for bit the one that runs on my router. The image for the management core differs, because two patches about start and stop are not in here. I want to sort those out separately first.
- On 30 December 2026 it was loaded ten times, and an Ethernet reset, a full Wi-Fi card reset and unbinding the driver under load went well.
- In the night to 31 December it ran nine load tests of 5 minutes, one every hour, with a desktop on 6 GHz: 709 to 737 Mbit/s down and 41 to 42 Mbit/s up at the same time, ping to the router 2 ms in the median and 5 ms at 95 %. None of about 4 million checked packets was damaged, and there were no resets and no kernel warnings. Each run had one dip of 12 to 18 s, when the desktop searched for networks (see patch 42).
- Since 31 December, 9:00, it carries the normal traffic of my home. This long run is planned until 7 January 2027 and not finished, so I cannot say yet how it does over days.
- Not explained: one time a download fell to 440 to 650 Mbit/s for 70 s. It did not come back in three more runs.
- The kernel on my router is based on 7.3.10 and has many more changes. The three kernel patches here are ported to the tree above and only built there.
- One board (BPI-R4 Pro 8X), one Wi-Fi card (BE14), WAN at about 850/50 Mbit/s.
- In the tables, "Router" means a number from the board. "Ran" means it was part of the program there, but its effect was not seen or not measured alone. "PC" means tests or a simulation only. Some commit messages are older than the tables.

I work with an AI assistant (Claude), which wrote the patches and most of the texts. The tests run on my board.

## Worth a look for others

| Patch | What it does | Result |
|---|---|---|
| 4, 5 | Frames that bypass the CPU lose or mix up their Wi-Fi info when a short frame follows a long one through QDMA. 4 leaves the last words in place, 5 puts a dropped frame between the two | Router: with 4 alone, 0 and 0 of 3.6 million lost instead of 581 and 596. With 5 and two stations, 0 and 0 of 2.6 million instead of 33 and 12 |
| 6 | Takes frames from 14 bytes on and pads them, to 64 bytes for GDM1. v0.1.6 already does this from 34 bytes on, patch 1 takes that back so that this one applies | Router: before, 7169 short frames were dropped in 32 s |
| 13 | CoDel's clock wraps after 2.7 s, so it paused every 2.7 s in a standing queue. The same change as `codel-clock` on main | Router: the pauses are gone in three runs |
| 33 | Each direction gets a promised part of the buffer pool, so a UDP upload cannot take all of it | Router, with 35 and 38: download next to 60 Mbit/s of UDP upload 671 to 738 Mbit/s instead of 371 to 384 |
| 35, 36 | Each flow gets a queue of its own while there is one, as CAKE does | Router: small flows with the same hash as a large one lose 0 % instead of 22 to 34 % |
| 42 | A desktop that searches for networks dozes 100 ms at a time, and the Wi-Fi chip drops all but about 128 of its frames. This holds the rest back. Needs the kernel patches, off by default | Router: 245 to 286 Mbit/s during the search instead of 48. In the night test 344 to 418 instead of 25 to 50 the night before, with an older program and kernel. The first loss of each search stays |

## Speed

| Patch | What it does | Result |
|---|---|---|
| 19 to 21, 23 | Fewer reads from L2, a short way for plain IPv4, the head is copied while the slot gets its next buffer | Router, test loop: 833,000 frames/s instead of 726,000, with DRAM buffers and long and short frames mixed |
| 38 | What the queues need of a waiting frame lies in the DTCM of the scheduler | Router: runs, no slower or faster with real traffic. PC: 7 bus accesses per frame instead of 12 |
| 39, 40, 41 | RX cores read the head of a frame in DRAM through the data cache, without the copy. 41 keeps that on after a reload | Router: with real traffic no slower and no faster, as the radio is the limit. In the test loop an RX core needs 27 to 30 % fewer cycles per frame, but the loop is not faster. 41.6 million heads compared with the copy, none differed |

With 1514-byte frames, DRAM buffers and the way through QDMA, the test loop reaches 7.7 Gbit/s. The limit there seems to lie in front of QDMA and no longer in the cores.

## Bypassing QDMA (experiment, off by default)

| Patch | What it does | Result |
|---|---|---|
| 24, 25, 27, 34 | Command 0x1e sends frames for some ports to them without QDMA. Started as a test for 4 and 5 | Router: as fast as before, ping latency about the same. But with a full 6 GHz band the TX ring stood still for up to 17 ms |
| 31, 32 | Holds downloads back while the ring of a Wi-Fi port is full. Needs the kernel patches | Router: the ring stayed at 70 entries or less instead of filling up, no standstill seen. The case came up only once with and once without the patch |

## Limit for what waits in the Wi-Fi chip (did not work as hoped)

Frames that bypass the CPU are not seen by AQL, so a download fills the queue in the chip. A ping next to it then takes 84 to 120 ms in a full channel. These patches count what the chip still holds of a station and keep the rest in the AQM.

| Patch | What it does | Result |
|---|---|---|
| 16, 17 | The limit itself. Needs the kernel patches | Router: the count is right to the frame. But with more UDP than the 6 GHz band takes, the limit stops working after about 0.75 s. The chip drops frames by itself then, and the count takes them for sent. **I leave the limit off** |
| 18, 28, 29, 30 | Try a higher limit now and then, share the radio between stations, avoid a wrong doubling, tests | PC, not measured alone |
| [Kernel 1 to 3](linux-bpi) | Count the TX free events by station in a page of memory, and hand it to the program. Patches 31, 32 and 42 need it too | Ran in my kernel, only built on this tree |

## Robustness

| Patch | What it does | Result |
|---|---|---|
| 2, 9, 12, 22, 26 | Wait for the second half of an RX descriptor, and count when it is late | Ran. It was never late on my board, so this may not be needed |
| 3 | Counts a LAN to LAN frame that is dropped at a full TX queue | Ran |
| 7, 8 | A failed start or a stop with a full queue no longer blocks the next start | PC. The case did not come up on the router |
| 10 | Reads a TCP timestamp option only inside the header | PC. Found by reading |
| 11 | Switches the frame order between the RX cores on again after a fault | PC. The case did not come up on the router |

## Only for my setup

| Patch | What it does | Result |
|---|---|---|
| 14, 15 | A new rate while the AQM runs, and a time after which it expires. For a script that follows a line with a changing rate. The script and its driver part are not in here | Router: changing the rate and the expiry work. The script itself has only watched so far |
| 37 | Feature bits that turn 33 and 35 off, to compare them without another image | Ran |

Not in here, because they are not tested yet: a limit by waiting time instead of a number of frames, and a faster scheduler.

## How to apply

    git clone https://github.com/meehien/tops-aqm && cd tops-aqm
    git checkout bd35d3d6a8fa
    git am /path/to/this/repo/tops-aqm/speed/*.patch
    git am /path/to/this/repo/lab/tops-aqm/*.patch

- Take them in order. Each step builds. Patch 1 only makes sense with patch 6. `codel-clock` is already in here as patch 13.
- The program also runs without the kernel patches. The limit, the guard of the ring and patch 42 then do nothing.
- The kernel patches apply together with the topics on main, except `npu-stop`. That one also adds lines to `mtk_tops.h` (keep both) and rewrites parts of `mtk-npu/core.c`, so kernel patch 3 has to be fitted in by hand there.

What I use at the moment: `aqm_features=543` (the default 31, plus 512 for patch 41) and `aqm_sta_us=1048576` (bit 20, patch 42) as parameters of `mtk-npu`, and command `0x1e 0x2300` after each start.

License: GPL-2.0-only for tops-aqm, `mtk_wed` and `mtk_tops.h`, GPL-2.0-or-later for `mtk-npu`, BSD-3-Clause-Clear for mt76, like the files they change.
