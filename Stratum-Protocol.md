# Stratum协议说明

## 1.协议综述

​	SIPC对标准Stratum协议进行了简化。协议实现流程为：当网络中有新区块（new block）生成时，如果gominer(客户端)已经成功订阅任务（mining.subscribe）和身份认证（mining.authorize），gominer就会收到sipe（矿池）发布的任务（mining.notify）并进行挖矿（mining），直到计算出满足任务目标的的nonce，便向sipe提交任务（mining.submit）。如下图：

<div align=center><img src="https://github.com/simplechain-org/whitepaper/blob/master/%E6%8C%96%E7%9F%BF%E6%89%8B%E5%86%8C/Windows/Stratum%E5%8D%8F%E8%AE%AE.png" width=600 alt=""/></div>

# 2.Stratum协议

### 2.1.任务订阅

​	矿机启动，首先以mining.subscribe方法向矿池连接，用来订阅工作。矿池以mining.notify返回订阅号。Client:

```json
{
  "id": 1,
  "method": "mining.subscribe",
  "params": [
    "gominer/pool.1.0.0",
    "Pool/1.0.0"
  ]
}
```



Server:

```json
{
  "id": 1,
  "result": [
    [
      "mining.notify",
      "ae6812eb4cd7735a302a8a9dd95cf71f" //订阅号
    ],
    [
      "mining.set_difficulty", //待拓展
      "290003c9785fd6cd2" //待拓展
    ],
    "080c", //待拓展
    4 //待拓展
  ],
  "error": null
}
```

#### 2.2.任务分配

该命令由矿池定期发给矿机，当矿机以mining.subscribe方法登记后，矿池应该马上以mining.notify返回该任务。

```json
{
  "params": [
    "1b00000003",//taskId
      "e55080e86765e80bb78583f79ae10137f4b67084574ff5f76bef3e9021fbdb49e55080e86765e80bb78583f79ae10137f4b67084574ff5f76bef3e9021fbdb4900000000000000000000000000000000",//powHash
    "0", //min nonce
    "ffffffffffffffff", // max nonce
    "450b883", // difficulty
    "1577cb7aae0fbfd2", //timestamp
    true // 重启任务
  ],
  "id": 1,
  "method": "mining.notify"
}
```

另：rpc接口中的“eth_getWork”与之相适应，请求：

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getWork","params":[],"id":73}'
```

sipe返回：

```json
{
    "jsonrpc": "2.0",
    "id": 73,
    "result": [
        "0x5e87b3f9381b63984e5a0b530996d9de4493eb8e018a8b1b262b3879074f757b5e87b3f9381b63984e5a0b530996d9de4493eb8e018a8b1b262b3879074f757b00000000000000000000000000000000",//powHash
        "14c5c"// difficulty
    ]
}
```



#### 2.3.矿机登录

矿机以mining.authorize方法，用某个帐号和密码登录到矿池，密码可空，矿池返回true登录成功。该方法必须是在初始化连接之后马上进行，否则矿机得不到矿池任务。

Client:

```json
{
  "Id": 2,
  "Method": "mining.authorize",
  "Params": [
    "gominer", // miner name
    "1" // password
  ]
}
```

Server:

```json
{
  "error": null,
  "id": 2,
  "result": true //成功
}
```

#### 2.4.结果提交

矿机找到合法nonce值时，就以"mining.submit"方法向矿池提交任务。矿池返回true即提交成功，如果失败则error中有具体原因。

Client:

```json
{
  "params": [
    "miner1", // miner name
    "1b00000003", // taskId
    "1b00000003", // taskId
    "b2957c02", //nonce
    "b2957c02" //nonce
  ],
  "id": 4,
  "method": "mining.submit"
}
```

Server:

```json
{
  "error": null,
  "id": 4,
  "result": true //提交成功
}
```

另：rpc接口中的“eth_getWork”与之相适应，请求：(params[0]--nonce;params[1]—powHash前32字节)

```shell
curl -X POST --data {"jsonrpc":"2.0", "method":"eth_submitWork", "params":["0x0000000000001ed5", "0x5e87b3f9381b63984e5a0b530996d9de4493eb8e018a8b1b262b3879074f757b"],"id":73} 
```

sipe返回:

```json
{
  "id":73,
  "jsonrpc":"2.0",
  "result": true
}
```