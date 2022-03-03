According to the [White Paper](https://3dpass.org/3DPass_white_paper.pdf) there is some mining rules every miner have to follow to get rewarded from the 3DPass blockchain network.

Here is the rules:  
1. New block time: 1 block per 6 seconds; 
3. Each 243000 blocks there is a difficulty step up involving “+0” requirement to be added at the front of HASH IDs. 

In order to create a new block after “climbing” over the step and get rewarded, someone has to pick up a unique 3D object (or just its 3D model generated) the Hash ID of which would include one more zero at the front. 

> HASH ID example, from genesis bloc to the bloc number 243000:
> “090ae6b23e2192fa4c2fb40cddad6e8537e2b437c49ff9fb227cf32c4e4085fc”;

> from the block number 243001 to 486000:
> “008cfda2b4811bf2ff1fe3ab92b38e64fc134d98c3dc8764eb8641a477b77a47”;

> from the block number 3402001 to 3645000:
> “00000000000000f2ff1fe3abr6bt8e64fc134d98c3dc8764eb8641aff7b7sa4f”, etc.  

Note that neither of these rules touches the objects submitted not in the reason of getting
mining rewards. 

So, miners have to strict these rules, but the other users don’t. They might submit any objects they want, of course, being charged 3DP coins for the validation service.  

Ones new block is produced it’s getting waited for confirmations from validators. The
block reaches maturity according to GRANDPA protocol.