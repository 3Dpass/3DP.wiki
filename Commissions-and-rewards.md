# Mining rewards

Miners put efforts to find a 3D object shape corresponding the rules govern whether or not a new block would be rewarded by the network. These are two rules of rewards
calculation: 
1. Starting from the block going after the genesis, mining rewards amount is established as 50 3DP per block, 
2. Every 2430000 blocks, simultaneously to the difficulty step up occasion, the amount of mining reward gets diminished dividing by 1.2.  


Given the fact that the network speed is 1 block per 6 sec, thus each difficulty step of 2430000 blocs would approximately take about 338 days. 

# Validation service fee

Regardless the object was published by a miner or any other user, it’s always up to Validators (NODEs) to decide how much 3DP is appropriate fee for the service in particular moment. It always comes to computing power, which needs for 3D object shape recognition to be applied, that costs energy, gear, etc.

Miners and other users propose a certain amount of fee by putting it into the slot along with a 3D object model. The measure of validation fee is 3DP/byte, where the byte is 1 byte of the 3D model file data to be processed. The whole validation fee divides among Validators got the processing done and got through the additional security token check Minimum commission amount is 1 Crumb/byte. Crumb is the indivisible unit equal to 0.0000000001 3DP.

# Transaction fee

We leverage a transaction fee mechanism as conventional as the most blockchain networks do. Any transaction might be attached to a new block by one of the validators accepting or not the fee amount set up by a sender. Minimum commission amount is 1 Crumb/byte, where the byte is 1 byte of the transaction weight.

  