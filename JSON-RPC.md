# JSON RPC API

JSON是一种轻量级的数据交换格式。它可以表示数字、字符串、值的有序序列和名称/值对的集合。

JSON-RPC是一种无状态、轻量的远程过程调用（RPC）协议。本规范主要定义了几种数据结构及其处理规则。这是传输不可知论，因为概念可以在同一进程、套接字、HTTP或许多不同的消息传递环境中使用。它使用JSON（RFC4627）作为数据格式。

## JavaScript API

要从javascript应用程序内部与simplechain节点通信，请使用web3.js库，它为rpc方法提供了一个方便的接口。

## JSON-RPC Endpoint

Default JSON-RPC endpoints:

| Client | URL                                             |
| ------ | ----------------------------------------------- |
| Go     | [http://localhost:8545](http://localhost:8545/) |

### Go

你可以使用--rpc标志启动http json-rpc

```
sipe --rpc
```

修改默认端口（8545）和列表地址（localhost）更改为:

```
sipe --rpc --rpcaddr <ip> --rpcport <portnumber>
```

如果从浏览器访问RPC，则需要使用适当的域集启用CORS。否则，javascript调用将受到同一源策略的限制，请求将失败:

```
sipe --rpc --rpccorsdomain "http://localhost:3000"
```

也可以使用admin.startrpc（addr，port）命令从sipe控制台启动json rpc。



## 十六进制值编码

目前有两种主要的数据类型通过JSON传递：未格式化的字节数组和数量。两者都通过十六进制编码传递，但是对格式的要求不同:

当编码数量（整数，数字）编码为十六进制值，以0x为前缀，最紧凑的表现形式（稍有不一样：0应该表示为0x0）,举一些例子：

- 0x41 (65十进制)
- 0x400 (1024 十进制)
- 错误的示例: 0x (应该至少有一个数字-零是 "0x0")
- 错误的示例: 0x0400 (不允许前导零)
- 错误的示例: ff (必须加前缀 0x)

编码未格式化数据时（字节数组、帐户地址、哈希、字节码数组），编码为十六进制值，以0x为前缀，每两个十六进制数字一个字节，举一些例子：

- 0x41 (size 1, "A")
- 0x004200 (size 3, "\0B\0")
- 0x (size 0, "")
- 错误的示例: 0xf0f0f (必须是偶数位数)
- 错误的示例: 004200 (必须以0x为前缀)

目前go-simplechain通过HTTP和IPC（Windows上的Unix Socket Linux和OSX/命名管道）提供JSON-RPC通信。

##  默认区块参数

以下方法有一个额外的默认区块参数:

- eth_getBalance
- eth.getCode
- eth.getTransactionCount
- eth_getStorageAt
- eth_call

当请求作用于simplechain的状态时，最后一个默认的区块参数决定了区块的高度。

以下选项可用于默认区块参数:

- `HEX String` -整数区块数
- `String "earliest"` 最早的/创世块
- `String "latest"` - 最新挖出来的区块
- `String "pending"` - 对于待处理状态/交易

## JSON RPC API 参考

------

#### web3_clientVersion

返回当前客户端端版本

##### 参数

无

##### 返回

`String` - 当前客户端版本.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":68}'

#结果
{
	"jsonrpc":"2.0",
	"id":68,
	"result":"Sipe/v1.0.1-unstable/darwin-amd64/go1.11"
}
```

------

#### web3_sha3

返回给定数据的keccak-256（不是标准化的sha3-256）。

##### 参数

1. 要转换为sha3哈希的数据。（必须是hex string）

```
params: [
  "0x68656c6c6f20776f726c64"
]
```

##### 返回

给定字符串的sha3结果.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"web3_sha3","params":["0x68656c6c6f20776f726c64"],"id":64}'

#结果
{
  "id":64,
  "jsonrpc": "2.0",
  "result": "0x47173285a8d7341e5e972fc677286384f802f8ef42a5ec5f03bbfa254cb01fad"
}
```

------

#### net_version

返回当前网络ID。

##### 参数

无

##### 返回

`String` - 当前网络ID.

- `"1"`: Simplechain主网
- `"3"`: 测试网络

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'

#结果
{
	"jsonrpc":"2.0",
	"id":67,
	"result":"1"
}
```

------

#### net_listening

如果客户端正在积极侦听网络连接，则返回true。

##### 参数

无

##### 返回

`Boolean` - `true` 当正在监听的时候，否则返回 `false`.

##### 实例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"net_listening","params":[],"id":67}'

#结果
{
  "id":67,
  "jsonrpc":"2.0",
  "result":true
}
```

------

#### net_peerCount

返回当前连接到客户端的节点数。

##### 参数

无

##### 返回

`数量` - 已连接节点数的整数.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":74}'

#结果
{
  "id":74,
  "jsonrpc": "2.0",
  "result": "0x2"
}
```

------

#### eth_protocolVersion

返回当前simplechain的协议版本。

##### 参数

无

##### 返回

`String` - 当前simplechain的协议版本.

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_protocolVersion","params":[],"id":67}'

#结果
{"jsonrpc":"2.0","id":67,"result":"0x3f"}
```

------

#### eth_syncing

返回包含有关同步状态的数据的对象 或者false

##### 参数

无

##### 返回

`Object|Boolean`, 一个包含同步状态数据的对象或false当不在同步时：

- `startingBlock`: 数量 -导入开始的块（只有在同步到达其头部后才会重置）
- `currentBlock`: 数量 - 当前区块数，和eth_blockNumber相同
- `highestBlock`: 数量 - 估计的最高块

##### Example

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'
#在同步中的返回结果
{"jsonrpc":"2.0","id":1,"result":{"currentBlock":"0x3b02","highestBlock":"0x3b44","knownStates":"0x23a","pulledStates":"0x23a","startingBlock":"0x0"}}
//不在同步中的时候返回
{"jsonrpc":"2.0","id":1,"result":false}
```

------

#### eth_coinbase

返回客户端矿工地址.

##### 参数

无

##### 返回

`DATA`, 20个 字节 - 当前矿工地址.

##### 示例

```
#请求
 curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_coinbase","params":[],"id":64}'

#结果
{"jsonrpc":"2.0","id":64,"result":"0x51e766a7f073955c8061073bbba60b10bf12d48a"}
```

------

#### eth_mining

如果客户端正在积极挖掘新块，则返回true。

##### 参数

无

##### 返回

`Boolean` - 如果客户端正在挖矿，那么就返回true,否则返回false。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_mining","params":[],"id":71}'

#结果
{"jsonrpc":"2.0","id":71,"result":true}
```

------

#### eth_gasPrice

返回当前每一gas的价格，单位为wei

##### 参数

无

##### 返回

当前每一gas的价格，单位为wei

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_gasPrice","params":[],"id":73}'

#结果
{"jsonrpc":"2.0","id":73,"result":"0x218711a00"}
```

------

#### eth_accounts

返回客户端拥有的地址列表。

##### 参数

无

##### 返回

数组, 20 个字节 - 客户端拥有的地址。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_accounts","params":[],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":["0x51e766a7f073955c8061073bbba60b10bf12d48a"]}
```

------

#### eth_blockNumber

返回最新块的块号（区块高度）。

##### 参数

无

##### 返回

客户端所在的当前块号的整数.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x5a0d"}
```

------

#### eth_getBalance

返回给定地址的帐户余额.

##### 参数

1. `DATA`, 20 个字节 - 检查余额的地址。
2. `QUANTITY|TAG` - 区块数, 或者字符串 `"latest"`, `"earliest"` or `"pending"`

```
params: [
   '0x51e766a7f073955c8061073bbba60b10bf12d48a',
   'latest'
]
```

##### 返回

当前余额的整数，单位为wei.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x51e766a7f073955c8061073bbba60b10bf12d48a", "latest"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x5f69159060b940000"}
```

------

#### eth_getTransactionCount

返回从地址发送的交易数。

##### 参数

1. `DATA`, 20个字节 - 地址.
2. `QUANTITY|TAG` - 区块数, 或者字符串 `"latest"`, `"earliest"` or `"pending"`

```
params: [
   '0xd79b8287a827e1387e6f0ff6d300fc663e10f592',
   'latest' // state at the latest block
]
```

##### 返回

从此地址发送的交易数的整数.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getTransactionCount","params":["0xd79b8287a827e1387e6f0ff6d300fc663e10f592","latest"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0xd9b"}
```

------

#### eth_getBlockTransactionCountByHash

从与给定块哈希匹配的块返回块中的交易数.

##### 参数

1. `DATA`,32个字节 - 块的散列.

```
params: [
   '0x268343647d0fcf63628446a29959feccf57136dac58fd1c17e0df3babafce3b6'
]
```

##### 返回

 此块中交易数的整数.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getBlockTransactionCountByHash","params":["0x268343647d0fcf63628446a29959feccf57136dac58fd1c17e0df3babafce3b6"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x2"}
```

------

#### eth_getBlockTransactionCountByNumber

返回与给定块号匹配的块中的交易数。

##### 参数

1. 块数的整数, 或者字符串 `"earliest"`, `"latest"` or `"pending"`

```
params: [
   '0x11c7', // 4551
]
```

##### 返回

此块中交易数的整数。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getBlockTransactionCountByNumber","params":["0x11c7"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x2"}
```

------

#### eth_getUncleCountByBlockHash

从与给定块哈希匹配的块中返回叔块数。

##### 参数

1. `DATA`, 32字节 - 区块的哈希.

```
params: [
   '0x58052e3424b8c03643a3cd3595cad1a6104ab195cc78108318699f2bfa429d8f'
]
```

##### 返回

给定区块中包含的叔块数

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getUncleCountByBlockHash","params":["0x58052e3424b8c03643a3cd3595cad1a6104ab195cc78108318699f2bfa429d8f"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x1"}
```

------

#### eth_getUncleCountByBlockNumber

从与给定块号匹配的块中返回块中的叔块数。

##### 参数

1. `QUANTITY|TAG` -区块数, 或者字符串 "latest", "earliest" or "pending"

```
params: [
   '0x1bb', // 443
]
```

##### 返回

此块中包含的叔块数。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getUncleCountByBlockNumber","params":["0x1bb"],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":"0x1"}
```

------

#### eth_getCode

返回给定地址的代码。

##### 参数

1. `DATA`, 20 个字节 - 地址.
2. `QUANTITY|TAG` - 区块号，或者字符串 `"latest"`, `"earliest"` or `"pending"`

```
params: [
   '0xe558562c906c69787b8fabb6d0efb3f1163a20e4',
   "latest"
]
```

##### 返回

给定地址的代码。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getCode","params":["0xe558562c906c69787b8fabb6d0efb3f1163a20e4","latest"],"id":1}'

// Result
{"jsonrpc":"2.0","id":1,"result":"0x608060405234801561001057600080fd5b50600436106100d1576000357c01000000000000000000000000000000000000000000000000000000009004806370a082311161008e57806370a08231146102cd57806379cc67901461032557806395d89b411461038b578063a9059cbb1461040e578063cae9ca5114610474578063dd62ed3e14610571576100d1565b806306fdde03146100d6578063095ea7b31461015957806318160ddd146101bf57806323b872dd146101dd578063313ce5671461026357806342966c6814610287575b600080fd5b6100de6105e9565b6040518080602001828103825283818151815260200191508051906020019080838360005b8381101561011e578082015181840152602081019050610103565b50505050905090810190601f16801561014b5780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b6101a56004803603604081101561016f57600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190505050610687565b604051808215151515815260200191505060405180910390f35b6101c7610779565b6040518082815260200191505060405180910390f35b610249600480360360608110156101f357600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803573ffffffffffffffffffffffffffffffffffffffff1690602001909291908035906020019092919050505061077f565b604051808215151515815260200191505060405180910390f35b61026b6108ac565b604051808260ff1660ff16815260200191505060405180910390f35b6102b36004803603602081101561029d57600080fd5b81019080803590602001909291905050506108bf565b604051808215151515815260200191505060405180910390f35b61030f600480360360208110156102e357600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff1690602001909291905050506109c3565b6040518082815260200191505060405180910390f35b6103716004803603604081101561033b57600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803590602001909291905050506109db565b604051808215151515815260200191505060405180910390f35b610393610bf5565b6040518080602001828103825283818151815260200191508051906020019080838360005b838110156103d35780820151818401526020810190506103b8565b50505050905090810190601f1680156104005780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b61045a6004803603604081101561042457600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190505050610c93565b604051808215151515815260200191505060405180910390f35b6105576004803603606081101561048a57600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190803590602001906401000000008111156104d157600080fd5b8201836020820111156104e357600080fd5b8035906020019184600183028401116401000000008311171561050557600080fd5b91908080601f016020809104026020016040519081016040528093929190818152602001838380828437600081840152601f19601f820116905080830192505050505050509192919290505050610caa565b604051808215151515815260200191505060405180910390f35b6105d36004803603604081101561058757600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803573ffffffffffffffffffffffffffffffffffffffff169060200190929190505050610e2e565b6040518082815260200191505060405180910390f35b60008054600181600116156101000203166002900480601f01602080910402602001604051908101604052809291908181526020018280546001816001161561010002031660029004801561067f5780601f106106545761010080835404028352916020019161067f565b820191906000526020600020905b81548152906001019060200180831161066257829003601f168201915b505050505081565b600081600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020819055508273ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff167f8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925846040518082815260200191505060405180910390a36001905092915050565b60035481565b6000600560008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054821115151561080c57600080fd5b81600560008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825403925050819055506108a1848484610e53565b600190509392505050565b600260009054906101000a900460ff1681565b600081600460003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020541015151561090f57600080fd5b81600460003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008282540392505081905550816003600082825403925050819055503373ffffffffffffffffffffffffffffffffffffffff167fcc16f5dbb4873280815c1ee09dbd06736cffcc184412cf7a71a0fdb75d397ca5836040518082815260200191505060405180910390a260019050919050565b60046020528060005260406000206000915090505481565b600081600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205410151515610a2b57600080fd5b600560008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020548211151515610ab657600080fd5b81600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000828254039250508190555081600560008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008282540392505081905550816003600082825403925050819055508273ffffffffffffffffffffffffffffffffffffffff167fcc16f5dbb4873280815c1ee09dbd06736cffcc184412cf7a71a0fdb75d397ca5836040518082815260200191505060405180910390a26001905092915050565b60018054600181600116156101000203166002900480601f016020809104026020016040519081016040528092919081815260200182805460018160011615610100020316600290048015610c8b5780601f10610c6057610100808354040283529160200191610c8b565b820191906000526020600020905b815481529060010190602001808311610c6e57829003601f168201915b505050505081565b6000610ca0338484610e53565b6001905092915050565b600080849050610cba8585610687565b15610e25578073ffffffffffffffffffffffffffffffffffffffff16638f4ffcb1338630876040518563ffffffff167c0100000000000000000000000000000000000000000000000000000000028152600401808573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018481526020018373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200180602001828103825283818151815260200191508051906020019080838360005b83811015610db4578082015181840152602081019050610d99565b50505050905090810190601f168015610de15780820380516001836020036101000a031916815260200191505b5095505050505050600060405180830381600087803b158015610e0357600080fd5b505af1158015610e17573d6000803e3d6000fd5b505050506001915050610e27565b505b9392505050565b6005602052816000526040600020602052806000526040600020600091509150505481565b600073ffffffffffffffffffffffffffffffffffffffff168273ffffffffffffffffffffffffffffffffffffffff1614151515610e8f57600080fd5b80600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205410151515610edd57600080fd5b600460008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205481600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020540110151515610f6c57600080fd5b6000600460008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054600460008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205401905081600460008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000828254039250508190555081600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055508273ffffffffffffffffffffffffffffffffffffffff168473ffffffffffffffffffffffffffffffffffffffff167fddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef846040518082815260200191505060405180910390a380600460008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054600460008773ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020540114151561117b57fe5b5050505056fea165627a7a723058202d283b8c86ef0408ed8b718f38609396535a64fe071b18a7b3ff6dd886fdcea10029"}
```

------

#### eth_sign

通过向消息添加前缀，可以将计算出的签名识别为特定于simplechain的签名。这可以防止恶意DAPP在签署任意数据（如事务）并使用签名来冒充受害者时的误用。

**注意** 必须先解锁要签名的地址.

##### 参数

账户地址, 消息

1. `DATA`, 20字节 - 地址.
2. `DATA`, N个字节 -要签名的消息。

##### 返回

数据的签名

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_sign","params":["0xb014763d71459855510255647be8cf39b0e82acb","0xdeadbeaf"],"id":1}'

#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "0x9ffcf155f1e341349088286bd35661a1d1f8f560df637747a7e900db84e91ea512b7f9e6b4702b1f4eaf8b24184752a92e10bf00d33ce85786eb9f141c1f6ff81b"
}
```

------

#### eth_sendTransaction

如果数据字段包含代码，则创建新的消息调用交易或合约创建。

##### 参数

1. `Object` - 交易对象

- `from`: `DATA`, 20个字节 - 这笔交易发自的地址
- `to`: `DATA`, 20个字节 - (创建新合约时可选) 交易处理的目标地址.
- `gas`: `QUANTITY` - (可选, 默认: 50000) 为交易执行提供的gas数。它将返回未使用的gas。
- `gasPrice`: `QUANTITY` - (可选) 每一个使用的gas的价格
- `value`: `QUANTITY` - (可选) 与此交易一起发送的值的整数（转账的数额）
- `data`: `DATA` - 合约的编译代码或被调用方法签名和编码参数的哈希. 
- `nonce`: `QUANTITY` - (可选) 一个nonce的整数。这允许覆盖您自己使用同一个nonce的待处理。

```
params: [{
  "from": "0xb60e8dd61c5d32be8058bb8eb970870f07233155",
  "to": "0xd46e8dd67c5d32be8058bb8eb970870f07244567",
  "gas": "0x76c0", // 30400
  "gasPrice": "0x9184e72a000", // 10000000000000
  "value": "0x9184e72a", // 2441406250
  "data": "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"
}]
```

##### 返回

`DATA`, 32个字节 - 交易哈希，如果交易尚不可用，则为零哈希.

在交易被打包之后，当您创建合约时，使用eth-getTransactionReceipt获取合约地址。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{
  "from": "0xb014763d71459855510255647be8cf39b0e82acb",
  "to": "0xac49f5e5b9161e0cb42372c90183d8428b060ff1",
  "gas": "0x76c0", 
  "gasPrice": "0x9184e72a000", 
  "value": "0x9184e72a", 
  "data": "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"
}],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "0x06ad3f17e6b6fa9cafcf33594be175e77e0debbfdd0f6b4391d9d532c444e9c6"
}
```

------

#### eth_sendRawTransaction

为已签名的交易创建新的消息调用交易或合约创建。

##### 参数

1. `DATA`, 已签名的交易数据.

```
params: ["0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"]
```

##### 返回

`DATA`, 32个字节 - 交易哈希，如果交易尚不可用，则为零哈希。

在交易被打包之后，当您创建合约时，使用eth-getTransactionReceipt获取合约地址。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d  '{"jsonrpc":"2.0","method":"eth_sendRawTransaction","params":["0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"],"id":1}'

#结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"
}
```

------

#### eth_call

立即执行新的消息调用，而不在块链上创建交易.

##### Parameters

1. `Object` - 交易调用对象

- `from`: `DATA`, 20 个字节 - (可选) 交易发送的地址.
- `to`: `DATA`, 20个字节 - 交易处理的目标地址.
- `gas`: `QUANTITY` - (可选)供交易执行所需的gas的数量，eth_call消耗0个gas,但是这个参数是必须的对某些交易执行来说。
- `gasPrice`: `QUANTITY` - (可选) 支付的每个gas的价格
- `value`: `QUANTITY` - (可选) 在这个交易中转账的数额
- `data`: `DATA` - (可选) 方法签名和编码参数的哈希

1. `QUANTITY|TAG` - 区块数, or the string `"latest"`, `"earliest"` or `"pending"`

##### 返回

`DATA` -已执行合约的返回值.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_call","params":[{
  "from": "0xb014763d71459855510255647be8cf39b0e82acb",
  "to": "0xac49f5e5b9161e0cb42372c90183d8428b060ff1",
  "gas": "0x76c0", 
  "gasPrice": "0x9184e72a000", 
  "value": "0x9184e72a", 
  "data": "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"
},"latest"],"id":1}'

#结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0x"
}
```

------

#### eth_estimateGas

生成并返回允许交易完成所需的估计量。交易不会添加到区块链中。请注意，由于各种原因（包括EVM机制和节点性能），估计值可能远远超过交易实际使用的气体量。

##### 参数

请参阅eth_call参数，所有属性都是可选的。如果未指定gas限值，sipe将待处理区块的区块gas限值用作上限。因此，当gas量高于未决区块气限额时，返回的估计值可能不足以执行调用/交易。

##### 返回

`QUANTITY` - 使用的数量

##### 示例

```
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_estimateGas","params":[{see above}],"id":1}'
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_estimateGas","params":[{
  "from": "0xb014763d71459855510255647be8cf39b0e82acb",
  "to": "0xac49f5e5b9161e0cb42372c90183d8428b060ff1",
  "gas": "0x76c0", 
  "gasPrice": "0x9184e72a000", 
  "value": "0x9184e72a", 
  "data": "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"
}],"id":1}'

#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "0x5cec"
}
```

------

#### eth_getBlockByHash

根据给定的哈希返回有关块的信息。

##### Parameters

1. `DATA`, 32个字节- 区块的哈希.
2. `Boolean` - 如果为true，则返回完整的交易对象；如果为false，则仅返回交易的哈希值。

```
params: [
   '0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b',
   true
]
```

##### Returns

`Object` - 区块对象, 或者当没有对应的区块存在的时候为 `null` 。

- `number`: `QUANTITY` -区块数，当它是待定块时为null。
- `hash`: `DATA`， 32个字节，区块的哈希，当它是待定块时为null。
- `parentHash`: `DATA`, 32个字节，当前区块的父区块的哈希。
- `nonce`: `DATA`，8个字节-工作量证明产生的的哈希随机值，当当前块是待定块时为null。
- `sha3Uncles`: `DATA`，32个字节 - 块中的叔块数据的sha3。
- `logsBloom`: `DATA`， 256个字节 -该区块的日志布隆过滤器，该区块是待定块时为null。
- `transactionsRoot`: `DATA`，32个字节-该块中交易的树根。
- `stateRoot`: `DATA`, 32个字节 - 该区块最终状态树根。
- `receiptsRoot`: `DATA`, 32 个字节 - 该区块中收据树根。
- `miner`: `DATA`, 20 个字节 - 获得采矿奖励的受益人的地址。
- `difficulty`: `QUANTITY` -此区块难度的整数
- `totalDifficulty`: `QUANTITY` - 区块链到当前区块的总难度。
- `extraData`: `DATA` - 此块的“额外数据”字段。
- `size`: `QUANTITY` - 此块的大小（以字节为单位）
- `gasLimit`: `QUANTITY` -此块中允许的最大gas数量
- `gasUsed`: `QUANTITY` - 该区块中所有交易使用的总gas数量。
- `timestamp`: `QUANTITY` -对区块进行打包时的Unix时间戳。
- `transactions`: `Array` -交易对象数组，或32字节交易散列，具体取决于最后一个给定参数。
- `uncles`: `Array` -叔块哈希数组。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getBlockByHash","params":["0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b", true],"id":1}'

#结果
{"jsonrpc":"2.0","id":1,"result":{"difficulty":"0x4dd3f0b","extraData":"0xd983010000847369706588676f312e31312e318664617277696e","gasLimit":"0x7a1200","gasUsed":"0x17080","hash":"0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b","logsBloom":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000","miner":"0x5bf2c9ff2676c92058744d453d87e79ca0fa47ad","mixHash":"0x14ceb30a3f8c35ea73510c3c20b0b1866b29bc9906bcdb4dcbd307fa23761725","nonce":"0x045f7ac402424615","number":"0x6bcd","parentHash":"0xbe0fe712ed105620699cc19e702c80e6c3452b444cedf8b984ca58420d803977","receiptsRoot":"0xdb1c6c65189c7d7cf35d21ec3827bed0f12c3e9e1263c706af2ba651d6071c87","sha3Uncles":"0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347","size":"0x479","stateRoot":"0x30a0205657becfe9808608054259f56db8f1af9b62b026bb5c658f11742407a9","timestamp":"0x5c32f2f6","totalDifficulty":"0x11e9f9826bb","transactions":[{"blockHash":"0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b","blockNumber":"0x6bcd","from":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","gas":"0x5c20","gasPrice":"0x218711a00","hash":"0xf85a6a626bbfd035fc1cd0c7c946bda9b30d6d73a63a3b1a5996ba48690b64b7","input":"0xe0ec7341e1d3f42232de2b2af144f95f33a070c37b3ccbb44bf6ac11b0c42159353535363437","nonce":"0xec9","to":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","transactionIndex":"0x0","value":"0xde0b6b3a7640000","v":"0x26","r":"0x9977159a811c544af650e66fd85f8c058a920796b227f1c8436ccd416ecc8bd4","s":"0x5388c68518f159af82b1eeedff3d23695cfafd8d84d85427f90903b1d50dfdef"},{"blockHash":"0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b","blockNumber":"0x6bcd","from":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","gas":"0x5c20","gasPrice":"0x218711a00","hash":"0x1a8b899569196408e53e137909bcfd31bdcb17d170a0d2064b41fd53072d5b1f","input":"0x34e5844c19dbf957c4038f57927c35db7fe8f8877e7d902fe32240e76b62767f353535363438","nonce":"0xeca","to":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","transactionIndex":"0x1","value":"0xde0b6b3a7640000","v":"0x25","r":"0x511cc0ad99b194d14d4d87c80a3cadf960f894fcb11c55171db969d0d7ffed6e","s":"0x190488974aeb98bf7cb4d92b1f28c5a38ebb5bae1aeb98307664bb0cbfc8b065"},{"blockHash":"0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b","blockNumber":"0x6bcd","from":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","gas":"0x5c20","gasPrice":"0x218711a00","hash":"0x39f46b04fdef8812edb83474334a1f0b03ce8842731455c6445cb80a0493149a","input":"0x9118cb054770faec9e46adb5ed900d1e23eacdf902863e6f180ad0332b11f416353535363439","nonce":"0xecb","to":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","transactionIndex":"0x2","value":"0xde0b6b3a7640000","v":"0x25","r":"0xa7e18cd2a1cde1009df1b1366d6e18eb52ca281b8da72c5c838efc8fc7c2fd8e","s":"0x2154f210b6f726dbf8e0c6adebcc9c234748e35ecd6af0b63c99b27a9c06322e"},{"blockHash":"0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b","blockNumber":"0x6bcd","from":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","gas":"0x5c20","gasPrice":"0x218711a00","hash":"0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6","input":"0xd3182ceafbaf2da3503237a4f60b74e30756e78f310d2b97761c38db06753c99353535363530","nonce":"0xecc","to":"0xd79b8287a827e1387e6f0ff6d300fc663e10f592","transactionIndex":"0x3","value":"0xde0b6b3a7640000","v":"0x26","r":"0x5076aebd122ba56eaa0d40a44ce950ac792851e97e1a4afcf660afbc8d1e625a","s":"0x7a7af2b80ccbdce36363b338b96a3f6c96aafa7057ea586a4dae0e30da607747"}],"transactionsRoot":"0xa0902c7ca4f860933f7389ce11a11216cd8f06573903750dece291865fd4f30e","uncles":[]}}
```

------

#### eth_getBlockByNumber

根据区块数（区块高度）返回有关块的信息。

##### 参数

1. `QUANTITY|TAG` 区块数, 或者字符串 `"earliest"`, `"latest"` or `"pending"`
2. `Boolean` - 如果为true，则返回完整的交易对象；如果为false，则仅返回交易的哈希值。

```
params: [
   '0x6bcd', 
   true
]
```

##### 返回

返回的结果字段跟eth_getBlockByHash一样。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x6bcd", true],"id":1}'

```

返回的结果字段跟eth_getBlockByHash一样。

------

#### eth_getTransactionByHash

返回有关交易哈希请求的交易的信息。

##### 参数

1. `DATA`, 32个字节 - 交易的哈希

```
params: [
   "0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6"
]
```

##### Returns

`Object` -  交易对象, 当找不到对应的交易时为null:

- `blockHash`: `DATA`, 32 Bytes -此交易所在的区块的哈希。当它还处于待定状态时为null。
- `blockNumber`: `QUANTITY` - 此交易所在的区块的高度. 当它还处于待定状态时为null。
- `from`: `DATA`, 20 个字节 -交易发起者的地址。
- `gas`: `QUANTITY` -交易发起者提供的gas数。
- `gasPrice`: `QUANTITY` - 发送者提供的gas的价格，以wei为单位。
- `hash`: `DATA`, 32个字节 -交易的哈希
- `input`: `DATA` - 随交易一起发送的数据。
- `nonce`: `QUANTITY` - 发送方在此之前进行的交易数。
- `to`: `DATA`, 20个字节 -接受者的地址，当交易是一个合约创建的时候，它的值为null。
- `transactionIndex`: `QUANTITY` - 交易在块中的索引位置的整数。当它为待定状态时为null。
- `value`: `QUANTITY` - 转账的数额，以wei为单位。
- `v`: `QUANTITY` - ECDSA recovery id
- `r`: `DATA`, 32 Bytes - ECDSA signature r
- `s`: `DATA`, 32 Bytes - ECDSA signature s

##### 示例

```
#请求
 curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getTransactionByHash","params":["0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6"],"id":1}'

#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b",
		"blockNumber": "0x6bcd",
		"from": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"gas": "0x5c20",
		"gasPrice": "0x218711a00",
		"hash": "0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6",
		"input": "0xd3182ceafbaf2da3503237a4f60b74e30756e78f310d2b97761c38db06753c99353535363530",
		"nonce": "0xecc",
		"to": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"transactionIndex": "0x3",
		"value": "0xde0b6b3a7640000",
		"v": "0x26",
		"r": "0x5076aebd122ba56eaa0d40a44ce950ac792851e97e1a4afcf660afbc8d1e625a",
		"s": "0x7a7af2b80ccbdce36363b338b96a3f6c96aafa7057ea586a4dae0e30da607747"
	}
}
```

------

#### eth_getTransactionByBlockHashAndIndex

根据区块哈希和交易索引位置返回有关交易的信息。

##### 参数

1. `DATA`, 32个字节 - 区块的哈希.
2. `QUANTITY` -交易的索引位置.

```
params: [
   '0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b',
   '0x3' // 3
]
```

##### 返回

返回的字段和eth_getTransactionByHash一样

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getTransactionByBlockHashAndIndex","params":["0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b", "0x3"],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b",
		"blockNumber": "0x6bcd",
		"from": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"gas": "0x5c20",
		"gasPrice": "0x218711a00",
		"hash": "0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6",
		"input": "0xd3182ceafbaf2da3503237a4f60b74e30756e78f310d2b97761c38db06753c99353535363530",
		"nonce": "0xecc",
		"to": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"transactionIndex": "0x3",
		"value": "0xde0b6b3a7640000",
		"v": "0x26",
		"r": "0x5076aebd122ba56eaa0d40a44ce950ac792851e97e1a4afcf660afbc8d1e625a",
		"s": "0x7a7af2b80ccbdce36363b338b96a3f6c96aafa7057ea586a4dae0e30da607747"
	}
}
```

------

#### eth_getTransactionByBlockNumberAndIndex

按区块数（区块高度）和交易索引位置返回有关交易的信息。

##### 参数

1. `QUANTITY|TAG` - 区块数, 或者字符串 `"earliest"`, `"latest"` or `"pending"`
2. `QUANTITY` - 交易索引位置.

```
params: [
   '0x6bcd', 
   '0x3' 
]
```

##### Returns

返回的字段和eth_getTransactionByHash一样

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getTransactionByBlockNumberAndIndex","params":["0x6bcd", "0x3"],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b",
		"blockNumber": "0x6bcd",
		"from": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"gas": "0x5c20",
		"gasPrice": "0x218711a00",
		"hash": "0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6",
		"input": "0xd3182ceafbaf2da3503237a4f60b74e30756e78f310d2b97761c38db06753c99353535363530",
		"nonce": "0xecc",
		"to": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"transactionIndex": "0x3",
		"value": "0xde0b6b3a7640000",
		"v": "0x26",
		"r": "0x5076aebd122ba56eaa0d40a44ce950ac792851e97e1a4afcf660afbc8d1e625a",
		"s": "0x7a7af2b80ccbdce36363b338b96a3f6c96aafa7057ea586a4dae0e30da607747"
	}
}
```

------

#### eth_getTransactionReceipt

根据交易哈希返回一个交易的收据

**注意** 收据不可用于待处理的交易。

##### 参数

1. `DATA`, 32个字节 - 交易的哈希

```
params: [
   '0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6'
]
```

##### Returns

`Object` - 交易收据对象，当没有对应的收据时为null:

- `transactionHash `: `DATA`, 32个字节，交易的哈希。
- `transactionIndex`: `QUANTITY` -交易在区块中的索引位置。
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `blockNumber`: `QUANTITY` - 该交易所在的区块的高度。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20字节- 接收者的地址，当交易是合约创建时该值为null。
- `cumulativeGasUsed `: `QUANTITY `- 在区块中执行此交易时使用的gas总量。
- `gasUsed `: `QUANTITY `- 仅此特定交易使用的gas的数量。
- `contractAddress `: `DATA`, 20个字节 - 如果交易是合约创建，则为创建的合约地址，否则为空。
- `logs`: `Array` - 此交易生成的日志对象数组。
- `logsBloom`: `DATA`, 256个字节 - 用于轻客户端快速检索相关日志的Bloom筛选器。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getTransactionReceipt","params":["0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6"],"id":1}'

#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"blockHash": "0xbe024aeab6138b6adffd616314c707e2af8d165f871c8068d1a4a9c38a59c69b",
		"blockNumber": "0x6bcd",
		"contractAddress": null,
		"cumulativeGasUsed": "0x17080",
		"from": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"gasUsed": "0x5c20",
		"logs": [],
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"status": "0x1",
		"to": "0xd79b8287a827e1387e6f0ff6d300fc663e10f592",
		"transactionHash": "0x8e63b031ac4f3a9c38642d69a86f73368fee539d9351e4eb312b5cfb6cd4f3e6",
		"transactionIndex": "0x3"
	}
}
```

------

#### eth_getUncleByBlockHashAndIndex

根据哈希和叔块索引位置返回有关块的叔块的信息。

##### 参数

1. `DATA`, 32个字节 - 区块的哈希.
2. `QUANTITY` -叔块在区块中的索引位置

```
params: [
   '0x58052e3424b8c03643a3cd3595cad1a6104ab195cc78108318699f2bfa429d8f',
   '0x0' // 0
]
```

##### 返回

返回的字段和eth_getBlockByHash一样。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getUncleByBlockHashAndIndex","params":["0x58052e3424b8c03643a3cd3595cad1a6104ab195cc78108318699f2bfa429d8f",'0x0'],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"difficulty": "0x267c3",
		"extraData": "0xd983010000847369706588676f312e31312e318664617277696e",
		"gasLimit": "0x12804",
		"gasUsed": "0x0",
		"hash": "0x7937f1ac55c87d4fb649c17d0c9411e8837d32e10bf5e8723611120b50154c16",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x41da014ee4c2f583ba222344c095a631e739f2f1",
		"mixHash": "0xa50630bdd5800368de83fa719373ccceaaf69e56f07d32db11b2069c2af9a611",
		"nonce": "0x4f0713dd54bb9301",
		"number": "0x1b5",
		"parentHash": "0xf2ad2fbdd67936df73c447eabb49965d2bced51df9c1a80545b001600547d81a",
		"receiptsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"size": "0x21b",
		"stateRoot": "0xbfb096cd9832414ad738ff806dcfb1e48d9836c00d130b723a3bb808098b1099",
		"timestamp": "0x5c2e3b64",
		"totalDifficulty": null,
		"transactionsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
		"uncles": []
	}
}
```

**注意**: 叔块不包含单独的交易。

------

#### eth_getUncleByBlockNumberAndIndex

根据区块数（区块高度）和叔块索引位置返回有关叔块的信息.

##### 参数

1. `QUANTITY|TAG` - 区块数, 或者字符串 `"earliest"`, `"latest"` or `"pending"`
2. `QUANTITY` - 叔块在区块中的索引位置。

```
params: [
   '0x1bb', // 443
   '0x0' // 0
]
```

##### 返回

返回的字段和eth_getBlockByHash一样。

**注意**: 叔块不包含单独的交易。.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getUncleByBlockNumberAndIndex","params":["0x1bb","0x0"],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": {
		"difficulty": "0x267c3",
		"extraData": "0xd983010000847369706588676f312e31312e318664617277696e",
		"gasLimit": "0x12804",
		"gasUsed": "0x0",
		"hash": "0x7937f1ac55c87d4fb649c17d0c9411e8837d32e10bf5e8723611120b50154c16",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x41da014ee4c2f583ba222344c095a631e739f2f1",
		"mixHash": "0xa50630bdd5800368de83fa719373ccceaaf69e56f07d32db11b2069c2af9a611",
		"nonce": "0x4f0713dd54bb9301",
		"number": "0x1b5",
		"parentHash": "0xf2ad2fbdd67936df73c447eabb49965d2bced51df9c1a80545b001600547d81a",
		"receiptsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"size": "0x21b",
		"stateRoot": "0xbfb096cd9832414ad738ff806dcfb1e48d9836c00d130b723a3bb808098b1099",
		"timestamp": "0x5c2e3b64",
		"totalDifficulty": null,
		"transactionsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
		"uncles": []
	}
}
```

------

#### eth_newFilter

根据过滤器器选项创建过滤器对象，以便在状态更改（日志）时通知。要检查状态是否已更改，请调用eth getfilterchanges。

##### 关于指定主题过滤器的说明:

主题取决于顺序。具有主题[a，b]的日志的交易将通过以下主题筛选器匹配:

- `[]` "任意"
- `[A]` "A在第一个位置（以及之后的任何位置）"
- `[null, B]` "在第一个位置的任何东西和B第二个位置的任何东西（以及之后的任何东西）"
- `[A, B]` "A在第一个位置，B在第二个位置（以及之后的任何位置）"
- `[[A, B], [A, B]]` "a或b）在第一位置，（a或b）在第二位置（及之后的任何位置"

##### 参数

1. `Object` -  过滤器选项:

- `fromBlock`: `QUANTITY|TAG` - （可选，默认为:"latest"）区块号（区块高度）或者"latest"表示最新已经挖出来区块,或者pengding,earliest表示还没有打包的交易。
- `toBlock`: `QUANTITY|TAG` - （可选，默认为:"latest"）区块号（区块高度）或者"latest"表示最新已经挖出来区块,或者pengding,earliest表示还没有打包的交易。
- `address`: `DATA|Array`, 20个字节- (可选) 合约地址或者日志组织的一个地址列表
- `topics`: `Array of DATA`, - (可选) 32个字节数据主题数组，主题是取决于顺序的，每个主题可以是一个数组或的选项

```
params: [{
  "fromBlock": "0x1",
  "toBlock": "0x2",
  "address": "0x8888f1f195afa192cfee860698584c030f4c9db1",
  "topics": ["0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b", null, ["0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b", "0x0000000000000000000000000aff3454fce5edbc8cca8697c15331677e6ebccc"]]
}]
```

##### 返回

`QUANTITY` - 过滤器ID.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_newFilter","params":[{"topics":["0x0000000000000000000000000000000000000000000000000000000012341234"]}],"id":73}'

#结果
{
	"jsonrpc": "2.0",
	"id": 73,
	"result": "0xfafdf8010af0711ab770a6a77e1a0a24"
}
```

------

#### eth_newBlockFilter

在节点上创建一个过滤器，以便在新区块到达是得到通知。要检查状态是否已更改，请调用eth getfilterchanges。

##### 参数

无

##### 返回

`QUANTITY` -过滤器ID.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_newBlockFilter","params":[],"id":1}'
#结果
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "0xec0664913dc2f614775973492b6fc939"
}
```

------

#### eth_newPendingTransactionFilter

在节点中创建过滤器，以便在新的待处理交易到达时通知。要检查状态是否已更改，请调用eth getfilterchanges。

##### 参数

无

##### 返回

`QUANTITY` - 过滤器ID.

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_newPendingTransactionFilter","params":[],"id":73}'
#结果
{
	"jsonrpc": "2.0",
	"id": 73,
	"result": "0x87ebfe8410232d8494c311609ccbccfb"
}
```

------

#### eth_uninstallFilter

卸载具有给定ID的过滤器。应始终在不再需要监视时调用。另外，当一段时间内没有使用eth_etfilterchanges请求它们时，过滤器超时。（也就是自动被卸载了，不存在了）

##### 参数

1. `QUANTITY` -过滤器ID.

```
params: [
  "0x87ebfe8410232d8494c311609ccbccfb" 
]
```

##### 返回

`Boolean` - 过滤器卸载成功返回true,卸载失败返回false

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_uninstallFilter","params":["0xec0664913dc2f614775973492b6fc939"],"id":74}'

#结果
{
  "id":1,
  "jsonrpc": "2.0",
  "result": true
}
```

------

#### eth_getFilterChanges

过滤器的轮询方法，该方法返回自上次轮询以来发生的日志数组.

##### 参数

1. `QUANTITY` - 过滤器ID.

```
params: [
  "0xadb2905b7b28ad95e4bb9cda2153f9a7"
]
```

##### 返回

`Array` - 日志对象数组，如果自上次轮询后没有任何更改，则为空数组。

- 过滤器是使用eth_newBlockFilter创建的则返回区块哈希（32字节）例如. `["0x3454645634534..."]`.
- 过滤器是使用eth_newPendingTransactionFilter创建的则返回交易哈希（32字节）例如 `["0x6345343454645..."]`.
- 对于使用eth_newFilter创建的过滤器，日志是具有以下参数的对象:
  - `removed`: `TAG` - `true` 由于链重组而删除日志时. false如果它是有效的日志.
  - `logIndex`: `QUANTITY` -在区块中的日志索引位置，当日志转改为pending时为空。
  - `transactionIndex`: `QUANTITY` -交易索引位置，当日志状态为pengding时为空
  - `transactionHash`: `DATA`, 32 Bytes - 创建此日志的交易的哈希。当其为待处理日志时为空。
  - `blockHash`: `DATA`, 32 Bytes -此日志所在的块的哈希。当它待处理时为空。当其待处理日志时为空.
  - `blockNumber`: `QUANTITY` - 此日志所在的块号。当它为待处理时为空。当其待处理日志时为空。
  - `address`: `DATA`, 20字节 - 产生此日志的地址.
  - `data`: `DATA` -包含非索引的参数.
  - `topics`: `Array of DATA` - 索引日志参数的0到4 32字节数据数组。（在solidity中：第一个主题是事件签名的散列(例如. `Deposit(address,bytes32,uint256)`), 除非您用匿名说明符声明了事件.)

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getFilterChanges","params":["0xadb2905b7b28ad95e4bb9cda2153f9a7"],"id":73}'
#结果
{
	"jsonrpc": "2.0",
	"id": 73,
	"result": ["0x6896e28f868990731dbcaf8e42ca42403a5f3a49986fd89302dbc2b82b437357"]
}
```

------

#### eth_getFilterLogs

返回与给定ID匹配的过滤器的所有日志的数组.

##### 参数

1. `QUANTITY` - 过滤器ID.

```
params: [
  "0xadb2905b7b28ad95e4bb9cda2153f9a7" 
]
```

##### 返回

查看eth_getFilterChanges

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getFilterLogs","params":["0xadb2905b7b28ad95e4bb9cda2153f9a7"],"id":73}'
```

结果查看eth_getFilterChanges

------

#### eth_getLogs

返回与给定过滤器对象匹配的所有日志的数组。

##### 参数

1. `Object` - 过滤器选项:

- `fromBlock`: `QUANTITY|TAG` - （可选，默认为:"latest"）区块号（区块高度）或者"latest"表示最新已经挖出来区块,或者pengding,earliest表示还没有打包的交易。
- `toBlock`: `QUANTITY|TAG` - （可选，默认为:"latest"）区块号（区块高度）或者"latest"表示最新已经挖出来区块,或者pengding,earliest表示还没有打包的交易。
- `address`: `DATA|Array`, 20 Bytes - 20个字节- (可选) 合约地址或者日志组织的一个地址列表
- `topics`: `Array of DATA`, -(可选) 32个字节数据主题数组，主题是取决于顺序的，每个主题可以是一个数组或的选项
- `blockhash`: `DATA`, 32字节-（可选）加上eip-234，block hash是一个新的筛选选项，它限制返回到具有32字节hash block hash的单个块的日志。使用block hash相当于fromblock=to block=hash block hash的块号。如果筛选条件中存在blockhash，则不允许使用fromblock或toblock。

```
params: [{
  "topics": ["0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b"]
}]
```

##### 返回

查看eth_getFilterChanges。

##### 示例

```
#请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getLogs","params":[{"topics":["0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b"]}],"id":74}'
```

结果查看eth_getFilterChanges。

------

#### eth_getWork

返回当前块的哈希、seedhash和要满足的边界条件

##### 参数

无

##### 返回

`Array` - 具有以下属性的数组:

1. `DATA`, 32 字节 - 当前区块头pow哈希
2. `DATA`, 32 字节 - 已经废弃.
3. `DATA`, 32 字节 - 边界条件 ("target"), 2^256 / difficulty.

##### 示例

```
#请求
 curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_getWork","params":[],"id":73}'
#结果
{
	"jsonrpc": "2.0",
	"id": 73,
	"result": ["0xe92c313631c37d927c653a623828f275ec2a23b8904587c27457e3fd00817400", "0x0000000000000000000000000000000000000000000000000000000000000000", "0x000207e6bdba2844ab29ef267191db79e643e013cd09b9d7089d84d8dbb6d34e"]
}
```

------

#### eth_submitWork

用于提交工作证明解决方案.

##### 参数

1. `DATA`, 8 Bytes - 找到的nonce (64位)
2. `DATA`, 32 Bytes - 头pow哈希(256位)
3. `DATA`, 32 Bytes - 混合摘要 (256位)

```
params: [
  "0x0000000000000001",
  "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
  "0xD1FE5700000000000000000000000000D1FE5700000000000000000000000000"
]
```

##### 返回

`Boolean` -如果提供的解决方案有效，则返回true，否则返回false.

##### 示例

```
#请求
 curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0", "method":"eth_submitWork", "params":["0x0000000000000001", "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef", "0xD1GE5700000000000000000000000000D1GE5700000000000000000000000000"],"id":73}'
#结果
{
  "id":73,
  "jsonrpc":"2.0",
  "result": true
}
```

------

#### eth_submitHashrate

用于提交挖矿哈希率。

##### 参数

1. `Hashrate`, 哈希率的十六进制字符串表示形式（32字节）
2. `ID`, String - 标识客户端的随机十六进制（32字节）ID

```
params: [
  "0x0000000000000000000000000000000000000000000000000000000000500000",
  "0x59daa26581d0acd1fce254fb7e85952f4c09d0915afd33d3886cd914bc7d283c"
]
```

##### 返回

`Boolean` - 如果提交成功，则返回true，否则返回false。

##### 示例

```
#请求
 curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0", "method":"eth_submitHashrate", "params":["0x0000000000000000000000000000000000000000000000000000000000500000", "0x59daa26581d0acd1fce254fb7e85952f4c09d0915afd33d3886cd914bc7d283c"],"id":73}'
#结果
{
  "id":73,
  "jsonrpc":"2.0",
  "result": true
}
```

------


