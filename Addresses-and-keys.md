## Accounts

### Master Account
Master account in The Ledger of Things (LoT) is defined by a mnemonic seed phrase which allows to derive various types of keys from. For example, it might look like this: 
```
debris minor crater swear crane whale clever into now tone grid proud
```
### Private Key
The private key represents a particular type of key derived for the seed phrase:  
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

## SS58 Address Formatting

The default Substrate address format is SS58. The SS58 encoded address format is based on the Bitcoin Base-58-check format, but with a few modification specifically designed to suite Substrate-based chains. However, the SS58 address format provides a base-58 encoded value that can identify a specific account on any Substrate chain. Because different chains can have different ways of identifying accounts, the SS58 address is designed to be extensible. Follow [Substrate documentation](https://docs.substrate.io/reference/address-formats/) to learn more details.

Default SS58 Substrate address example:
```
SS58 Address: 5CsiY8RKbWM2UN2rdjg8mKcoELWr366EAPMu6FQsWLFs373Q
```

The `ss58Format:` type is used to create specific addresses for 3DPass:
- `ss58Format: 71` - mainnet
- `ss58Format: 72` - testnet
 
For example, in order to derive a mainnet standard account it is required to specify these types: `type: 'sr25519', ss58Format: 71`.
And these types are mandatory to derive the GRANDPA address: `type: 'ed25519', ss58Format: 71`.

**LoT mainnet standard account example:**
```
Public key (account ID): 0xccc201f5b3e7036c5ea534096d75befbda68a9b285025csd7105bc4726f02f7e
Secret seed: fog olympic thrive recall allow page hood damage october curtain degrwe bubble
SS58 Address (formatted): d1GtBxnPwRZVez7VsQ9H7MskPn34H59RddrR9yXqhgDYsqC3t
```

## Cryptography
This is a high-level overview of the cryptography used in LoT. It assumes that you have some knowledge about cryptographic primitives that are generally used in blockchains such as hashes, elliptic curve cryptography (ECC), and public-private keypairs.

LoT uses Schnorrkel/Ristretto x25519 ("sr25519") as its key derivation and signing algorithm. Sr25519 is based on the same underlying [Curve25519](https://en.wikipedia.org/wiki/Curve25519) as its EdDSA counterpart, [Ed25519](https://en.wikipedia.org/wiki/EdDSA#Ed25519). However, it uses Schnorr signatures instead of the EdDSA scheme. Schnorr signatures bring some noticeable benefits over the ECDSA/EdDSA schemes. For one, it is more efficient and still retains the same feature set and security assumptions. Additionally, it allows for native multisignature through [signature aggregation](https://bitcoincore.org/en/2017/03/23/schnorr-signature-aggregation/).

The names Schnorrkel and Ristretto come from the two Rust libraries that implement this scheme, the [Schnorrkel](https://github.com/w3f/schnorrkel) library for Schnorr signatures and the [Ristretto](https://ristretto.group/ristretto.html) library that makes it possible to use cofactor-8 curves like Curve25519.

## @polkadot/keyring 

Use these [guidelines](https://polkadot.js.org/docs/keyring/start/create) to create/validate addresses and keys using @polkadot/keyring in any JavaScript projects.

## 3DPass web wallet examples
3DPass [web wallet](https://github.com/3Dpass/wallet) uses @polkadot/keyring. Follow the code examples down below as a reference to its exact implementation:
- [Dependencies](https://github.com/3Dpass/wallet/blob/main/package.json)
- [Generate address](https://github.com/3Dpass/wallet/blob/main/app/components/dialogs/DialogCreateAddress.tsx#L25)
- [Import Account](https://github.com/3Dpass/wallet/blob/main/app/components/wallet/Wallet.client.tsx#L63)

