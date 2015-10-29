ConsenSys operates a public Ethereum testnet.

**Note: please do not mine on this network as that causes difficulty spikes and long block times after disconnecting.**

Note: Initial Account Nonce (IAN) is 2^20 (instead of 0 in all previous networks).
All accounts in the state trie have nonce >= IAN.
Whenever an account is inserted into the state trie it is initialised with nonce = IAN.
This will protect against replay attacks until 2^20.

The testnet runs on the networkid 2

The bootstrap node:

`enode://b1217cbaa440e35ed471157123fe468e19e8b5ad5bedb4b1fdbcbdab6fb2f5ed3e95dd9c24a22a79fdb2352204cea207df27d92bfd21bfd41545e8b16f637499@104.44.138.37:30303`



The genesis file is located here: 
 http://pastebin.com/raw.php?i=pAad0upj

# Connecting to the network
Run

`geth --testnet --networkid=2 --bootnodes=enode://b1217cbaa440e35ed471157123fe468e19e8b5ad5bedb4b1fdbcbdab6fb2f5ed3e95dd9c24a22a79fdb2352204cea207df27d92bfd21bfd41545e8b16f637499@104.44.138.37:30303 --genesis=./genesis.json`

Single file bash script: 
`bash <(curl http://pastebin.com/raw.php?i=eECUyNSv -L)`

### Syncing Issues

If you are having syncing issues, try manually adding a peer:

`admin.addPeer('enode://b1217cbaa440e35ed471157123fe468e19e8b5ad5bedb4b1fdbcbdab6fb2f5ed3e95dd9c24a22a79fdb2352204cea207df27d92bfd21bfd41545e8b16f637499@104.44.138.37:30303')`



### ETH Faucet TODO

The testnet has a faucet that's useful for acquiring ether without needing to mine. Simply run

`curl -X POST -d 'address=<my address>' http://testnet.consensys.net/faucet`

and you will receive 1000 ETH

This responds with the wei amount sent or "Rate limit exceeded". The address of the faucet is

`0x26ac60acb581516b175010730a2bcee041bb0099`

if you want to send some Ether back.