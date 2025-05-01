## Key assumptions

1. The first key assumption on the Proof of Scan [PoW component](https://github.com/3Dpass/3DP/wiki/Proof-of-Scan:-PoW-component-(ASIC%E2%80%90resistant)#pow-task-1-node--1-vote-asic-resistant) protocol is 3D object shape unique geometric characteristics are used for `nonce` – the output of Grid2d recognition algorithm implemented in the [pass3d](https://github.com/3Dpass/pass3d) tool as well as its WASM version [p3d](https://github.com/3Dpass/p3d). 
2. The second assumption is the miner can generate the objects way much faster than the Node can handle. The Node is the [bottleneck](https://github.com/3Dpass/3DP/wiki/Proof-of-Scan:-PoW-component-(ASIC%E2%80%90resistant)).
3. The third assumption is the block production and picking up `nonce` (mining) cannot be separated form each other, due to the [proof of context](https://github.com/3Dpass/3DP/wiki/Proof-of-Scan:-PoW-component-(ASIC%E2%80%90resistant)#proof-of-context-rule) rule that requires the access to the actual full blockchain data base while engaged with mining.
4. The forth key assumption is the only the [straightforward direction](https://github.com/3Dpass/3DP/wiki/Proof-of-Scan:-PoW-component-(ASIC%E2%80%90resistant)#one-way-calculation) (`3D object -> pre_hash`) of picking `nonce` will have a chance to succeed. The reverse method of recovery 3D model out of the `pre_hash` is as `m^n` more difficult.  

## Miner 

The [miner](https://github.com/3Dpass/3DP/blob/main/miner.js) is a stand alone random 3D model generator. 

The miner generates random 3D models (`rock.obj`) with the [miner-libs](https://github.com/3Dpass/3DP/tree/main/miner-libs) and then uses the RPC [pushMiningObject](https://github.com/3Dpass/3DP/wiki/RPC-method-%22pushMiningObject%22) method to submit them to the Node at certain frequency referred to as the `interval`.

## Node

The [node](https://github.com/3Dpass/3DP) is the main block constructor that receives 3D models coming from Miner and adds them to a thread-safe queue for processing. The only feedback it provides to the Miner is whether the queue is currently busy - `1` or not - `0`. 

- Node must be synced and running "on idle" for the mining process to get started.

<img width="615" alt="node_on_idle" src="https://github.com/user-attachments/assets/a8bc0991-b949-46e7-b618-c3878c4acb03" />

- The number of threads allocated for mining can be set up with the `--threads 32` parameter. However, the CPU performance is normally capped by the `RAM + SSD` bottleneck resulting in partial usage of CPU.

## The interval auto adjustment
Once the Miner starts receiving the signal `1` indicating that the Node is currently busy and won't be able to handle new objects for a while, it adjusts the interval increasing it by 10%. If the Node comes back into operation signaling `0`, the Miner will react decreasing the interval by 10%. It will continue to regulate the frequency within the range of 100 - 10000 ms set up by default. 

Depending on the Node performance, default [parameters](https://github.com/3Dpass/3DP/blob/d56b6fb72a9913bd293c1d90b510803ab22b4107/miner.js#L18) could be adjusted to satisfy desired efficiency. 

Default settings: 

```
let interval = 3000;
const MIN_INTERVAL = 100;
const MAX_INTERVAL = 10000;
const ADJUSTMENT_PERCENT = 10;
```
- `let interval` - initial interval in ms the Miner starts from
- `MIN_INTERVAL` - the bottom of the range
- `MAX_INTERVAL` - the ceiling of the range
- `ADJUSTMENT_PERCENT` - the pace (acceleration speed in %)

Output: 

<img width="312" alt="miner_adjustments" src="https://github.com/user-attachments/assets/9fded5db-f751-41a4-af52-1ae879bc84e5" />





