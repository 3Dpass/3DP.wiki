## Accounts

### Master Account
Master account in The Ledger of Things (LoT) is defined by a mnemonic seed phrase which allows to derive various types of keys from. For example, it might look like this: 
```
debris minor crater swear crane whale clever into now tone grid proud
```
### Private Key
The private key represents a particular type of key derived from the seed phrase, and is referred to as `Secret Seed (hex)`:  
```
0x9d7bf7c1ef42c97a5545adc8275347e16a7788e32b861aac45916660856aaf7e
```
### Public Key
Any account can safely be verified by its public key:
```
0x23dad301fa6165b70bf538ca3be304ad418232c76814b38223c57d69bf2b28d1     
```
### Network Address
The address is a public key formatted to meet the network id.
- Mainnet (71):
```
d1GtBxnPwRZVez7VsQ9H7MskPn34H59RddrR9yXqhgDYsqC3t
```
- Testnet (72):
```
d7fJyRyHivFfDXsDs14oYgtqCt3scfHgaLT5NxHs5f6e5ycsN
```
## Key Types
LoT allows for creating and managing of different types of crypto. There are `ed25519` (Edwards) and `sr25519` (Schnorrkel) types supported. There is no difference in security between the `ed25519` and `sr25519` for simple signatures. At the same time, `sr25519` makes implementing more complex protocols safer. In particular, `sr25519` comes with safer version of many protocols like HDKD common in the Bitcoin and Ethereum ecosystem. 
- Master account (mnemonic seed phrase):
  - `sr25519` (Schnorrkel) - standard accounts designed to control funds with
  - `ed25519` (Edwards) - GRANDPA finalization
  - `sr25519` (Schnorrkel) - ImOnline key, derived from GRANDPA private key, to sign ImOnline heartbeat transactions

## SS58 Address Formatting

The default Substrate address format is SS58. The SS58 encoded address format is based on the Bitcoin Base-58-check format, but with a few modification specifically designed to suite Substrate-based chains. However, the SS58 address format provides a base-58 encoded value that can identify a specific account on any Substrate chain. Because different chains can have different ways of identifying accounts, the SS58 address is designed to be extensible. Follow [Substrate documentation](https://docs.substrate.io/reference/address-formats/) to learn more details.

Default SS58 Substrate address example:
```
SS58 Address: 5CsiY8RKbWM2UN2rdjg8mKcoELWr366EAPMu6FQsWLFs373Q
```

The `ss58Format:` type must be used to create LoT addresses:
- `ss58Format: 71` - mainnet
- `ss58Format: 72` - testnet
 
For example, in order to derive a mainnet standard account it is required to specify these types: `type: 'sr25519', ss58Format: 71`.
And these types are mandatory to derive the GRANDPA address: `type: 'ed25519', ss58Format: 71`.
The address type is set up in the chain specification file, e.g. [mainnetSpecRaw.json](https://github.com/3Dpass/3DP/blob/d56b6fb72a9913bd293c1d90b510803ab22b4107/mainnetSpecRaw.json#L25).

**LoT mainnet standard account example:**
```
Public key (account ID): 0xccc201f5b3e7036c5ea534096d75befbda68a9b285025csd7105bc4726f02f7e
Secret seed: fog olympic thrive recall allow page hood damage october curtain degrwe bubble
SS58 Address (formatted): d1GtBxnPwRZVez7VsQ9H7MskPn34H59RddrR9yXqhgDYsqC3t
```

## Cryptography
This is a high-level overview of the cryptography used in LoT. It assumes that you have some knowledge about cryptographic primitives that are generally used in blockchains such as hashes, elliptic curve cryptography (ECC), and public-private keypairs.

LoT uses Schnorrkel/Ristretto x25519 ("sr25519") as its key derivation and signing algorithm. Sr25519 is based on the same underlying [Curve25519](https://en.wikipedia.org/wiki/Curve25519) as its EdDSA counterpart, [Ed25519](https://en.wikipedia.org/wiki/EdDSA#Ed25519). However, it uses Schnorr signatures instead of the EdDSA scheme. Schnorr signatures bring some noticeable benefits over the ECDSA/EdDSA schemes. For one, it is more efficient and still retains the same feature set and security assumptions. Additionally, it allows for native multisignature through [signature aggregation](https://bitcoincore.org/en/2017/03/23/schnorr-signature-aggregation/).

The names Schnorrkel and Ristretto come from the two Rust libraries that implement this scheme, the [Schnorrkel](https://github.com/w3f/schnorrkel) library for Schnorrkel signatures and the [Ristretto](https://ristretto.group/ristretto.html) library that makes it possible to use cofactor-8 curves like Curve25519.

## Automated Scripts
There are two scripts in place which allow to create and set up all keys at one command:
- [keygen.sh](https://github.com/3Dpass/3DP/blob/main/keygen.sh) 
- [keygen_seed.sh](https://github.com/3Dpass/3DP/blob/main/keygen_seed.sh) 

Follow the [instruction](https://github.com/3Dpass/3DP?tab=readme-ov-file#set-up-your-keys) to set the Node's keys automatically. 

## Cli Manual Commands
### Node Keys Manual Set Up
If leveraging the script doesn't fit, the manual procedure will be as follows:
1. Generate your mining account (standard account, 'sr25519` type):
```
./target/release/poscan-consensus generate-mining-key --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json
```
Output: 
```
Public key: 0xccc201f5b3e7036c5ea534096d75befbda68a9b285025csd7105bc4726f02f7e 
Secret seed: fog olympic thrive recall allow page hood damage october curtain degrwe bubble 
Address: d1GtBxnPwRZVez7VsQ9H7MskPn34H59RddrR9yXqhgDYsqC3t
```
2. Register your mining key in the keystore:
```
./target/release/poscan-consensus import-mining-key 'your secret seed phrase' --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json
                    
```
3. Derive the key (`ed25519` type) for GRANDPA finalizaton from your seed phrase (THE SEED PHRASE FROM YOUR MINING ACCOUNT MUST BE USED):
```
./target/release/poscan-consensus key inspect --scheme Ed25519 "your secret seed phrase from mining account previously generated"
```
Output: 
```
Secret phrase fog olympic thrive recall allow page hood damage october curtain degrwe bubble is account:
   Network ID/Version: 71
   Secret seed: 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3 
   Public key (hex): 0x23dad301fa6165b70bf538ca3be304ad418232c76814b38223c57d69bf2b28d1
   Account ID: 0x23dad301fa6165b70bf538ca3be304ad418232c76814b38223c57d69bf2b28d1 
   SS58 Address: d1HqrBYq9qsTbBb4tQtnt9sLgh9UsS7XJbgQgr5Cb4CxH2xAd
```
4. Insert the GRANDPA key into the keystore:
```
./target/release/poscan-consensus key insert --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json --scheme Ed25519 --suri 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3 --key-type gran
```
- `--suri` is the Secret seed `hex` from GRANDPA key (in the example above: 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3)
- `--key-type gran` - GRANDPA key prefix

5. Insert the ImOnline key into the keystore:
```
./target/release/poscan-consensus key insert --scheme Sr25519 --base-path ~/3dp-chain/ --chain mainnetSpecRaw.json --key-type imon --suri 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3
```
- `--suri` is the Secret seed `hex` from GRANDPA key (in the example above: 0x4934fa3a959af00a0caccf2be77d82f4cbf2154c3c7bebc021f2c1573f44fbb3)
- `--key-type imon ` - ImOnline key prefix

6. Make sure you have the whole bunch of keys (Mining key, GRANDPA key and ImOnline key) in the keystore:
```
ls ~/3dp-chain/chains/3dpass/keystore
```
Well done! Explore additional cli commands down below.  

### Generating Keys
Use the `key generate` command to generate a random regular account and the key pair:
```
./target/release/poscan-consensus key generate --scheme Sr25519
```
- `--scheme` - `sr25519` (Schnorrkel) or `ed25519` (Edwards)

Output: 
```
Secret phrase: debris minor crater swear crane whale clever into now tone grid proud
Network ID: 71
Secret seed: 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a
Public key (hex): 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10
Account ID: 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
Public key (SS58): d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
SS58 Address: d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
```

### Inspecting addresses and keys
Use the `key inspect` command to display the the account details. Seed phrase, private key (hex), address or public key (hex) can be inspected.

#### Inspecting Public key by the Network address
```
./target/release/poscan-consensus key inspect d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
```
Output (if valid): 
```
Public Key URI `d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek` is account: 
  Network ID/Version: 71 
  Public key (hex): 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
  Account ID: 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
  Public key (SS58): d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek 
  SS58 Address: d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
```
Invalid address format will end up with the error:
```
Invalid phrase/URI given
```
#### Inspecting a network address by its public key
```
./target/release/poscan-consensus key inspect --public 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10
```
Output: 
```
Network ID/Version: 71 
Public key (hex): 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
Account ID: 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
Public key (SS58): d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek 
SS58 Address: d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
```
#### Inspecting Seed Phrase
Either, `sr25519` or `ed25519` type of key can be derived from a seed phrase:
```
./target/release/poscan-consensus key inspect --scheme Ed25519 "debris minor crater swear crane whale clever into now tone grid proud"
```
Output:
```
Secret phrase: debris minor crater swear crane whale clever into now tone grid proud 
Network ID: 71 
Secret seed: 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a 
Public key (hex): 0x6bfcaf1780f0c9f11ee93366c7cf0f24b0a77675966589c82398236da32024d3 
Account ID: 0x6bfcaf1780f0c9f11ee93366c7cf0f24b0a77675966589c82398236da32024d3 
Public key (SS58): d1EhJkMSTJQDgnkyet8kaB4QppPzYBX1XJWETKF8C2fv1ruxS 
SS58 Address: d1EhJkMSTJQDgnkyet8kaB4QppPzYBX1XJWETKF8C2fv1ruxS                  
```

#### Inspecting Private Key
The `sr25519` type of key is set up by default. For example, let's inspect the private key from the account above. It was was generated with `ed25519` type. 
```
./target/release/poscan-consensus key inspect 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a
```
Due to the fact that we didn't specify the type of key, the output will be in `sr25519`:
```
Secret Key URI 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a is account: 
  Network ID: 71 Secret seed: 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a 
  Public key (hex): 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
  Account ID: 0x0ed64e59d2d9c1c828a41a0f3cac53d92f99bc99df795e11b804c5ebb2c96b10 
  Public key (SS58): d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek 
  SS58 Address: d1CbAtpwbLAtLA6FXnDdR8FzwjqU9kKMYVWUzucaRvWzShEek
```
Let's set the type at `ed25519`: 
```
./target/release/poscan-consensus key inspect --scheme Ed25519 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a      
```
The `ed25519` output will be as follows: 
```
Secret Key URI 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a is account: 
  Network ID: 71 Secret seed: 0x3026a7ee1b5014b72287681c68e55b7eca44d11fcfb86254f1efec21845abf9a 
  Public key (hex): 0x6bfcaf1780f0c9f11ee93366c7cf0f24b0a77675966589c82398236da32024d3 
  Account ID: 0x6bfcaf1780f0c9f11ee93366c7cf0f24b0a77675966589c82398236da32024d3 
  Public key (SS58): d1EhJkMSTJQDgnkyet8kaB4QppPzYBX1XJWETKF8C2fv1ruxS 
  SS58 Address: d1EhJkMSTJQDgnkyet8kaB4QppPzYBX1XJWETKF8C2fv1ruxS
```

## @polkadot/keyring 

Use these [guidelines](https://polkadot.js.org/docs/keyring/start/create) to create/validate addresses and keys using @polkadot/keyring in any JavaScript projects.

## 3DPass web wallet examples
3DPass [web wallet](https://github.com/3Dpass/wallet) uses @polkadot/keyring. Follow the code examples down below as a reference to its exact implementation:
- [Dependencies](https://github.com/3Dpass/wallet/blob/main/package.json)
- [Generate address](https://github.com/3Dpass/wallet/blob/main/app/components/dialogs/DialogCreateAddress.tsx#L25)
- [Import Account](https://github.com/3Dpass/wallet/blob/main/app/components/wallet/Wallet.client.tsx#L63)

