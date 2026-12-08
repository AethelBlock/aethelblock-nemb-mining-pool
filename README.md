# Nember (NEMB) mining pool — AethelBlock

Operator-maintained connection guide for Nember using **EmberPow**.

| Mode | Endpoint | Pool fee | Minimum payout |
| --- | --- | --- | --- |
| PPLNS | `stratum+tcp://nemb-pool.aethelblock.com:3086` | 1% | 1 NEMB |
| SOLO | `stratum+tcp://nemb-solo.aethelblock.com:3087` | 1% | 1 NEMB |

## Start mining

1. Open the [Nember setup and statistics page](https://aethelblock.com/nember/index.html?mode=pplns&lang=en).
2. Choose PPLNS or SOLO and use a miner that supports EmberPow. Follow the current coin-specific configuration instructions.
3. Set your own public receiving address; never share wallet seed phrases or private keys.
4. Check accepted shares and worker activity in the dashboard. Worker activity and immature rewards are separate from payable balance.

PPLNS distributes accepted block rewards according to eligible shares. SOLO assigns a block reward to the miner who finds it, less fees. Mining results depend on accepted blocks and network conditions.

## Public statistics API

[https://aethelblock.com/api/pools](https://aethelblock.com/api/pools) exposes separate records `nemb-pplns` and `nemb-solo`. Read live settings there before deploying a configuration; hashrate and miner counts change.

## Other available coins

NEB, NEXC, GAEL, PRL, QTC (Quantus), ETC, BTC, XMR, BEAM, RVN, XNA, ERG, ZANO, AE and ALPH. Each has its own setup and payout terms on [AethelBlock](https://aethelblock.com/).

Published by the AethelBlock operator. Documentation prepared with AI assistance; connection settings checked against the public pool API on 8 December 2026.
