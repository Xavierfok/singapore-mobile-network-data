# Singapore mobile network data

Monthly measurements of how Singapore's mobile networks behave, taken from real SIM cards in our own racks in Singapore. Published by [Singapore Mobile Proxy](https://singaporemobileproxy.com/?utm_source=github&utm_medium=repo&utm_campaign=network_data) alongside each month's written report.

The data is aggregated. We do not publish the public IP addresses of individual lines.

## Reports

| Month | Written report | Data |
| --- | --- | --- |
| December 2026 | [Singapore mobile network report: December 2026](https://singaporemobileproxy.com/blog/singapore-mobile-network-report-december-2026?utm_source=github&utm_medium=repo&utm_campaign=network_data) | [`data/2026-12/`](data/2026-12/) |

## Files (one folder per month, same columns every month)

| File | What it holds |
| --- | --- |
| `exit_networks.csv` | Lines per SIM brand, the network (ASN) they exit from, and the address range seen (last two octets masked) |
| `address_concentration.csv` | Per network: lines, distinct public addresses, /24 blocks, addresses shared by two of our lines at once |
| `address_changes.csv` | Per network: lines that kept or changed their public address between two snapshots |
| `download_speed.csv` | 25 MB plain-HTTP download per carrier, per round, per destination |
| `latency.csv` | Ping to 8.8.8.8 per carrier |

## Method, December 2026

- **Addresses:** two snapshots of every line's public address, 5 Dec 2026 14:22 UTC and 6 Dec 2026 01:43 UTC (11 h 21 min apart), then looked up in the public registry. 174 lines in the first snapshot, 172 in both. Singtel network = Singtel, Vivifi and ZYM Mobile SIMs; M1 network = M1 and Circles SIMs.
- **Speed and latency:** three unrented phones in one rack, Wi-Fi off, all on 4G LTE, downloading the same 25 MB file at the same moment, three rounds per destination, 9 Dec 2026. Timed end to end, so the figures include connection setup: "how long a 25 MB file takes", not peak radio speed.

## Limits (read before quoting)

- One rack location in Singapore. Other areas may get other address pools and other speeds.
- Some lines are rented, and renters can ask for a new address at any time. Treat `changed_address` as an upper bound on what the carrier did on its own.
- Speed: one phone per carrier, one 3-minute window. It is not a carrier ranking. The Vultr destination capped every carrier at about 16-17 Mbit/s, which shows the destination matters more than the carrier.
- We only see our own lines. Each carrier's real pool is larger.

## Licence

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Singapore Mobile Proxy" and link to this repository.

## Citing

> Singapore Mobile Proxy (2026). *Singapore mobile network data*, December 2026. https://github.com/Xavierfok/singapore-mobile-network-data
