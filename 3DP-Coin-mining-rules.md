According to the [White Paper](https://3dpass.org/3DPass_white_paper.pdf) there is some mining rules every miner have to follow to get rewarded from the 3DPass blockchain network.

Here is the rules:  
1. New block target time: 1 block per 6 seconds; 
3. Each 2430000 blocks there is a difficulty step up involving “+0” requirement to be added at the front of the new block hash. So, in order to create a new block after “climbing” over the step and get rewarded, someone has to pick up a unique 3D object, the new block hash would include one more zero at the front like in the examples below:  

> HASH ID example, from genesis block to the block number 2430000:
> “090ae6b23e2192fa4c2fb40cddad6e8537e2b437c49ff9fb227cf32c4e4085fc”;

> from the block number 24300001 to 4860000:
> “008cfda2b4811bf2ff1fe3ab92b38e64fc134d98c3dc8764eb8641a477b77a47”;

> from the block number 34020001 to 36450000:
> “00000000000000f2ff1fe3abr6bt8e64fc134d98c3dc8764eb8641aff7b7sa4f”, etc.  

4. There is a difficulty adjustment rule which serves to maintain the network velosity around the block target time (1 block per 6 seconds) in average. Because of the network hashrate volatility we have to be able to make the mining issue harder and easier to solve in order to ensure the certain amount of blocks to be produced for the aggregation period (1 min, 1 hour, 1 day, 1 week, etc). 

Note that neither of the rules above touches the objects submitted not in the reason of getting mining rewards. So, miners have to strict the rules but the other users don’t. They might submit any objects they want, of course, being charged 3DP for the authenticity validation service provided by miners while they're constructing a new block. So, they have all the authority at the moment to validate either the object just mined and the users' commercial ones.

Once new block is produced, it’s getting waited to be chosen as a parent block for the next new block. The block reaches maturity after 100 confirmations (100 blocks built on top) and gets finalized according to [GRANDPA](https://polkadot.network/blog/polkadot-consensus-part-2-grandpa/) protocol.

Learn more about [new block production in Proof of Scan](https://3dpass.org/proof_of_scan.html#new_block_rules)