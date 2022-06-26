This method allows to get 3D object, inherent to a certain block, out of the blockchain. The method is applicable only to the objects mined and being a part of the block header. It might be 

```bash
curl -H "Content-Type: application/json" -d 
'{"id":1, 
  "jsonrpc":"2.0", 
  "method": "poscan_getMiningObject", 
  "params": ["0x1e76d5f98d8a6047e6a2a7c999dd362cc62b3413b602c857917f3913e69b7c7e"]
 }' http://localhost:9933/
```

Where `0x1e76d5f98d8a6047e6a2a7c999dd362cc62b3413b602c857917f3913e69b7c7e` is the block hash

The output is a 3D model in obj format with `\n` added at the tail of each line. In order to format it into regular obj all you need to do is to cut off all `\n`.