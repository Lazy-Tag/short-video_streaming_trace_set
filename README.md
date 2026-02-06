# Amphi Trace Set

## Overview

This repository provides the **Amphi trace set** for evaluating short-video streaming under user-swipe and network-induced uncertainty.

It contains:

- **Network traces**: **90 multi-path trace pairs** (Wi-Fi + cellular) across 10 scenarios.
- **RTT traces**: Wi-Fi / cellular RTT samples extracted from large-scale production short-video logs.
- **Swipe traces**: per-video viewing-time (swipe-time) distributions for modeling user swiping behavior in short-video streaming.


## Repository Structure

```text
.
├── network_trace/
│   ├── airport/
│   ├── cafe_static/
│   ├── high_speed_rail/
│   ├── home_static/
│   ├── mail/
│   ├── office_static/
│   ├── office_walking/
│   ├── railway_station/
│   ├── school_walking/
│   ├── subway/
│   ├── wifi_rtt/
│   └── lte_rtt/
└── swipe_trace/
    ├── video_1.txt
    ├── ...
    └── video_100.txt
```

## Bandwidth Traces

### Trace Collection

We use saturatr to capture access-link behavior under diverse network conditions.

### Scenarios

- Static environments: home, office, café, railway station
- Congested hotspots: airport, shopping mall
- Low-speed mobility: campus walking, office walking
- Medium-speed mobility: subway
- High-speed mobility: high-speed rail

### Per Scenario

- 3 Wi-Fi traces × 3 cellular traces
- Each trace lasts 120 seconds
- Pairing Wi-Fi and cellular yields 9 multi-path trace pairs per scenario

## RTT Distributions

To emulate realistic propagation delays, we extract:

- 50,000 Wi-Fi RTT samples in network_trace/wifi_rtt/
- 50,000 cellular RTT samples in network_trace/lte_rtt/

These samples are derived from large-scale production short-video logs and reflect RTT heterogeneity between Wi-Fi and cellular.

## Swipe Distributions

To model user swiping in short-video streaming, we derive swipe-time (viewing-time) distributions from large-scale production short-video logs.

To protect proprietary data assets, we only release the swipe distributions of the top 100 most-viewed videos in the dataset. The full dataset can be made available upon request by contacting the paper authors.

- We select the top 100 most-viewed videos.
- Each swipe_trace/video_k.txt stores the swipe-time distribution for video k.

