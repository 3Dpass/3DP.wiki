# DEX (decentralized exchange) embedded module API
There is an embedded substrate DEX module called [Asset Conversion](https://github.com/3Dpass/3DP/tree/main/pallets/asset-conversion) implemented into the "Ledger of Things" runtime, which allows to swap one on-chain asset to another by means of a constant product formula. The pallet is based on [Uniswap V2](https://github.com/Uniswap/v2-core) logic.

## Overview

This pallet allows to:

  - create a liquidity pool for 2 assets
  - provide liquidity to the pool in exchange for its LP (Liquidity Pool) token
  - exchange the LP token back for the asset (or native coin) liquidity has been provided with
  - swap 2 assets for one another
  - query for the exchange price via the runtime call endpoint
  - query for the liquidity pool size

