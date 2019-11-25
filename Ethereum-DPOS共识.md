# Ethereum DPOS共识

### 1、编辑和编译
前提在制定目录下创建data文件和genesis.json两个文件
> $ make all

只编辑geth可以采用下面命令
> $ make geth

### 2、配置文件
初始化块文件gengesis.json设置如下

```python
   {
   "config": {
           "chainId": 1,
           "homesteadBlock": 0,
           "eip155Block": 0,
           "eip158Block": 0
   },
   "nonce": "0x0000000000000042",
   "difficulty": "0x020000",
   "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
   "coinbase": "0x0000000000000000000000000000000000000000",
   "timestamp": "0x00",
   "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
   "extraData": "",
   "gasLimit": "0x4c4b40",
   "alloc": {
      "0x0000000000000000000000000000000000000001": {"balance": "111111111"},
      "0x0000000000000000000000000000000000000002": {"balance": "222222222"}
   }
}
```

### 3、初始化genesis.json文件
> $ geth init genesis.json

### 4、进入geth管理后台
> $ geth --datadir=./data --rpcaddr 0.0.0.0 --networkid 1 --rpcapi net,eth,personal,web3,txpool --fast --cache=512 --nodekey=boot.key console

成功后如下：

```sh
   WARN [05-13|17:02:00] No validator set and no accounts found as default
WARN [05-13|17:02:00] No coinbase set and no accounts found as default
INFO [05-13|17:02:00] Starting peer-to-peer node               instance=Geth/v1.7.4-stable/darwin-amd64/go1.9.2
INFO [05-13|17:02:00] Allocated cache and file handles         database=/Users/caixinqi/Documents/Golib/src/github.com/meitu/data/geth/chaindata cache=512 handles=1024
INFO [05-13|17:02:00] Writing default main-net genesis block
INFO [05-13|17:02:00] Initialised chain configuration          config="{ChainID: 5 Homestead: 0 DAO: <nil> DAOSupport: false EIP150: 0 EIP155: 0 EIP158: 0 Byzantium: 0 Engine: dpos}"
INFO [05-13|17:02:00] Initialising Ethereum protocol           versions="[63 62]" network=1
INFO [05-13|17:02:00] Loaded most recent local header          number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Loaded most recent local full block      number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Loaded most recent local fast block      number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Regenerated local transaction journal    transactions=0 accounts=0
INFO [05-13|17:02:00] Starting P2P networking
INFO [05-13|17:02:02] UDP listener up                          self=enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303
INFO [05-13|17:02:02] RLPx listener up                         self=enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303
INFO [05-13|17:02:02] IPC endpoint opened: /Users/caixinqi/Documents/Golib/src/github.com/meitu/data/geth.ipc
Welcome to the Geth JavaScript console!

 instance: Geth/v1.7.4-stable/darwin-amd64/go1.9.2
  modules: admin:1.0 debug:1.0 dpos:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0

>
```

创建账户

```sh
   Fatal: Option "nodekey": open boot.key: no such file or directory
meitu$ ./go-ethereum/build/bin/geth --datadir=./data --rpcaddr 0.0.0.0 --networkid 1 --rpcapi net,eth,personal,web3,txpool --fast --cache=512 console
WARN [05-13|17:02:00] No validator set and no accounts found as default
WARN [05-13|17:02:00] No coinbase set and no accounts found as default
INFO [05-13|17:02:00] Starting peer-to-peer node               instance=Geth/v1.7.4-stable/darwin-amd64/go1.9.2
INFO [05-13|17:02:00] Allocated cache and file handles         database=/Users/caixinqi/Documents/Golib/src/github.com/meitu/data/geth/chaindata cache=512 handles=1024
INFO [05-13|17:02:00] Writing default main-net genesis block
INFO [05-13|17:02:00] Initialised chain configuration          config="{ChainID: 5 Homestead: 0 DAO: <nil> DAOSupport: false EIP150: 0 EIP155: 0 EIP158: 0 Byzantium: 0 Engine: dpos}"
INFO [05-13|17:02:00] Initialising Ethereum protocol           versions="[63 62]" network=1
INFO [05-13|17:02:00] Loaded most recent local header          number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Loaded most recent local full block      number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Loaded most recent local fast block      number=0 hash=f7973e…d25ea5 td=17179869184
INFO [05-13|17:02:00] Regenerated local transaction journal    transactions=0 accounts=0
INFO [05-13|17:02:00] Starting P2P networking
INFO [05-13|17:02:02] UDP listener up                          self=enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303
INFO [05-13|17:02:02] RLPx listener up                         self=enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303
INFO [05-13|17:02:02] IPC endpoint opened: /Users/caixinqi/Documents/Golib/src/github.com/meitu/data/geth.ipc
Welcome to the Geth JavaScript console!

 instance: Geth/v1.7.4-stable/darwin-amd64/go1.9.2
  modules: admin:1.0 debug:1.0 dpos:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0
  
> personal.newAccount("123456")
"0xafe60d265861c1b113b2939f8e0a1faa476b956d"
> eth.getBalance(eth.coinbase)
0
> eth
{
  accounts: ["0xafe60d265861c1b113b2939f8e0a1faa476b956d"],
  blockNumber: 0,
  coinbase: "0xafe60d265861c1b113b2939f8e0a1faa476b956d",
  compile: {
    lll: function(),
    serpent: function(),
    solidity: function()
  },
  defaultAccount: undefined,
  defaultBlock: "latest",
  gasPrice: 18000000000,
  hashrate: 0,
  mining: false,
  pendingTransactions: [],
  protocolVersion: "0x3f",
  syncing: false,
  validator: "0xafe60d265861c1b113b2939f8e0a1faa476b956d",
  call: function(),
  contract: function(abi),
  estimateGas: function(),
  filter: function(options, callback, filterCreationErrorCallback),
  getAccounts: function(callback),
  getBalance: function(),
  getBlock: function(),
  getBlockNumber: function(callback),
  getBlockTransactionCount: function(),
  getBlockUncleCount: function(),
  getCode: function(),
  getCoinbase: function(callback),
  getCompilers: function(),
  getGasPrice: function(callback),
  getHashrate: function(callback),
  getMining: function(callback),
  getPendingTransactions: function(callback),
  getProtocolVersion: function(callback),
  getRawTransaction: function(),
  getRawTransactionFromBlock: function(),
  getStorageAt: function(),
  getSyncing: function(callback),
  getTransaction: function(),
  getTransactionCount: function(),
  getTransactionFromBlock: function(),
  getTransactionReceipt: function(),
  getUncle: function(),
  getValidator: function(callback),
  getWork: function(),
  iban: function(iban),
  icapNamereg: function(),
  isSyncing: function(callback),
  namereg: function(),
  resend: function(),
  sendIBANTransaction: function(),
  sendRawTransaction: function(),
  sendTransaction: function(),
  sign: function(),
  signTransaction: function(),
  submitTransaction: function(),
  submitWork: function()
}
> personal
{
  listAccounts: ["0xafe60d265861c1b113b2939f8e0a1faa476b956d"],
  listWallets: [{
      accounts: [{...}],
      status: "Locked",
      url: "keystore:///Users/caixinqi/Documents/Golib/src/github.com/meitu/data/keystore/UTC--2019-05-13T09-02-38.797691000Z--afe60d265861c1b113b2939f8e0a1faa476b956d"
  }],
  deriveAccount: function(),
  ecRecover: function(),
  getListAccounts: function(callback),
  getListWallets: function(callback),
  importRawKey: function(),
  lockAccount: function(),
  newAccount: function github.com/meitu/go-ethereum/console.(*bridge).NewAccount-fm(),
  openWallet: function github.com/meitu/go-ethereum/console.(*bridge).OpenWallet-fm(),
  sendTransaction: function(),
  sign: function github.com/meitu/go-ethereum/console.(*bridge).Sign-fm(),
  unlockAccount: function github.com/meitu/go-ethereum/console.(*bridge).UnlockAccount-fm()
}
> personal.newAccount("111111")
"0x7e137350e465b112801cf860a7d653c3c11f3681"
> eth.getBalance(eth.accounts[1])
0
> eth.accounts
["0xafe60d265861c1b113b2939f8e0a1faa476b956d", "0x7e137350e465b112801cf860a7d653c3c11f3681"]
> miner
{
  getHashrate: function(),
  setCoinbase: function(),
  setExtra: function(),
  setGasPrice: function(),
  setValidator: function(),
  start: function(),
  stop: function()
}
> miner.start(1)
INFO [05-13|17:08:05] Transaction pool price threshold updated price=18000000000
INFO [05-13|17:08:05] Starting mining operation
null
> ERROR[05-13|17:08:10] Failed to mint the block                 err="failed to decode validators: EOF"
ERROR[05-13|17:08:20] Failed to mint the block                 err="failed to decode validators: EOF"

>
>
>
>
> miner.stop()
true
> admin
{
  datadir: "/Users/caixinqi/Documents/Golib/src/github.com/meitu/data",
  nodeInfo: {
    enode: "enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303",
    id: "f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848",
    ip: "::",
    listenAddr: "[::]:30303",
    name: "Geth/v1.7.4-stable/darwin-amd64/go1.9.2",
    ports: {
      discovery: 30303,
      listener: 30303
    },
    protocols: {
      eth: {
        difficulty: 17179869184,
        genesis: "0xf7973e57ed8971315e30bfdc165f40ac095ec7bff57d58fc65f9e91b48d25ea5",
        head: "0xf7973e57ed8971315e30bfdc165f40ac095ec7bff57d58fc65f9e91b48d25ea5",
        network: 1
      }
    }
  },
  peers: [],
  addPeer: function(),
  exportChain: function(),
  getDatadir: function(callback),
  getNodeInfo: function(callback),
  getPeers: function(callback),
  importChain: function(),
  removePeer: function(),
  sleep: function github.com/meitu/go-ethereum/console.(*bridge).Sleep-fm(),
  sleepBlocks: function github.com/meitu/go-ethereum/console.(*bridge).SleepBlocks-fm(),
  startRPC: function(),
  startWS: function(),
  stopRPC: function(),
  stopWS: function()
}
> admin.peers
[]
> admin.nodeInfo
{
  enode: "enode://f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848@[::]:30303",
  id: "f3d33dfdc9d60e5763210c158e827a56ec57ddfb28e0b3b33b69663eea5ee0c4db1abc74293eb591324c586b1f7cc1f3deec91332ceb6cda54a9951e66aa3848",
  ip: "::",
  listenAddr: "[::]:30303",
  name: "Geth/v1.7.4-stable/darwin-amd64/go1.9.2",
  ports: {
    discovery: 30303,
    listener: 30303
  },
  protocols: {
    eth: {
      difficulty: 17179869184,
      genesis: "0xf7973e57ed8971315e30bfdc165f40ac095ec7bff57d58fc65f9e91b48d25ea5",
      head: "0xf7973e57ed8971315e30bfdc165f40ac095ec7bff57d58fc65f9e91b48d25ea5",
      network: 1
    }
  }
}
> INFO [05-13|18:02:00] Regenerated local transaction journal    transactions=0 accounts=0  
```
