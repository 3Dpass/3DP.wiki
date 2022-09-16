3Dpass network implicates a provable finality protocol called GRANDPA which guarantees blocks to reach finality in opposite of probabilistic finality (e.x. Nakamoto protocol which first was applied in Bitcoin). Please refer to the [GRANDPA paper](https://polkadot.network/blog/polkadot-consensus-part-2-grandpa/) to read full description of the protocol.

The block Author produced a correct block takes the authority to vote for the best chain, as long as it has put 100 000 - 400 000 P3D on a collateral. Authority set consists of block authors eligible to vote, and 2/3 votes of which is required to make the final decision. After the voting is complete there would be no chance to re-select the best chain.

## Blocks finalized
Usually, Best Block Finalized is not fallen the Best Block farther than 2 blocks behind. However, block production (mining) doesn't depend on finalization, and sometimes it might not be the case. Notice, the only blocks finalized should be considered 100% reliable. 

There is a probability for blocks produced but not yet finalized to get in the fork once the best chain is restructured. 

