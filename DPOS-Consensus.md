## 部署DPOS共识子链网络

### 1. 创世区块
```json
{
  "config": {
    "chainId": 10388,
    "dpos": {
      "period": 3,
      "epoch": 300,
      "maxSignersCount": 21,
      "minVoterBalance": 100000000000000000000,
      "genesisTimestamp": 1554004800,
      "signers": [
        "3d50e12fa9c76e4e517cd4ace1b36c453e6a9bcd",
        "f97df7fe5e064a9fe4b996141c2d9fb8a3e2b53e",
        "ef90068860527015097cd031bd2425cb90985a40"
      ],
      "pbft": false,
      "voterReward": true
    }
  },
  "nonce": "0x0",
  "timestamp": "0x5ca03b40",
  "extraData": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": "0x47b760",
  "difficulty": "0x1",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "alloc": {
    "3d50e12fa9c76e4e517cd4ace1b36c453e6a9bcd": {
      "balance": "0x21e19e0c9bab2400000"
    },
    "ef90068860527015097cd031bd2425cb90985a40": {
      "balance": "0x21e19e0c9bab2400000"
    },
    "f97df7fe5e064a9fe4b996141c2d9fb8a3e2b53e": {
      "balance": "0x21e19e0c9bab2400000"
    }
  },
  "number": "0x0",
  "gasUsed": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```
+ `period` dpos出块间隔时间，单位为秒
+ `epoch` dpos间隔多少个块定期清除投票（清除后需要投票者重新发起投票交易)
+ `maxSignersCount` dpos最大允许的生产者数量
+ `minVoterBalance` dpos最小允许的投票额度，单位为Wei
+ `voterReward` dpos投票者能否获得奖励（若开启，则在生产者出块时投票者也能获得分红）
+ `genesisTimestamp` dpos允许初始块出块的时间，并通过此时间计算后续出块的时间与生产者
+ `signers` dpos初始生产者列表
+ `pbft` dpos是否在每轮出块后使用pbft的方式确认每一个区块
+ `alloc` dpos初始生产者抵押投票数额

### 2. 子链初始化流程

#### 方式一. 使用sipe初始化

1. 创建或导入生产者账户
    ```shell script
    sipe --datadir=dposdata account new 
    ``` 
   
2. 将创建或导入的生产者地址写入genesis.json中，同时写入初始投票数额（参考1.创世区块）

3. 初始化子链节点
    ```shell script
    sipe --datadir=dposdata --role=subchain init genesis.json
    ```
   
#### 方式二. 使用consensus工具一键初始化集群
在cmd/consensus目录下运行init_dpos.sh
```shell script
 cd cmd/consensus
 ./init_dpos.sh --numNodes 3
```
+ `numNodes` 生成集群节点数量

初始化完成后，会在cmd/consensus/dposdata目录下建立对应节点文件

### 3. 子链启动流程
   ```shell script
   sipe --datadir=dposdata --mine --etherbase=<生产者地址> --unlock=<生产者地址> --password=<密码文件> --port=30303  --role=subchain --v5disc
   ```

### 4. 投票与取消投票

#### 4.1 发起投票交易
```shell script
> eth.sendTransaction({from:"<投票地址>",to:"<被投票地址>",value:0,data:web3.toHex("dpos:1:event:vote")})
```
#### 4.2 发起取消投票交易
```shell script
> eth.sendTransaction({from:"<投票地址>",to:"<被投票地址>",value:0,data:web3.toHex("dpos:1:event:devote")})
``` 
    
### 5. 查看共识状态
```shell script
> dpos.getSnapshot()
```
+ `candidates` 矿工候选者名单
+ `confirmedNumber` 确认的区块高度
+ `minerReward` 每个块生产者获得的奖励千分比，若开启`voterReward`，剩下的为投票者的奖励
+ `signers` 列举生产者名单与出块顺序
+ `punished` 列举每个生产者因未按时出块受到的惩罚信息
+ `tally` 列举每个候选人的总得票数
+ `votes` 列举投票信息
+ `voters` 投票人发起投票的区块高度
