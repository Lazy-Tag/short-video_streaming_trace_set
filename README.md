# Short-Video Streaming Trace Set

Short-Video Streaming Trace Set provides anonymized network-condition and user-swipe traces for reproducible evaluation of short-video streaming over Wi-Fi and cellular networks.

The traces are derived from request and playback logs collected from a large-scale production short-video service. For each network trace, consecutive requests are preserved in temporal order to capture time-varying bandwidth and RTT. User-swipe traces are released as aggregate viewing-time distributions derived from production playback sessions.

Only anonymized experiment inputs are published. All timestamps are relative, IDs are arbitrary, and no user, device, network, geographic, or source-video identifiers are included.

## Dataset

| Input | Count | Range |
| --- | ---: | ---: |
| Wi-Fi paths | 56 | 120.569–234.984 s |
| Cellular paths | 33 | 120.679–234.585 s |
| Network paths | 89 | 120.569–234.984 s |
| User-swipe distributions | 100 | 10.169–29.967 s video duration |

```text
trace_set/
├── wifi/<id>.{down,up,rtt}
├── cellular/<id>.{down,up,rtt}
└── switch_trace/video_<id>.txt
```

Path IDs are unique only within each access type. The public release does not contain Wi-Fi/cellular pairing information.

## Network Traces

Each path contains:

- `<id>.down`: downlink packet-delivery trace;
- `<id>.up`: uplink packet-delivery trace;
- `<id>.rtt`: time-varying RTT trace.

The `.down` and `.up` files follow the Mahimahi packet-trace format: each line is the relative delivery timestamp, in milliseconds, of one 1500-byte packet.

```text
43
86
129
171
```

The cellular `.up` files contain independent uplink packet traces and preserve cellular uplink/downlink asymmetry. For Wi-Fi, each `.up` file is identical to its corresponding `.down`, so Wi-Fi uplink capacity is mirrored rather than independently measured.

RTT traces use:

```text
rtt-trace-v1
loop_ms 127804
0 269
1000 269
2000 269
```

where each sample is `<relative_timestamp_ms> <rtt_ms>` and `loop_ms` specifies the replay period.

## User-Swipe Traces

Each `switch_trace/video_<id>.txt` contains the empirical viewing-time distribution of one anonymized video:

```text
22.987
0.001 4
0.002 6
0.003 6
```

The first line is the video duration in seconds. Each remaining row is:

```text
<viewing_time_seconds> <observation_count>
```

The 100 released distributions contain 10,222,512 aggregate viewing observations. Raw playback events and mappings to source videos are not released.

## Trace Characteristics

<p align="center">
  <a href="figures/bbb_trace_bandwidth_cdf.pdf"><img src="figures/bbb_trace_bandwidth_cdf.png" width="32%"></a>
  <a href="figures/bbb_trace_rtt_mean_cdf.pdf"><img src="figures/bbb_trace_rtt_mean_cdf.png" width="32%"></a>
  <a href="figures/bbb_trace_rtt_variation_cdf.pdf"><img src="figures/bbb_trace_rtt_variation_cdf.png" width="32%"></a>
</p>

The network traces capture substantial heterogeneity across Wi-Fi and cellular paths in both bandwidth and time-varying RTT.

<p align="center">
  <a href="figures/video_duration_hist.pdf"><img src="figures/video_duration_hist.png" width="32%"></a>
  <a href="figures/total_views_hist.pdf"><img src="figures/total_views_hist.png" width="32%"></a>
  <a href="figures/watch_duration_hist.pdf"><img src="figures/watch_duration_hist.png" width="32%"></a>
</p>

The swipe traces exhibit heavy-tailed video popularity and substantial variation in viewing time across videos, capturing heterogeneous swipe-away behavior in short-video streaming.

## Privacy

The release contains only relative packet timestamps, RTT samples, and aggregate viewing-time histograms. Raw request/playback logs, wall-clock timestamps, user or device identifiers, network identifiers, collection locations, source-video metadata, and mappings to original records are not included.
