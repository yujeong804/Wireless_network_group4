# Wireless_network_group4
# Real-Time Public Transport Monitoring Wireless Network

This repository contains the calculation files, analysis plots, and representative handwritten calculations for the Wireless Networks team project.

The project designs and evaluates a wireless network for real-time monitoring of public buses and delivery of bus information to passengers.

## Scenario

- 10 buses
- 100 concurrent users
- 5-km urban bus route
- Maximum bus speed: 60 km/h
- Bus report: 200 bytes every 5 seconds
- User update: 500 bytes every 10 seconds
- Three serving base stations
- Assumed cell radius: 1 km

## Repository contents

- `calculations/`: Excel files used for traffic, capacity, delay, mobility, and handoff calculations
- `figures/`: Parameter-sweep plots included in the final report
- `handwritten/`: Representative handwritten calculation images
- `report/`: Final report PDF, if included

## Main analyses

The repository includes analyses of:

1. Application traffic demand
2. Wireless link capacity
3. Protocol overhead and packet formation
4. End-to-end delay
5. Mobility-event generation
6. Location-update processing capacity
7. Handoff operating points
8. Handoff time margin for different RSS margins

## Baseline design results

- Theoretical wireless uplink capacity: 345.94 kbit/s
- Selected server-to-user route: Route A
- Modeled user-delivery batch delay: 1.593 s
- Baseline mobility-processing utilization: 55.56%
- Selected serving-RSS threshold: −76 dBm
- Selected relative RSS handoff margin: 2 dB

## How to reproduce the results

1. Open the Excel files in the `calculations/` folder.
2. Check the input parameters and formulas.
3. Recalculate the traffic, capacity, delay, mobility, and handoff values.
4. Compare the resulting values with the plots in the `figures/` folder.
5. The results should match the values reported in the final report.

## Software

The calculations and plots were prepared using Microsoft Excel.

No additional software packages are required.

## Notes

The results are analytical design estimates based on simplified propagation, traffic, delay, and mobility models. The report distinguishes theoretical calculations from measured deployment performance.
