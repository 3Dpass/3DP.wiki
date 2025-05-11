## Deterministic Blockchain Finality

The [Proof of Scan](https://3dpass.org/proof-of-scan) implementation is equipped with [GRANDPA](https://github.com/w3f/consensus/blob/master/pdf/grandpa.pdf) finality gadget, which guarantees for Best chain to reach finality in oppose to the probabilistic finality (e.x. Nakamoto protocol which first was applied in Bitcoin). PoA (Proof of Authority) concept is being used. There is an Authority set called Validators consisting of the most reliable nodes selected by the algorithm. They vote upon Best chain to ensure there is no way for it to get reorganized afterwards. This will determine the preservation of all the user assets and will make them available for transfer all the way trough the lifetime. Learn [how to become Validator](https://3dpass.org/mainnet#validator) in The Ledger of Things.

<img width="791" alt="best_chain_rule_dark" src="https://github.com/user-attachments/assets/54621745-2035-4698-9e92-711d8a8156df" />

## Deterministic vs Probabilistic finality

<img width="870" alt="deterministic_blockchain_finality_-3" src="https://github.com/user-attachments/assets/00c60937-9835-43db-afdc-7f700e4b4f14" />

Old conventional probabilistic approach (e.x. [Nakamoto protocol](https://bitcoin.org/bitcoin.pdf) first applied to Bitcoin or [single slot finality SSF](https://ethereum.org/en/roadmap/single-slot-finality/) in modern Ethereum) provides no guarantees that Best chain ever constructed cannot be reorganized at any blockchain hight. Although it is unlikely to happen, the probability for Best chain to reorganize from genesis to the current Best block is always there for such networks as Bitcoin, Ethereum and its forks.

<img width="848" alt="probabilistic_blockchain_finality_" src="https://github.com/user-attachments/assets/0d07d946-3d82-4544-b0c0-a538da2aadc2" />


## Validator set Implementation

Incentive mechanism:
Block finalizaton: 50% of total block rewards (the rest 50% goes to the block author)
The user objects processing: 50% of the object verification fee (paid by user)

GRANDPA (PoA) protocol is implemented in The Ledger of Things Node as a number of traits, such as: 
- [Validator set pallet](https://github.com/3Dpass/3DP/tree/main/pallets/validator-set) - to control the set of authorities, 
- [Session pallet](https://github.com/paritytech/substrate/tree/master/frame/session) - to ensure the rotation in the set, 
- [imOnline pallet](https://github.com/paritytech/substrate/tree/master/frame/im-online) - to check is everyone online in the set, 
- [Grandpa pallet](https://github.com/paritytech/substrate/tree/master/frame/grandpa) - GRANDPA PoA consesnsus protocol, 
- The `offenses pallet` - to detect the equivocation attack (voting for several different chains simultaneously)
