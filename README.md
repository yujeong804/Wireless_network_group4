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

- Occupies resources for 0.5 s
- Requires four processing transactions

The allocated processing capacity is 1,728 transactions/h.

For the 10-bus baseline:

- Offered load: 0.0333 Erlangs
- Processing workload: 960 transactions/h
- Processing utilization: 55.56%

For a 30-bus fleet:

- Baseline utilization: 166.67%
- Revised two-location-area utilization: 83.33%

The two-location-area configuration is recommended for the larger fleet.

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

The parameter-sweep figures vary one parameter while keeping the remaining parameters fixed.

- Figure 12: Bus-report period versus uplink demand and distance between reports
- Figure 13: Downlink rate versus user-delivery delay
- Figure 14: Uplink resource allocation versus bus-to-server delay
- Figure 15: Bus speed versus location-update demand
- Figure 16: Fleet size versus processing utilization
- Figure 17: RSS handoff margin versus handoff time margin

The calculation notes and supporting tables for these figures are included in the calculations and handwritten folders.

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
