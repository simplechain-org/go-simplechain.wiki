# JSON CROSSCHAIN RPC API

## JSON CROSSCHAIN RPC API 参考

------
#### eth_ctxGet

通过跨链交易ID跨链交易单。

##### 参数

1. `DATA`, 32个字节 - 交易的哈希
```shell script
params: [
   '0xb3d2365f88003a01a4b32be451671053171688219c8bdc5dee6fa28031ba5c98'
]
```

##### 返回

`Object` - 跨链交易对象，当没有对应的收据时为null:

- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxGet","params":["0xb3d2365f88003a01a4b32be451671053171688219c8bdc5dee6fa28031ba5c98"],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "value": "0xde0b6b3a7640000",
        "ctxId": "0xb3d2365f88003a01a4b32be451671053171688219c8bdc5dee6fa28031ba5c98",
        "txHash": "0x7643e2d5d8d07790d61e98cbe2359460875e44725ed4d73b43e043be3887a934",
        "from": "0x3db32cdacb1ba339786403b50568f4915892938a",
        "to": "0x0000000000000000000000000000000000000000",
        "status": "waiting",
        "blockHash": "0x9c721cc191aa2900fb8cbbd9cab5b09d8ee800cab83a3019bae7e2a4207efbbc",
        "blockNumber": "0x270",
        "destinationId": "0x57f0",
        "destinationValue": "0xde0b6b3a7640000",
        "input": "0x",
        "v": [
            "0x1dd",
            "0x1de"
        ],
        "r": [
            "0xaeed62546ae36fcf16cbec5d17cb6707f13d1981b4ee4166491c1f3224481a69",
            "0xa8579a5387f7b7c9a28968d319a2c5a4bd0a76ae1cab9c4a4bad12bcbb17b2b1"
        ],
        "s": [
            "0x3f59f5d6f099f3e25545e88e0e36277bd3a16024992f211c13eca70108cc9848",
            "0x44e6ba4f2b0b3f2d48cf7fcee39d6f05f1c15fce3c6b7143e2668a228694ecc5"
        ]
    }
}
```

------
#### eth_ctxGetByNumber

通过跨链交易ID跨链交易单。

##### 参数

1. `BEGIN`, (十六进制)起始高度
2. `END`, (十六进制)终止高度
```shell script
params: [
   "0xaa","0xbb"
]
```

##### 返回


`executed`: - 目的链执行完成的交易ID列表:
`executing`: - 目的链执行中的交易数量:
`finished`: - 确认结束的交易数量:
`finishing`: - 结束还未被确认的交易数量:
`pending`: - 发起链等待锚定节点确认的交易数量:
`waiting`: - 被锚定节点确认，还未被目的链执行的交易数量:

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxGetByNumber","params":["0xaa","0xbb"],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "finished": [
            "0x1fd3f4224f2da0f0042fa34c4a3db2635e387104f3facc86a951eec9778543f7",
            "0x968f4572a31773bd8101ead8b2e3e26f29307fff6ac451ef7ba8bbb91ce2484b",
            "0x2111a7b45f77c2fc385d8db22d7e642e4ecf840169d0684bdfe5c6f5b7dabab1",
            "0x38bdcaa1575e9dfa68e5880800dc12d7febb947f612cf14f808f9715e6726e6a",
        ],
        "waiting": [
            "0x1d938a713f69711f3cf761c6c918237f5b6d77af8e7384c480ab8b7179468cd6",
            "0x96626f2a41d67505c56f520fdedf764cc3e17e94b162fcbffeb585fd0db4e28c"
        ]
    }
}
```
------

#### eth_ctxQuery

通过交易Hash查询跨链交易单。

##### 参数

1. `DATA`, 32个字节 - 交易的哈希
```shell script
params: [
   '0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842'
]
```

##### 返回

`Object` - 跨链交易对象，当没有对应的收据时为null:

- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxQuery","params":["0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842"],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "value": "0xde0b6b3a7640000",
        "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
        "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
        "from": "0x3db32cdacb1ba339786403b50568f4915892938a",
        "to": "0x0000000000000000000000000000000000000000",
        "status": "waiting",
        "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
        "destinationId": "0x57f0",
        "destinationValue": "0xde0b6b3a7640000",
        "input": "0x",
        "v": [
            "0x1de",
            "0x1de"
        ],
        "r": [
            "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
            "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
        ],
        "s": [
            "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
            "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
        ]
    }
}
```
------

#### eth_ctxQueryDestValue

通过目的链币种数额查询跨链交易单。

##### 参数

1. `VALUE`, 目的链币种数额
2. `PAGESIZE`, 每页的交易数量
3. `STARTPAGE`, 从第几页开始
```shell script
params: [
   "0xde0b6b3a7640000",1,1
]
```

##### 返回

`Object` - 跨链交易对象，当没有对应的收据时为null:

- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `status`: `STRING` 交易状态
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxQueryDestValue","params":[0xde0b6b3a7640000",1,1],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "data": {
            "22512": [
                {
                    "value": "0xde0b6b3a7640000",
                    "ctxId": "0xb3d2365f88003a01a4b32be451671053171688219c8bdc5dee6fa28031ba5c98",
                    "status": "waiting",
                    "txHash": "0x7643e2d5d8d07790d61e98cbe2359460875e44725ed4d73b43e043be3887a934",
                    "from": "0x3db32cdacb1ba339786403b50568f4915892938a",
                    "to": "0x0000000000000000000000000000000000000000",
                    "status": "waiting",
                    "blockHash": "0x9c721cc191aa2900fb8cbbd9cab5b09d8ee800cab83a3019bae7e2a4207efbbc",
                    "blockNumber": "0x270",
                    "destinationId": "0x57f0",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "v": [
                        "0x1dd",
                        "0x1de"
                    ],
                    "r": [
                        "0xaeed62546ae36fcf16cbec5d17cb6707f13d1981b4ee4166491c1f3224481a69",
                        "0xa8579a5387f7b7c9a28968d319a2c5a4bd0a76ae1cab9c4a4bad12bcbb17b2b1"
                    ],
                    "s": [
                        "0x3f59f5d6f099f3e25545e88e0e36277bd3a16024992f211c13eca70108cc9848",
                        "0x44e6ba4f2b0b3f2d48cf7fcee39d6f05f1c15fce3c6b7143e2668a228694ecc5"
                    ]
                }
            ]
        },
        "total": 24
    }
}
```
------

#### eth_ctxOwner

通过跨链发起人查询交易列表。

##### 参数

1. `ADDRESS`, 20个字节 - 交易的发起地址
```shell script
params: [
   '0x3db32cdacb1ba339786403b50568f4915892938a'
]
```

##### 返回

`local`: - 本地跨链列表:

- `time`: 跨链交易所在区块的时间戳
- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxOwner","params":["0x3db32cdacb1ba339786403b50568f4915892938a"],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "local": {
            "221": [
                {
                    "value": "0xde0b6b3a7640000",
                    "status": 0,
                    "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
                    "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
                    "from": "0x3db32cdacb1ba339786403b50568f4915892938a",
                    "to": "0x0000000000000000000000000000000000000000",
                    "status": "waiting",
                    "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
                    "destinationId": "0x57f0",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "time": "0x5ebb9cd2",
                    "v": [
                        "0x1de",
                        "0x1de"
                    ],
                    "r": [
                        "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
                        "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
                    ],
                    "s": [
                        "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
                        "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
                    ]
                }
            ]
        }
    }
}
```
------

#### eth_ctxOwnerByPage

通过跨链发起人查询交易列表。

##### 参数

1. `ADDRESS`, 20个字节 - 交易的发起地址
2. `PAGESIZE`, 每页的交易数量
3. `STARTPAGE`, 从第几页开始
```shell script
params: [
   '0x3db32cdacb1ba339786403b50568f4915892938a',1,1
]
```

##### 返回

`data`:`OBJECT` - 本地跨链列表:

- `time`: 跨链交易所在区块的时间戳
- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

`total`:`QUANTITY` - 总交易数量

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxOwnerByPage","params":["0x3db32cdacb1ba339786403b50568f4915892938a",1,1],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "data": {
            "221": [
                {
                    "value": "0xde0b6b3a7640000",
                    "status": 0,
                    "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
                    "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
                    "from": "0x3db32cdacb1ba339786403b50568f4915892938a",   
                    "to": "0x0000000000000000000000000000000000000000",
                    "status": "waiting",
                    "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
                    "destinationId": "0x57f0",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "time": "0x5ebb9cd2",
                    "v": [
                        "0x1de",
                        "0x1de"
                    ],
                    "r": [
                        "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
                        "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
                    ],
                    "s": [
                        "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
                        "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
                    ]
                }
            ]
        },
        "total": 1
    }
}
```
------
#### eth_ctxTakerByPage

通过跨链接单人查询交易列表。

##### 参数

1. `ADDRESS`, 20个字节 - 交易接单地址（'0x0000000000000000000000000000000000000000'则不指定接单人）
2. `PAGESIZE`, 每页的交易数量
3. `STARTPAGE`, 从第几页开始
```shell script
params: [
   '0x8029fcfc954ff7be80afd4db9f77f18c8aa1ecbc',1,1
]
```

##### 返回

`data`:`OBJECT` - 本地跨链列表:

- `time`: 跨链交易所在区块的时间戳
- `value `: `QUANTITY`, 交易数额。
- `ctxId`: `DATA`, 32个字节- 该交易ID。
- `txHash`: `DATA` 32个字节- 交易的哈希。
- `from`: `DATA`, 20个字节 -交易发送者的地址
- `to`: `DATA`, 20个字节 -交易接单者的地址
- `status`: `STRING`, 交易的状态
- `blockHash`: `DATA`, 32个字节- 该交易所在的区块的哈希。
- `destinationId`: `QUANTITY` - 跨链目的链ID。
- `destinationValue`: `QUANTITY`, 目的链币种数额
- `input`: `DATA`, 交易的input数据。
- `v`: `Array` - 交易多签V值数组。
- `r`: `Array` - 交易多签R值数组。
- `s`: `Array` - 交易多签S值数组。

`total`:`QUANTITY` - 总交易数量

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxTakerByPage","params":["0x8029fcfc954ff7be80afd4db9f77f18c8aa1ecbc"],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "data": {
            "221": [
                {
                    "value": "0xde0b6b3a7640000",
                    "status": 0,
                    "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
                    "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
                    "from": "0x3db32cdacb1ba339786403b50568f4915892938a",
                    "to": "0x8029fcfc954ff7be80afd4db9f77f18c8aa1ecbc",  
                    "status": "waiting",
                    "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
                    "destinationId": "0x57f0",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "time": "0x5ebb9cd2",
                    "v": [
                        "0x1de",
                        "0x1de"
                    ],
                    "r": [
                        "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
                        "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
                    ],
                    "s": [
                        "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
                        "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
                    ]
                }
            ]
        },
        "total": 1
    }
}
```
------

#### eth_ctxContent

返回当前所有跨链交易单。

##### 参数

无

##### 返回

`local` - 本地链跨链交易列表
 
`remote` - 跨链目的链交易列表

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxContent","params":[],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "local": {
            "22512": [
                {
                    "value": "0xde0b6b3a7640000",
                    "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
                    "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
                    "from": "0x3db32cdacb1ba339786403b50568f4915892938a",   
                    "to": "0x0000000000000000000000000000000000000000",
                    "status": "waiting",
                    "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
                    "destinationId": "0x57f0",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "v": [
                        "0x1de",
                        "0x1de"
                    ],
                    "r": [
                        "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
                        "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
                    ],
                    "s": [
                        "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
                        "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
                    ]
                }
            ]
        },
        "remote": {
            "22512": [
                {
                    "value": "0xde0b6b3a7640000",
                    "ctxId": "0xf9747951a56fb6392d1c2bddedf5f9cb0f380a43ac7e6345aa2fea73646e14d6",
                    "txHash": "0x43f6150c0c308d2b5325f4f6f5820f00862a14beb2e961780eec518b4f6497c1",
                    "from": "0x8029fcfc954ff7be80afd4db9f77f18c8aa1ecbc",    
                    "to": "0x0000000000000000000000000000000000000000",
                    "status": "waiting",
                    "blockHash": "0x5391c792a14a3ec6be49201dbbf6a023fbb03025e0c600990107276dc3574ff5",
                    "destinationId": "0xdd",
                    "destinationValue": "0xde0b6b3a7640000",
                    "input": "0x",
                    "v": [
                        "0xb003",
                        "0xb003"
                    ],
                    "r": [
                        "0xae8928d14f2d6389803e29d94be0c1a7ef517818cf1a8a2305b282fb9f7cbf68",
                        "0xb7d137e78069d4d2ad39940a4d2a82363fbff32920125853c5feef0b87e91cb4"
                    ],
                    "s": [
                        "0x7ab9cd7f753f4fc1c89a66df1ef8cf6d3c37aaa678164bb4df3fed8b19fc234f",
                        "0x6d36ffed2dcf26278518def89a92e01b74f81e2ff12ecb29b0fc2b49db70566b"
                    ]
                }
            ]
        }
    }
}
```

------

#### eth_ctxContentByPage

分页返回当前所有跨链交易单。

##### 参数

1. `LOCALSIZE`, - 本地跨链列表每页条数。
2. `LOCALPAGE`, - 本地跨链列表从第几页开始。
3. `REMOTESIZE`, - 远端跨链列表每页条数。
4. `REMOTEPAGE`, - 远端跨链列表从第几页开始。

##### 返回

`local` - 本地链跨链交易列表

`remote` - 跨链目的链交易列表

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxContentByPage","params":[1,1,1,1],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "local": {
            "data": {
                "22512": [
                    {
                        "value": "0xde0b6b3a7640000",
                        "ctxId": "0x7bf717aba73c062b9ffc8a8afb78db1cf0e05be1d2728f4fa6b1fd5225a24194",
                        "txHash": "0xd99bd3a1d9b79a2c5564abf698b6da2dcb478d42e97ceb161d31d043fa86b842",
                        "from": "0x3db32cdacb1ba339786403b50568f4915892938a",   
                        "to": "0x0000000000000000000000000000000000000000",
                        "status": "waiting",
                        "blockHash": "0xf72950c97f05a563aa54af8d6e84e7ae7b3a40c99cc100102658a69c7190808b",
                        "destinationId": "0x57f0",
                        "destinationValue": "0xde0b6b3a7640000",
                        "input": "0x",
                        "v": [
                            "0x1de",
                            "0x1de"
                        ],
                        "r": [
                            "0xcfc9d48d8c0425329245c1768fb42140584ad7afa71c4d05c755bce77970c6d",
                            "0x56e5a3205ceefe7e688adcab2f3c71f5245b4d1f2ae0465bd15a462a045b6dcc"
                        ],
                        "s": [
                            "0x5e25bcc98cbc23b86250a974b911c7dc5d628365b85855a50873be7c26a07be3",
                            "0x1a3726f533b935183599c7480df03bbec6ced583330a8aedfb5ac50ab9e7f7a5"
                        ]
                    }
                ]
            },
            "total": 1
        },
        "remote": {
            "data": {
                "22512": [
                    {
                        "value": "0xde0b6b3a7640000",
                        "ctxId": "0xf9747951a56fb6392d1c2bddedf5f9cb0f380a43ac7e6345aa2fea73646e14d6",
                        "txHash": "0x43f6150c0c308d2b5325f4f6f5820f00862a14beb2e961780eec518b4f6497c1",
                        "from": "0x8029fcfc954ff7be80afd4db9f77f18c8aa1ecbc", 
                        "to": "0x0000000000000000000000000000000000000000",
                        "status": "waiting",
                        "blockHash": "0x5391c792a14a3ec6be49201dbbf6a023fbb03025e0c600990107276dc3574ff5",
                        "destinationId": "0xdd",
                        "destinationValue": "0xde0b6b3a7640000",
                        "input": "0x",
                        "v": [
                            "0xb003",
                            "0xb003"
                        ],
                        "r": [
                            "0xae8928d14f2d6389803e29d94be0c1a7ef517818cf1a8a2305b282fb9f7cbf68",
                            "0xb7d137e78069d4d2ad39940a4d2a82363fbff32920125853c5feef0b87e91cb4"
                        ],
                        "s": [
                            "0x7ab9cd7f753f4fc1c89a66df1ef8cf6d3c37aaa678164bb4df3fed8b19fc234f",
                            "0x6d36ffed2dcf26278518def89a92e01b74f81e2ff12ecb29b0fc2b49db70566b"
                        ]
                    }
                ]
            },
            "total": 2
        }
    }
}
```

------

#### eth_ctxStats

获取跨链交易条数。

##### 参数

无

##### 返回

`executed`: - 目的链执行完成的交易数量:
`executing`: - 目的链执行中的交易数量:
`finished`: - 确认结束的交易数量:
`finishing`: - 结束还未被确认的交易数量:
`pending`: - 发起链等待锚定节点确认的交易数量:
`waiting`: - 被锚定节点确认，还未被目的链执行的交易数量:

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_ctxStats","params":[],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "221": {
            "executed": 0,
            "executing": 0,
            "finished": 2064,
            "finishing": 0,
            "pending": 0,
            "waiting": 24
        },
        "22512": {
            "executed": 0,
            "executing": 0,
            "finished": 2068,
            "finishing": 0,
            "pending": 0,
            "waiting": 26
        }
    }
}
```

------

#### eth_poolStats

获取跨链待确认交易池交易条数。

##### 参数

无

##### 返回

`pending`: - 本地已确认跨链条数:
`queue`: - 远程同步跨链条数:

##### 示例

```
//请求
curl localhost:8545 -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_poolStats","params":[],"id":67}'

#结果
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "pending": 0,
        "queue": 0
    }
}
```
------