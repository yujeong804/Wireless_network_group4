# Real-Time Public Transport Monitoring Wireless Network

## 1. Project Overview

This project designs and evaluates a wireless network for real-time public transport monitoring. The system collects periodic reports from buses, sends them to a server, and delivers updated information to users.

The analysis covers:

- Application traffic and packet formation
- Protocol overhead
- Wireless-link capacity
- End-to-end delay
- Route bottlenecks
- Mobility and cell-boundary crossings
- Location-update processing capacity
- RSS-based handoff decisions
- Parameter-sweep analysis

The final report integrates the results from Milestones 1–5.

## 2. Network Scenario

The baseline scenario includes:

- 10 buses
- 100 concurrent users
- A 5-km bus route
- Three serving-cell segments
- A maximum bus speed of 60 km/h
- A 2-second delay requirement
- A 1-km nominal cell boundary
- A 1.95-GHz wireless link

The communication path is:
Bus → Base Station → Backhaul Network → Server → User Access Network → User

## 3. Application Traffic

Each bus sends a 200-byte report every 5 seconds. The server sends a 500-byte user update to each user every 10 seconds.

Each packet includes:

- 20-byte TCP header
- 20-byte IPv4 header
- 20-byte local-link overhead

Therefore:

- Bus-report packet: 260 bytes
- User-update packet: 560 bytes

Both packets are smaller than the 1,500-byte MTU and require no IPv4 fragmentation.

## 4. Wireless-Link Parameters

The wireless-link analysis uses:

- Channel bandwidth: 100 kHz
- Four modulation levels
- SNR: 10 dB
- Transmit power: 23 dBm
- Antenna gains: 0 dBi
- Additional link loss: 2 dB
- Carrier frequency: 1.95 GHz
- Reference distance: 500 m

The calculated capacities are:

- Nyquist capacity: 400 kbit/s
- Shannon capacity: 345.94 kbit/s

The Shannon capacity is used as the theoretical upper bound because it is lower than the Nyquist capacity.

## 5. Traffic Results

After including protocol overhead:

- Average bus-report demand: 4.16 kbit/s
- Average user-update demand: 44.8 kbit/s
- Simultaneous bus-report demand: 10.4 kbit/s
- Simultaneous user-update demand: 224 kbit/s

Payload efficiencies are:

- Bus reports: 76.92%
- User updates: 89.29%

## 6. Candidate Server-to-User Routes

### Route A

- Backhaul link: 2 Mbit/s
- Forwarding link: 1 Mbit/s
- Access link: 500 kbit/s
- Bottleneck: 500-kbit/s access link
- User batch delay: 1.593 s

### Route B

- Backhaul link: 200 kbit/s
- Forwarding link: 1 Mbit/s
- Access link: 500 kbit/s
- Bottleneck: 200-kbit/s backhaul link
- User batch delay: 3.383 s

Route A is selected because it satisfies the 2-second user-delivery delay requirement.

## 7. Mobility and Location Management

The buses follow a fixed 5-km route divided into three serving-cell segments with two internal cell boundaries.

At 60 km/h:

- Route traversal time: 300 s
- Route traversals per hour: 12
- Boundary crossings per bus: 24 LUs/h
- Aggregate baseline demand: 240 LUs/h

The baseline strategy uses cell-based updates. This strategy preserves cell-level location information while limiting each paging request to one cell.

For larger fleets, neighboring cells can be grouped into larger location areas. This reduces location-update signaling but increases the number of cells paged per request.

## 8. Mobility Processing Capacity

Each location update:

- Occupies the allocated resource for 0.5 s
- Requires four processing transactions

The allocated processing capacity is 1,728 transactions/h.

For the 10-bus baseline, the three-location-area configuration produces:

- Offered load: 0.0333 Erlangs
- Processing workload: 960 transactions/h
- Processing utilization: 55.56%

For the 30-bus stress condition:

- Baseline three-location-area utilization: 166.67%
- Revised two-location-area utilization: 83.33%

The baseline three-location-area configuration is retained for the 10-bus service. For a larger fleet, neighboring cells are combined into two location areas. This redesign reduces the processing utilization, although additional processing and network resources may still be required.

## 9. Handoff Model

The handoff analysis uses:

- Base-station spacing: 1,666.67 m
- Serving-RSS threshold: −76 dBm
- Nominal cell boundary: 1,000 m
- Bus speed: 60 km/h
- RSS handoff margins from 0 to 4 dB

The selected handoff rule requires:

1. Serving RSS below −76 dBm
2. Target RSS at least 2 dB stronger than serving RSS

The selected 2-dB margin triggers handoff at approximately 928.85 m and leaves approximately 4.27 s before the assumed cell boundary.

A 4-dB margin is infeasible because it triggers the handoff beyond the assumed 1-km boundary.

## 10. Parameter-Sweep Figures

The parameter-sweep figures vary one design parameter while keeping the remaining network parameters fixed. Each figure shows the resulting performance trend and identifies the selected operating point or design limit.

- Figure 12: Bus-report period versus average uplink demand and distance between reports
  - Reporting-period range: 5–10 s
  - The average uplink demand decreases from 3.2 to 1.6 kbit/s.
  - The distance between reports increases from 83.3 to 166.7 m.
  - The 5-s reporting period is retained to provide more frequent location updates.

- Figure 13: User-delivery delay versus downlink rate
  - Downlink-rate range: 100–1,000 kbit/s
  - The 2-s delay requirement is satisfied at approximately 344 kbit/s.
  - The selected 500-kbit/s Route A downlink gives a modeled delay of 1.593 s.

- Figure 14: Bus-to-server delay versus uplink resource allocation
  - Resource-allocation range: 2–5%
  - The modeled delay decreases from 3.153 s at 2% to 1.349 s at 5%.
  - The minimum feasible allocation is approximately 3.24%.
  - The 5% allocation is retained to provide additional delay margin under congestion.

- Figure 15: Location-update demand versus bus speed
  - Bus-speed range: 10–60 km/h
  - Location-update demand increases from 40 to 240 LUs/h.
  - The 60-km/h operating point is used as the conservative mobility condition.

- Figure 16: Processing utilization versus fleet size
  - Fleet-size range: 5–30 buses
  - The baseline three-location-area configuration exceeds the 100% capacity limit at approximately 18 buses.
  - At 30 buses, baseline utilization reaches 166.67%.
  - The revised two-location-area configuration reduces utilization to 83.33% at 30 buses.
  - The three-location-area design is retained for the 10-bus baseline, while the two-location-area design is considered for the larger fleet.

- Figure 17: Handoff time margin versus RSS handoff margin
  - RSS-margin range: 0–4 dB
  - Increasing the RSS margin reduces the time available for handoff completion.
  - The selected 2-dB margin leaves 4.27 s before the assumed cell boundary.
  - A 4-dB margin triggers handoff beyond the assumed boundary and is therefore infeasible.

The calculation notes and supporting tables for Figures 12–17 are included in the calculations and handwritten folders.

## 11. Repository Contents

README.md

calculations/

figures/

handwritten/

The folders contain:

- calculations: Calculation tables, formulas, and numerical results
- figures: Figures and plots used in the final report
- handwritten: Representative handwritten calculation images

If included, the final report and presentation can be stored in the report and presentation folders.

## 12. Reproduction Steps

1. Review the fixed network parameters and assumptions.
2. Convert packet sizes from bytes to bits.
3. Calculate the Nyquist and Shannon capacities.
4. Add TCP, IPv4, and local-link overhead.
5. Calculate average and simultaneous traffic demands.
6. Determine the bottleneck rate for each communication path.
7. Calculate the end-to-end batch delays.
8. Calculate mobility-event and location-update rates.
9. Calculate processing utilization for different fleet sizes.
10. Calculate RSS threshold and handoff-margin trigger distances.
11. Calculate the remaining distance and handoff time margin.
12. Use the resulting tables to generate Figures 12–17.

## 13. Main Design Recommendation

The recommended baseline design is:

- Three serving cells
- Cell-based location updates
- Route A for server-to-user delivery
- 5% uplink resource allocation for bus reports
- A −76-dBm serving-RSS threshold
- A 2-dB relative RSS handoff margin

The baseline design satisfies the modeled traffic and delay requirements for the 10-bus scenario.

## 14. Software and Tools

The project materials were prepared using:

- Microsoft Excel for calculation tables and plots
- A word processor for report preparation
- GitHub for version control and file sharing
- Handwritten calculations for representative derivations

No external software package is required to review the calculation tables and figures.

## 15. Limitations

The analysis uses simplified assumptions, including:

- Free-space propagation
- Fixed SNR
- Uniform bus distribution
- Constant bus speed
- Fixed processing delays
- Batch transmission
- No fading, shadowing, interference, retransmissions, or queueing variation

Therefore, the results represent analytical design estimates rather than measured deployment performance. Field measurements or more detailed simulation are required before deployment.
