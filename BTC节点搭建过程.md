### 概况
从源代码安装bitcoin客户端的操作过程，分为以下7步

* 从github下载代码库
* 切换最新的版本
* 安装系统依赖库
* 运行autogen.sh脚本
* 运行configure脚本
* 运行make和make install
* 验证bitcoin安装成功

使用的Linux系统环境为：Linux Ubuntu 16.04 LTS 64bit，机器要求：4核8G 500G硬盘

#### 1.1 先从bitcoin的官方github下载代码库。
安装git的过程，就不再多说了，只需要一条命令apt install git就行了。
#### 1.2 拉包 git clone https://github.com/bitcoin/bitcoin
#### 1.3 安装需要依赖的系统工具，这里会用到Libtool、pkg-config、libboost、libdb工具包，需要提前安装。

```
> apt install libtool
> apt install pkg-config
> apt install libboost-all-dev
> apt install libdb5.3++-dev 
> apt install libevent-dev
```

#### 1.4 用./autogen.sh脚本进行编译
```
> ./autogen.sh 
```

#### 1.5 运行configure脚本
执行完成后，发现当前目标生了configure文件，然后运行configure文件。运行时，会出现一个BerkerlyDB的错误，它指定要求装4.8版本的BerkerlyDB。解决方法有2种，第1种，去下载对应版本的BerkerlyDB；第二种，跳过这一步的检查。我们先用第2种方法，跳过BerkeleyDB的兼容性检查。

```
> ./configure
configure: error: Found Berkeley DB other than 4.8, required for portable wallets (--with-incompatible-bdb to ignore or --disable-wallet to disable wallet functionality)
# 跳过BerkeleyDB的兼容性检查
> ./configure --with-incompatible-bdb
```

#### 1.6 执行make和make install

```
> make 
> make install
```

#### 1.7 验证bitcoin安装成功

验证bitcoin安装成功，有2个命令 bitcoin-cli和bitcoind。我们需要检查一下，是否这个启动命令，安装到在系统环境中。

* bitcoind，用于启动bitcoin的节点，同步账本数据
* bitcoin-cli，用于与bitcoind节点通信

查看启动命令的系统安装位置。

```
> which bitcoin-cli
/usr/local/bin/bitcoin-cli
> which bitcoind
/usr/local/bin/bitcoind
```

分别查看bitcoind 和 bitcoin-cli 命令的帮助信息。

```
> bitcoind -help
> bitcoin-cli -help
```

### 启动bitcoin节点
通过bitcoind命令启动bitcoin的核心客户端程序。运行前，我先要定义一个bitcoin.conf的配置文件，用于设置RPC-JSON的访问用户。

新建配置文件 .bitcoin/bitcoin.conf。设置rpc用户的账号和密码，请大家按照复杂密码设定要求设置。官方推荐的bitcoin.conf文件的配置项，[打开文件](https://github.com/bitcoin/bitcoin/blob/master/contrib/debian/examples/bitcoin.conf) 。

启动bitcoind服务端，并把数据写入到/data/btc目录，在控制台打印输出。

```
> bitcoind -datadir=/data/btc -conf=/root/.bitcoin/bitcoin.conf -printtoconsole
-05-30 01:51:06 Bitcoin Core version v0.16.0 (release build)
-05-30 01:51:06 InitParameterInteraction: parameter interaction: -whitelistforcerelay=1 -> setting -whitelistrelay=1
-05-30 01:51:06 Assuming ancestors of block 0000000000000000005214481d2d96f898e3d5416e43359c145944a909d242e0 have valid signatures.
-05-30 01:51:06 Setting nMinimumChainWork=000000000000000000000000000000000000000000f91c579d57cad4bc5278cc
-05-30 01:51:06 Using the 'sse4' SHA256 implementation
-05-30 01:51:06 Using RdRand as an additional entropy source
-05-30 01:51:06 Default data directory /root/.bitcoin
-05-30 01:51:06 Using data directory /data/btc
-05-30 01:51:06 Using config file /root/.bitcoin/bitcoin.conf
-05-30 01:51:06 Using at most 125 automatic connections (1024 file descriptors available)
-05-30 01:51:06 Using 16 MiB out of 32/2 requested for signature cache, able to store 524288 elements
-05-30 01:51:06 Using 16 MiB out of 32/2 requested for script execution cache, able to store 524288 elements
-05-30 01:51:06 Using 4 threads for script verification
-05-30 01:51:06 scheduler thread start
-05-30 01:51:06 HTTP: creating work queue of depth 16
-05-30 01:51:06 Config options rpcuser and rpcpassword will soon be deprecated. Locally-run instances may remove rpcuser to use cookie-based auth, or may be replaced with rpcauth. Please see share/rpcuser for rpcauth auth generation.
-05-30 01:51:06 HTTP: starting 4 worker threads
-05-30 01:51:06 Using wallet directory /data/btc
-05-30 01:51:06 init message: Verifying wallet(s)...
-05-30 01:51:06 Using BerkeleyDB version Berkeley DB 5.3.28: (September  9, 2013)
-05-30 01:51:06 Using wallet wallet.dat
-05-30 01:51:06 CDBEnv::Open: LogDir=/data/btc/database ErrorFile=/data/btc/db.log
-05-30 01:51:06 Cache configuration:
-05-30 01:51:06 * Using 2.0MiB for block index database
-05-30 01:51:06 * Using 8.0MiB for chain state database
-05-30 01:51:06 * Using 440.0MiB for in-memory UTXO set (plus up to 286.1MiB of unused mempool space)
-05-30 01:51:06 init message: Loading block index...
-05-30 01:51:06 Opening LevelDB in /data/btc/blocks/index
-05-30 01:51:07 Opened LevelDB successfully
-05-30 01:51:07 Using obfuscation key for /data/btc/blocks/index: 0000000000000000
-05-30 01:51:08 LoadBlockIndexDB: last block file = 0
-05-30 01:51:08 LoadBlockIndexDB: last block file info: CBlockFileInfo(blocks=1, size=293, heights=0...0, time=2009-01-03...2009-01-03)
-05-30 01:51:08 Checking all blk files are present...
-05-30 01:51:08 LoadBlockIndexDB: transaction index disabled
-05-30 01:51:08 Opening LevelDB in /data/btc/chainstate
-05-30 01:51:08 Opened LevelDB successfully
-05-30 01:51:08 Using obfuscation key for /data/btc/chainstate: 6adad0af82f188f1
-05-30 01:51:08 Loaded best chain: hashBestChain=000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f height=0 date=2009-01-03 18:15:05 progress=0.000000
-05-30 01:51:08 init message: Rewinding blocks...
-05-30 01:51:09 init message: Verifying blocks...
-05-30 01:51:09  block index            2369ms
-05-30 01:51:09 init message: Loading wallet...
-05-30 01:51:09 nFileVersion = 160000
-05-30 01:51:09 Keys: 2001 plaintext, 0 encrypted, 2001 w/ metadata, 2001 total
-05-30 01:51:09  wallet                   67ms
-05-30 01:51:09 setKeyPool.size() = 2000
-05-30 01:51:09 mapWallet.size() = 0
-05-30 01:51:09 mapAddressBook.size() = 0
-05-30 01:51:09 mapBlockIndex.size() = 279999
-05-30 01:51:09 nBestHeight = 0
-05-30 01:51:09 Imported mempool transactions from disk: 0 succeeded, 0 failed, 0 expired, 0 already there
-05-30 01:51:09 AddLocal(103.211.167.71:8333,1)
-05-30 01:51:09 Discover: IPv4 eth0: 103.211.167.71
-05-30 01:51:09 Bound to [::]:8333
-05-30 01:51:09 Bound to 0.0.0.0:8333
-05-30 01:51:09 init message: Loading P2P addresses...
-05-30 01:51:09 torcontrol thread start
-05-30 01:51:09 Loaded 2445 addresses from peers.dat  9ms
-05-30 01:51:09 init message: Loading banlist...
-05-30 01:51:09 init message: Starting network threads...
-05-30 01:51:09 dnsseed thread start
-05-30 01:51:09 net thread start
-05-30 01:51:09 addcon thread start
-05-30 01:51:09 init message: Done loading
-05-30 01:51:09 opencon thread start
-05-30 01:51:09 msghand thread start
-05-30 01:51:09 New outbound peer connected: version: 70015, blocks=525031, peer=0
-05-30 01:51:11 New outbound peer connected: version: 70015, blocks=525031, peer=1
....
```
启动参数说明：

|参数名称|说明|
|:--:|:--:|
|-datadir|用于指定目录|
|-conf|用于指定配置文件|
|-printtoconsole|用于控制台输出|

> * 注意：如果打算后台执行，可以增加-daemon参数。同时，去掉-printtoconsole参数，在后面的日志文件中，进行输出。

```
> bitcoind -datadir=/data/btc -conf=/root/.bitcoin/bitcoin.conf -daemon
Bitcoin server starting
# 查看日志，在数据输出的目录，跟踪debug.log文件。
> tail -f /data/btc/debug.log 
-04-11 22:01:50' progress=0.001211 cache=23.8MiB(165438txo)
-05-30 04:21:12 UpdateTip: new best=00000000000044640cb1d3e034f8df6604d1ac1346e6162bfca8dc60c4bbd887 height=117873 version=0x00000001 log2_work=61.645341 tx=403428 date='2011-04-11 22:02:29' progress=0.001212 cache=23.8MiB(165441txo)
-05-30 04:21:12 UpdateTip: new best=0000000000006488914c16dc226f1d73d5dcd6c258c3bc926fa0f804909dbd1b height=117874 version=0x00000001 log2_work=61.645483 tx=403445 date='2011-04-11 22:19:06' progress=0.001212 cache=23.8MiB(165459txo)
-05-30 04:21:12 UpdateTip: new best=000000000000988f65c0d5b018241f0dd13ea6b73c6228efccbbb577b5791f06 height=117875 version=0x00000001 log2_work=61.645624 tx=403453 date='2011-04-11 22:21:40' progress=0.001212 cache=23.8MiB(165460txo)
...
```

运行bitcoin-cli getblockchaininfo 命令，显示关于比特币网络节点、钱包、区块链数据库状态的基础信息。

```
> bitcoin-cli getblockchaininfo
{
  "chain": "main",
  "blocks": 2867,
  "headers": 525050,
  "bestblockhash": "000000006d6af482c12555a44bed3a0d4bbadf0fa27274225a1ed808b8a7d405",
  "difficulty": 1,
  "mediantime": 1233666084,
  "verificationprogress": 8.75401245716694e-06,
  "initialblockdownload": true,
  "chainwork": "00000000000000000000000000000000000000000000000000000b340b340b34",
  "size_on_disk": 852350,
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "reject": {
        "status": false
      }
    },
    {
      "id": "bip66",
      "version": 3,
      "reject": {
        "status": false
      }
    },
    {
      "id": "bip65",
      "version": 4,
      "reject": {
        "status": false
      }
    }
  ],
  "bip9_softforks": {
    "csv": {
      "status": "defined",
      "startTime": 1462060800,
      "timeout": 1493596800,
      "since": 0
    },
    "segwit": {
      "status": "defined",
      "startTime": 1479168000,
      "timeout": 1510704000,
      "since": 0
    }
  },
  "warnings": ""
}
```

看到这些信息，代表你的bitcoin程序已经启动了。有几十G的数据，需要同步！
