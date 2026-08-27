# Amphi Trace Set

Amphi Trace Set provides reproducible network and user-switch inputs for
evaluating short-video streaming over Wi-Fi and cellular paths. The repository
contains one self-contained dataset bundle with network packet traces,
time-varying RTT, and aggregate viewing-time histograms.

Only anonymized experiment inputs are published. Trace names are opaque numeric
IDs, all timestamps are relative, and switch behavior is represented as
aggregate histograms. The dataset contains no user, account, device, host,
network, or geographic identifiers.

## Dataset summary

| Input | Count | Duration |
| --- | ---: | ---: |
| Wi-Fi paths | 156 | 120.062–227.427 s |
| Cellular paths | 83 | 120.093–227.153 s |
| All network paths | 239 | 120.062–227.427 s |
| Eligible Wi-Fi + cellular pairs | 89 | Pair-dependent |
| Switch histograms | 100 | 10.169–29.967 s video duration |

The 239 count refers to individual path traces. Applying the pairing and
bandwidth-filtering procedure used for the distribution analysis yields 89
eligible Wi-Fi + cellular experiment pairs. Path IDs are unique only within one
access type; the raw dataset does not encode source identifiers or pair mappings.

## Repository layout

```text
network_trace/
├── wifi/<id>.{down,up,rtt}
└── cellular/<id>.{down,up,rtt}
swipe_trace/
└── video_<id>.txt
figures/
├── bbb_trace_bandwidth_cdf.{pdf,png}
├── bbb_trace_rtt_mean_cdf.{pdf,png}
├── bbb_trace_rtt_variation_cdf.{pdf,png}
├── video_duration_hist.{pdf,png}
├── total_views_hist.{pdf,png}
└── watch_duration_hist.{pdf,png}
```

The network paths, RTT series, and 100 switch histograms form one complete input
bundle.

## Network traces

Every anonymous path ID has three files with the same stem:

- `.down`: downlink packet-delivery timestamps in milliseconds;
- `.up`: uplink packet-delivery timestamps in milliseconds;
- `.rtt`: time-varying round-trip time in milliseconds.

The `.down` and `.up` files use the Mahimahi packet-trace representation: each
line is the relative delivery time of one 1500-byte packet. Timestamps are
nondecreasing, so multiple packets may share the same millisecond.

```text
43
86
129
171
```

In the published dataset, each `.up` file is byte-for-byte identical to its
companion `.down` file. Uplink capacity is therefore mirrored from downlink,
not independently measured. Experiments that require asymmetric uplink
capacity should derive a separate uplink trace and document that transformation.

RTT files use the following `rtt-trace-v1` format:

```text
rtt-trace-v1
loop_ms 127804
0 269
1000 269
2000 269
```

The header identifies the format, `loop_ms` declares the trace loop period, and
each remaining row is `<relative_timestamp_ms> <rtt_ms>`.

## Switch histograms

Each `switch_trace/video_<id>.txt` file describes the aggregate viewing-time
distribution of one anonymized video. The first line is the video duration in
seconds. Every remaining row is `<viewing_time_seconds> <observation_count>`.

```text
22.987
0.001 4
0.002 6
0.003 6
```

These files contain aggregate counts only; raw event records and mappings to
source videos are not included.

## Trace construction

The 239-path corpus was converted from anonymized request-rate and RTT events
using the following deterministic rules:

- concurrent request rates are aggregated with 1500-byte packet accounting;
- candidate windows are split after an idle gap longer than 4 seconds;
- a candidate must contain at least 80 requests;
- retained windows are 120–240 seconds long, with 180 seconds as the target;
- median request bandwidth must be at least 0.3 Mbps and average bandwidth at
  least 0.5 Mbps;
- RTT is sampled on a fixed 1000 ms grid using the median active observation
  and forward filling; candidates with an internal RTT gap over 10 seconds are
  rejected.

## Trace distribution analysis

The six aggregate figures below summarize network conditions and user-switch
behavior without exposing source records. Click any preview to open its vector
PDF.

### Network conditions

<p align="center">
  <a href="figures/bbb_trace_bandwidth_cdf.pdf"><img src="figures/bbb_trace_bandwidth_cdf.png" alt="Path-bandwidth CDF" width="32%"></a>
  <a href="figures/bbb_trace_rtt_mean_cdf.pdf"><img src="figures/bbb_trace_rtt_mean_cdf.png" alt="Average-RTT CDF" width="32%"></a>
  <a href="figures/bbb_trace_rtt_variation_cdf.pdf"><img src="figures/bbb_trace_rtt_variation_cdf.png" alt="RTT-variation CDF" width="32%"></a>
</p>

Cellular paths are concentrated at lower average bandwidth than Wi-Fi paths.
Combining the two access types shifts the aggregate distribution substantially
to the right. Under the pairing and filtering used for this analysis, the
239 individual path traces produce 89 eligible multi-path pairs. The stronger
individual path exceeds the 4.3 Mbps maximum-bitrate reference in 36.0% of
these pairs; aggregating both paths raises that fraction to 62.9%. Wi-Fi and
cellular cover broadly similar average-RTT ranges, but Wi-Fi has a substantially
longer RTT-variation tail. Together, the plots expose heterogeneity across
paths and over time that an adaptive multi-path scheduler must handle.

### User-switch distributions

<p align="center">
  <a href="figures/video_duration_hist.pdf"><img src="figures/video_duration_hist.png" alt="Video-duration distribution" width="32%"></a>
  <a href="figures/total_views_hist.pdf"><img src="figures/total_views_hist.png" alt="Total-views distribution" width="32%"></a>
  <a href="figures/watch_duration_hist.pdf"><img src="figures/watch_duration_hist.png" alt="Viewing-time distribution" width="32%"></a>
</p>

The source videos are concentrated between 15 and 30 seconds, while the 100
released histograms span 10.169–29.967 seconds. Popularity is strongly
heavy-tailed across videos. The released histograms contain 10,222,512 aggregate
viewing observations, ranging from 42,155 to 764,697 observations per video.
Viewing time is concentrated in the first few seconds with a long right tail;
the per-video mean viewing time ranges from 1.559 to 9.952 seconds. This
cross-video heterogeneity captures materially different swipe-away behavior
despite broadly similar nominal video durations.

## Privacy and publication scope

The published tree is intentionally limited to the numeric experiment inputs
described above. In particular, it excludes:

- raw request or per-user event logs;
- source-video names and media files;
- collection locations and wall-clock timestamps;
- account, device, IP, MAC, SSID, host, and machine-path metadata;
- figures other than the six aggregate distributions documented above;
- generated summaries, caches, and per-request exports.

The numeric IDs are arbitrary labels and provide no mapping back to a person,
device, video title, collection site, or source record.
