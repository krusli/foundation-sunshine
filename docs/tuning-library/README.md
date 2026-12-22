# Streaming tuning library

Tweaks collected for low-latency game streaming, mostly on AMD hosts: what each does,
what it was measured to do, and where this fork stands. Compiled 23 December 2026.

- [index.md](index.md): every experiment in Rubylight's performance notes, with its verdict.
- [sources/rubylight-PERFORMANCE.md](sources/rubylight-PERFORMANCE.md): snapshot of those notes
  (RamazanKara/Rubylight, commit `923f094bfed495e7f77cfc8eb9288c20f620dd0c`, GPL-3.0, author's work unchanged).

Numbers belong to the card, driver and fixture they were measured on. Unless stated, Rubylight's are
from an RX 7900 XT. "Candidate" means not tried here. Nothing here is measured on an RX 6700 XT.

## Settings you can try without code (Foundation Sunshine)

| Setting | Effect | Evidence | Status |
| --- | --- | --- | --- |
| `amd_enforce_hrd = enabled` | Keeps to bitrate and one-frame buffer | 9070 XT, FFmpeg, 720p60 CBR 20 Mbps, noisy clip: 35.6 to 19.9 Mbps, p99 inter frame 251 to 45 KB, largest keyframe 491 to 117 KB. Calm clip: much smaller gap. Fractal clip: about 0.5-0.8 dB lower PSNR with 6-7% fewer bits. Rubylight saw no change under VBR latency on a 7900 XT | Default in `fix/amf-latency-defaults` |
| `amd_hevc_gop_size = 0` | No periodic HEVC keyframes | Driver default on 9070 XT is one every 240 frames. Rubylight does the same | Default in `fix/amf-latency-defaults` |
| `amd_quality = speed` | Faster encode | 9070 XT 1080p: speed about equal to balanced; `quality` up to 1.8x slower | Candidate on 6700 XT |
| `amd_usage = ultralowlatency` | Driver low-latency path | Rubylight's default. Forcing low-latency under other usages saved about 0.4 ms (HEVC) and 1.3 ms (AV1). Foundation leaves usage unset | Candidate. In a 10 minute 9070 XT soak with HRD (720p60, 10 Mbps, HEVC and H.264) there was no freeze, but both averaged about 12 Mbps, so check the bitrate. Watch for freezes (see Risks) |
| `amd_rc = cbr` with HRD | Stops huge frames on still screens | Foundation [#1098](https://github.com/AlkaidLab/foundation-sunshine/issues/1098), 9070 XT user report. Foundation's automatic choice is already CBR | No action |

## Code changes worth porting

| Tweak | Effect | Notes |
| --- | --- | --- |
| Frame size cap (`MaxAUSize`) | Rubylight, 4K120: forced keyframes 209-400 KB to about 115 KB. **Not ported:** no effect under this fork's CBR with HRD, see below | Useful only with VBR latency |
| Capture copy and colour conversion on D3D12 compute queues | Beside a game: conversion 7.2 to 0.22-0.29 ms, host encode about 21 to 2 ms | Needs per-texture fences and a wait for Desktop Duplication's copy. [Vibepollo #625](https://github.com/Nonary/Vibepollo/issues/625) |
| Virtual display driver copies on the D3D12 copy engine, AMD realtime GPU priority | 1440p120 at 99% GPU: mean encode 17.9 to 7.3 ms | Realtime priority caused a hang on an earlier driver |
| Frame push from the virtual display (idd-push) | About 0.9 ms at 120-240 Hz; noise at 60 Hz | Fence ring is its default |
| Oversized scene cuts re-encoded as keyframes | Freezes over 100 ms gone at 250 Mbps; p99 71.9 to 34.1 ms in one pair | Matters when cuts exceed full FEC (about 855 KB with 1024-byte packets) |
| Slice delivery | Loopback 4K60 HEVC median 12.3 to 10.8 ms; 1.2-1.4 ms on real Wi-Fi | On automatically only for large pictures |
| Cap frames queued in the encoder at two | Stops up to eight frames queuing when encode is slower than the frame rate | No change when the encoder keeps up |
| AMF output on its own thread | Encode p99 0.4-1.8 ms earlier under load | End to end did not improve |
| Wake handling for sliced AMF output | 4K120: requested keyframes 12.3 to 9.7 ms | Only with slices |
| Send each game frame once, as it arrives | Removes late frames for games at or below stream rate | Pacing change, checked by replaying captures |
| Pace Wi-Fi sends at twice the bitrate | Initial burst 45 to 20 packets | VPN and Tailscale routes are not detected as Wi-Fi |
| Vibepollo [#530](https://github.com/Nonary/Vibepollo/pull/530): encode the WGC helper frame directly | p99 host latency 4.46-4.72 to 3.37-3.74 ms | WGC only; Foundation as a service used DDX in our logs |
| Vibepollo [#461](https://github.com/Nonary/Vibepollo/pull/461): native AMF output delivery | No measurement claimed for the merged revision | |

## Tried and not worth it

| Tweak | Result |
| --- | --- |
| Split-frame / multi-engine encode | No change on 7900 XT, also with AMD's own sample |
| Tiles, pre-encode, CDEF, AQ, QueryTimeout 0 | No gain under ultra-low latency |
| Forcing `amd_lowlatency_mode` | Nothing under ultra-low latency; froze HEVC on RX 9000 with Adrenalin 26.5 |
| Stock AMF long-term reference recovery (`amd_ltr_frames`) | Corrupt or frozen pictures after longer gaps without header rewrites; see Foundation [#1575](https://github.com/AlkaidLab/foundation-sunshine/issues/1575) |
| AV1 intra refresh on AMF | Turns off reference invalidation; dropped |
| Tighter encoder (peak = target, one-frame VBV) only while the link is limited | Loss and freezes got worse; reverted |

## Risks and checks

- RDNA4 freeze: Foundation [#666](https://github.com/AlkaidLab/foundation-sunshine/issues/666),
  [#702](https://github.com/AlkaidLab/foundation-sunshine/issues/702). Cause unconfirmed. Suspects have included
  forced low-latency mode, HRD and rate-control settings, and missing periodic keyframes. Never set
  HEVC GOPs-per-IDR to 0. Soak new settings for at least 10 minutes.
- Change one thing at a time and compare average and p99 latency and frame intervals.
- AV1 is no use to a Switch (no hardware decoder), and RDNA2 cards such as the 6700 XT cannot encode it.

## Frame size cap on the 9070 XT

FFmpeg `hevc_amf`, 720p60 at 20 Mbps, noisy clip, keyframe every 240 frames, ultra-low latency, `speed`.
The cap was one nominal frame.

| Rate control | Largest frame, no cap | Largest frame, cap |
| --- | ---: | ---: |
| CBR, HRD on | 115 KB | 115 KB |
| CBR, HRD off | 481 KB | 481 KB (later keyframes shrank; the first did not) |
| VBR latency, HRD on or off | 333 KB | 112 KB |

CBR with HRD and VBR latency with a cap ended up alike (115 and 112 KB, p99 44 and 45 KB). HRD did
nothing under VBR latency. Under CBR with HRD, caps of one to three frames also changed nothing for H.264
and AV1 (default usage).
