# Ethereum fee expenditure: historical protocol-level analysis

**Historical research sample | 20 June–20 July 2023 | Network economics and quantitative analysis**

## Executive summary

The original research classified 15 high-expenditure Ethereum activity categories and examined how token swaps, asset transfers, stablecoins, NFT activity, rollup settlement and other workloads contributed to network expenditure.

Using the rounded ETH-denominated figures recorded in the historical report, the listed categories total approximately **38,866 ETH**. The two Uniswap router categories account for **42.4%** of that listed subtotal; the five largest entries account for **71.0%**.

These shares are calculations from the historical report's own figures, not shares of total Ethereum network expenditure.

## Historical input data

| Category | Reported ETH-denominated amount |
| --- | ---: |
| Uniswap Universal Router | 9,190 |
| Uniswap V2 Router 2 | 7,270 |
| ETH transfers | 4,370 |
| VMPX | 3,783 |
| Tether USDT | 2,970 |
| zkSync Era Validator Timelock | 1,970 |
| Arbitrum Sequencer Inbox | 1,650 |
| OpenSea Seaport 1.5 | 1,380 |
| MetaMask Swap Router | 1,090 |
| Optimism Batch Inbox | 993.16 |
| USDC | 973.42 |
| 1inch v5 Aggregation Router | 925.84 |
| zkSync Era Diamond Proxy | 799.63 |
| MEV bot category | 788.78 |
| CoinTool XEN Batch Minter | 712.31 |

Original report credits Ultrasound Money and a chart from The Block, updated 20 July 2023. [Ultrasound Money](https://ultrasound.money/) is the historical source named in the report. The exact archived chart and raw query are unavailable in this edition.

## Analysis

- The largest two entries represent swap-routing workloads. Aggregate expenditure may reflect both transaction volume and execution cost; a large total alone cannot establish inefficient code.
- Stablecoin activity, general transfers and NFT-related activity provide distinct sources of demand.
- Rollup-associated L1 contracts should be treated as their own workload group. Their spending cannot be inferred solely from the name of a contract or used to estimate total L2 fees.
- The concentration calculation helps prioritize further investigation; it is not evidence that these entries accounted for the same share of all network fees.

## Method and limitations

The original research identified high-expenditure entries and categorized their functions. This edited version adds transparent arithmetic: each share equals the relevant subtotal divided by 38,866.14 ETH. The original source did not preserve the exact fee/burn metric definition or raw historical query, so the input column is deliberately called a reported ETH-denominated amount rather than verified total transaction fees or gas units. The numbers are approximate and have not been independently reconstructed.

A reproducible follow-up would freeze the block interval, define the fee metric, identify contract addresses and labels, account for overlapping categories, and publish the query and raw output. No current ranking, fee forecast, or investment recommendation is implied.

**Portfolio relevance:** quantitative research, blockchain economics, workload classification, data interpretation and clear communication of measurement limits.