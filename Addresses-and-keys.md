## Keypair types

3DPass allows for the creation and management of different types of crypto. There are `ed25519` (Edwards) and `sr25519` (schnorrkel) types supported. 
- `sr25519` (schnorrkel) - regular addresses
- `ed25519` (Edwards) - GRANDPA finalization

## Address format
The `ss58Format:` is used to format addresses for 3DPass:
- `ss58Format: 71` - mainnet
- `ss58Format: 72` - testnet
 
For example, to generate mainnet account you need to specify both the type and the format like that `type: 'sr25519', ss58Format: 71`.

## @polkadot/keyring 

Use these [guidelines](https://polkadot.js.org/docs/keyring/start/create) to create addresses and keys using @polkadot/keyring 

## 3DPass web wallet examples
3DPass [web wallet](https://github.com/3Dpass/wallet) uses @polkadot/keyring. Follow the code examples down below as a reference to its exact implementation:
- [Dependencies](https://github.com/3Dpass/wallet/blob/main/package.json)
- [Generate address](https://github.com/3Dpass/wallet/blob/main/app/components/dialogs/DialogCreateAddress.tsx#L25)
- [Import Account](https://github.com/3Dpass/wallet/blob/main/app/components/wallet/Wallet.client.tsx#L63)


## Node Terminal cli commands

- In order to generate an account (address, keys and mnemonic seed phrase) via terminal use the following:
```
./target/release/poscan-consensus generate-mining-key --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json
```
The output would be like that: 
```
Public key: 0xccc201f5b3e7036c5ea534096d75befbda68a9b285025csd7105bc4726f02f7e
Secret seed: fog olympic thrive recall allow page hood damage october curtain degrwe bubble
Address: d1GtBxnPwRZVez7VsQ9H7MskPn34H59RddrR9yXqhgDYsqC3t
```
Notice, the key will be imported in the keystore `~/3dp-chain/chains/3dpass/keystore`

- In order to import the account previously generated somewhere else (e.x.in the [wallet](https://wallet.3dpass.org/)) into the keystore use the command below: 
```
./target/release/poscan-consensus import-mining-key 'your secret seed phrase' --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json
```

- In order to generate GRANDPA keys for your account you have to utilize `ed25519` type. Use the following: 
```
./target/release/poscan-consensus key inspect --password-interactive --scheme Ed25519 "your secret seed phrase from your mining account"
```
The output would be like that: 
```
Secret phrase `fog olympic thrive recall allow page hood damage october curtain degrwe bubble` is account:
  Secret seed:      0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3
  Public key (hex): 0x23dad301fa6165b70bf538ca3be304ad418232c76814b38223c57d69bf2b28d1
  Account ID:       0x23dad301fa6165b70bf538ca3be304ad418232c76814b38223c57d69bf2b28d1
  SS58 Address:     5CsiY8RKbWM2UN2rdjg8mKcoELWr366EAPMu6FQsWLFs373Q
```

- In order to insert your GRANDPA key into the keystore the following command is required:
```
./target/release/poscan-consensus key insert --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json --scheme Ed25519 --suri 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3 --key-type gran
```
`--suri` is your Secret seed for Grandpa (not a Secret phrase, but this one `0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3` in the example above) 
