## Keypair types

3DPass allows for the creation and management of different types of crypto. There are `ed25519` (Edwards) and `sr25519` (schnorrkel) types supported. 
- `sr25519` (schnorrkel) - regular addresses
- `ed25519` (Edwards) - GRANDPA finalization

## Address format
The `ss58Format:` is used to format addresses for 3DPass:
- `ss58Format: 71` - mainnet
- `ss58Format: 72` - testnet
 
For example, to generate mainnet account you need to specify both the type and the format like that `type: 'sr25519', ss58Format: 71`.


 