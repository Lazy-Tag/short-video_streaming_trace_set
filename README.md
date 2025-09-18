# Amphi Multi-Path Trace Set

## Overview
This repository provides the **Amphi multi-path network trace set**, designed for evaluating multipath QUIC (MPQUIC) and related protocols under diverse real-world scenarios.  
The dataset includes **90 multi-path traces** covering heterogeneous Wi-Fi and cellular conditions, supporting reproducible experiments for short-video streaming and other latency-sensitive applications.

---

## Trace Collection
We use [`saturatr`](https://dl.acm.org/doi/10.1145/2486001.2486010)to capture network link traces under diverse network conditions.  

- **Scenarios (10 total)**  
  1. Static environments: *home, office, café, railway station*  
  2. Congested hotspots: *airport, shopping mall*  
  3. Low-speed mobility: *campus walking, office walking*  
  4. Medium-speed mobility: *subway*  
  5. High-speed mobility: *high-speed rail*  

- **Per scenario**  
  - 3 Wi-Fi traces × 3 cellular traces  
  - Each trace lasts **120 seconds**  
  - Combining Wi-Fi and cellular traces yields **9 multi-path pairs per scenario**

- **Overall dataset**  
  - 90 multi-path trace pairs in total  
  - Classified into three categories of access-link constraints (details in paper):  
    1. Neither Wi-Fi nor cellular is constrained  
    2. One access link constrained  
    3. Both access links are constrained
---

## RTT Settings
We extract **50,000 Wi-Fi RTTs (wifi_rtt)** and **50,000 cellular RTTs (lte_rtt)** from large-scale **production logs of Douyin**.  

## Usage
- Each trace file records **per-packet send/receive events** for Wi-Fi and cellular.  
- You can use [`mpshell`](https://github.com/yangfurong/mahimahi_mpshell) to simulate the multi-path network environment using the traces in this dataset. 
