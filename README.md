# Web3Scout: Onchain Event Framework for DeFiPy

🔗 SPDX-Anchor: [anchorregistry.ai/AR-2026-5RJKqw5](https://anchorregistry.ai/AR-2026-5RJKqw5)

Web3Scout pulls onchain DeFi data from EVM chains — event retrieval, pool state
reads, and reorg-aware block monitoring — behind a small, stable API (`ABILoad`,
`ConnectW3`, `RetrieveEvents`, `FetchToken`). As of v1 it stands on its own (no
`eth_defi` dependency) and is the substrate DeFiPy — and anyone else — builds on.

## What it does

- **Events** — retrieve swaps and liquidity events via `RetrieveEvents`:
  Uniswap V2 / V3 and forks like Sushi (Swap, Mint, Sync, Burn, Transfer,
  Create), Balancer V2 (Vault `Swap` / `PoolBalanceChanged`), and Curve
  (`TokenExchange` / `AddLiquidity` / `RemoveLiquidity`).
- **State reads** — Uniswap V2 pair reserves and metadata (`FetchPairDetails`),
  plus bundled read ABIs for Balancer (V2 `Vault` / `WeightedPool`) and Curve
  (`StableSwap`) pool state.
- **Multi-protocol ABIs** — Uniswap V2/V3, Sushi, Balancer, Curve, and ERC-20
  ABIs resolvable through one `ABILoad(Platform.X, JSONContract.Y)` interface.
- **Reorg-aware monitoring** — detect and resolve chain reorganizations with
  `ReorganizationMonitor` / `JSONRPCReorganizationMonitor`.
- **Token metadata** — fetch ERC-20 details (symbol, decimals, …) with
  `FetchToken`.

## Installation 
```
> git clone https://github.com/defipy-devs/web3scout
> cd web3scout
> pip install .
```
or
```
> pip install Web3Scout
```

## Uni V2 Swap Events (Ethereum) Example

```
from web3scout import *

connect = ConnectW3("https://ethereum-rpc.publicnode.com")   # any Ethereum mainnet RPC
connect.apply()

pool = "0xB4e16d0168e52d35CaCD2c6185b44281Ec28C9Dc"
abi = ABILoad(Platform.SUSHI, JSONContract.UniswapV2Pair)
rEvents = RetrieveEvents(connect, abi)
last = rEvents.latest_block()
dict_events = rEvents.apply(EventType.SWAP, address=pool, start_block=last-50, end_block=last)
```

```javascript
{0: {'blockNumber': 20850123,
  'event': 'Swap',
  'address': '0xB4e16d0168e52d35CaCD2c6185b44281Ec28C9Dc',
  'blockHash': '0x…',
  'logIndex': 12,
  'transactionHash': '0x…',
  'transactionIndex': 3,
  'args': {'sender': '0x…', 'to': '0x…', 'amount0In': 2500000000, 'amount1In': 0,
           'amount0Out': 0, 'amount1Out': 731000000000000000}}}
```

## Uni V3 Mint Events (Ethereum) Example

```
from web3scout import *

connect = ConnectW3("https://ethereum-rpc.publicnode.com")   # any Ethereum mainnet RPC
connect.apply()

pool = "0x8ad599c3A0ff1dE082011EFDDc58f1908eb6e6D8"
abi = ABILoad(Platform.UNIV3, JSONContract.UniswapV3Pool)
rEvents = RetrieveEvents(connect, abi)
last = rEvents.latest_block()
dict_events = rEvents.apply(EventType.MINT, address=pool, start_block=last-500, end_block=last)
```

```javascript
{0: {'blockNumber': 20850123,
  'event': 'Mint',
  'address': '0x8ad599c3A0ff1dE082011EFDDc58f1908eb6e6D8',
  'blockHash': '0x…',
  'logIndex': 12,
  'transactionHash': '0x…',
  'transactionIndex': 3,
  'args': {'sender': '0x…', 'owner': '0x…', 'tickLower': 190800, 'tickUpper': 201000,
           'amount': 884887839988325, 'amount0': 39958320, 'amount1': 17912626000000000}}}
```

> Output values above are illustrative. Each example reads the USDC/WETH pool.

## Protocol Coverage

Beyond the Uniswap V2/V3 event examples above, Web3Scout bundles minimal, address-based read ABIs for additional protocols, resolvable through the same `ABILoad` interface:

- **Balancer** — V2 `Vault` and `WeightedPool`:
  `ABILoad(Platform.BALANCER, JSONContract.BalancerVault)` and
  `ABILoad(Platform.BALANCER, JSONContract.BalancerWeightedPool)`
- **Curve** — plain `StableSwap`:
  `ABILoad(Platform.CURVE, JSONContract.CurveStableSwap)`

These cover onchain state reads (pool tokens, balances, normalized weights, swap fee, amplification coefficient).

## Balancer Pool State (Ethereum) Example

The Balancer ABIs are read ABIs for onchain state. `ViewContract` reads every
zero-input getter on a pool in a single call; parameterized calls (such as the
Vault's `getPoolTokens`) use the contract proxy from `ABILoad(...).apply(w3, address)`.

```
from web3scout import *

connect = ConnectW3("https://ethereum-rpc.publicnode.com")   # any Ethereum mainnet RPC
connect.apply()
w3 = connect.get_w3()

# Balancer V2 80/20 BAL-WETH WeightedPool
pool_addr = "0x5c6Ee304399DBdB9C8Ef030aB642B10820DB8F56"
pool_abi  = ABILoad(Platform.BALANCER, JSONContract.BalancerWeightedPool)

# Read all zero-input getters at once (verbose=True prints each)
pool_state = ViewContract(connect, pool_abi, verbose=True).apply(pool_addr)
```

```javascript
[0] getPoolId()             b'\x5c\x6e\xe3\x04...'                     # 32-byte pool id
[1] getVault()              0xBA12222222228d8Ba445958a75a0704d566BF2C8
[2] getNormalizedWeights()  [800000000000000000, 200000000000000000]  # 80% / 20% (1e18)
[3] getSwapFeePercentage()  10000000000000000                         # 1% (1e18)
[4] totalSupply()           5939532974566875610332579
```

Pool token addresses and balances live on the Vault, keyed by the pool id:

```
vault = ABILoad(Platform.BALANCER, JSONContract.BalancerVault).apply(
    w3, "0xBA12222222228d8Ba445958a75a0704d566BF2C8")   # canonical Balancer V2 Vault

tokens, balances, last_change_block = vault.functions.getPoolTokens(
    pool_state["getPoolId"]).call()
```

## Curve Pool State (Ethereum) Example

`ViewContract` reads the zero-input getters (`A`, `fee`); the per-coin getters
take an index, so those go through the contract proxy.

```
from web3scout import *

connect = ConnectW3("https://ethereum-rpc.publicnode.com")   # any Ethereum mainnet RPC
connect.apply()
w3 = connect.get_w3()

# Curve 3pool (DAI / USDC / USDT)
pool_addr = "0xbEbc44782C7dB0a1A60Cb6fe97d0b483032FF1C7"
abi = ABILoad(Platform.CURVE, JSONContract.CurveStableSwap)

# Zero-input getters: A (amplification) and fee
state = ViewContract(connect, abi, verbose=True).apply(pool_addr)

# coins(i) / balances(i) take a coin index -> use the proxy
pool = abi.apply(w3, pool_addr)
for i in range(3):
    print(pool.functions.coins(i).call(), pool.functions.balances(i).call())
```

```javascript
[0] A()    4000
[1] fee()  1500000              # 1e10-scaled

0x6B175474E89094C44Da98b954EedeAC495271d0F 25363560802246588151552267    # DAI
0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 26437664222622                # USDC
0xdAC17F958D2ee523a2206206994597C13D831ec7 109352135725584               # USDT
```

> Output values above are illustrative; the addresses (Balancer V2 Vault, Curve
> 3pool, DAI/USDC/USDT) are the canonical Ethereum mainnet contracts.

## Balancer & Curve Events (Ethereum) Example

`RetrieveEvents(...).apply(EventType.X, address=...)` reads swaps and liquidity
events for Balancer and Curve — the same call used for Uniswap. `apply()` returns
one generic record per event — `{blockNumber, event, address, transactionHash, …,
args}` — where `args` holds the decoded event fields.

**Curve** events are emitted by the pool:

```
from web3scout import *

connect = ConnectW3("https://ethereum-rpc.publicnode.com")   # any Ethereum mainnet RPC
connect.apply()

pool = "0xbEbc44782C7dB0a1A60Cb6fe97d0b483032FF1C7"   # Curve 3pool
rEvents = RetrieveEvents(connect, ABILoad(Platform.CURVE, JSONContract.CurveStableSwap))
last = rEvents.latest_block()

swaps = rEvents.apply(EventType.SWAP,             address=pool, start_block=last-50,  end_block=last)
adds  = rEvents.apply(EventType.ADD_LIQUIDITY,    address=pool, start_block=last-500, end_block=last)
rems  = rEvents.apply(EventType.REMOVE_LIQUIDITY, address=pool, start_block=last-500, end_block=last)
```

```javascript
{0: {'blockNumber': 20850123,
  'event': 'TokenExchange',
  'address': '0xbEbc44782C7dB0a1A60Cb6fe97d0b483032FF1C7',
  'transactionHash': '0x…',
  'logIndex': 71,
  'args': {'buyer': '0x…', 'sold_id': 1, 'tokens_sold': 250000000000,
           'bought_id': 2, 'tokens_bought': 249981044}}}
```

**Balancer** events live on the canonical Vault, keyed by `poolId` — pass the Vault
address (`Addr.BALANCER_V2_VAULT`) and scope to one pool with `argument_filters`:

```
w3 = connect.get_w3()
pool_id = ABILoad(Platform.BALANCER, JSONContract.BalancerWeightedPool) \
    .apply(w3, "0x5c6Ee304399DBdB9C8Ef030aB642B10820DB8F56").functions.getPoolId().call()

rEvents = RetrieveEvents(connect, ABILoad(Platform.BALANCER, JSONContract.BalancerVault))
last = rEvents.latest_block()

# one pool's swaps (omit argument_filters to read every pool's swaps)
swaps = rEvents.apply(EventType.SWAP, address=Addr.BALANCER_V2_VAULT,
                      argument_filters={'poolId': pool_id},
                      start_block=last-50, end_block=last)

# joins + exits: Balancer emits a single PoolBalanceChanged; the sign of the
# `deltas` array distinguishes add (>0) from remove (<0)
liq = rEvents.apply(EventType.POOL_BALANCE_CHANGED, address=Addr.BALANCER_V2_VAULT,
                    argument_filters={'poolId': pool_id},
                    start_block=last-500, end_block=last)
```

> The bundled Curve liquidity ABIs (`AddLiquidity` / `RemoveLiquidity`) are sized
> for 3-coin pools (e.g. 3pool); swap reads work for any plain pool.

## Sushi Uniswap V2: Polygon 

* Events (ie, Swap, Mint, Sync, Burn, Transfer): see [notebook](https://github.com/defipy-devs/web3scout/blob/main/notebook/univ2/test_univ2_events.ipynb)

## Uniswap V3: Polygon

* Events (ie, Swap, Mint, Burn, Create): see [notebook](https://github.com/defipy-devs/web3scout/blob/main/notebook/univ3/test_univ3_events.ipynb)



## Testing

Run the full test suite from the repo root:

```
> python -m pytest tests/ -v
```

Tests cover bug fixes and regression checks across:

- **conversion** — hex/bytes string conversion
- **fetch_token** — error handling in token metadata fetches
- **deploy** — contract deployment class references
- **abi_load** — import path corrections
- **balancer_abi / curve_abi** — Balancer and Curve ABI, enum and packaging surface
- **events_swaps / events_liquidity** — Balancer and Curve event decoding
- **smoke_import** — the installed package imports and exposes its public symbols
- **reorg_monitor** — chain reorganization monitoring imports
- **block_header** — BlockHeader dataclass (extracted from eth_defi)
- **token** — ERC-20 token creation
- **base_utils** — port scanning utilities

### Requirements

```
> pip install pytest
```

## License
Web3Scout is licensed under the Apache License, Version 2.0.  
See [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for details.  
Portions of this project may include code from third-party projects under compatible open-source licenses.

