- example endpoint url: http://testchain.blocko.io/


### 블록체인 상태 조회
- api: `GET /blockchain`
- ex: http://testchain.blocko.io/blockchain

```json
{
  "best_block_hash": "00001a4206922b35c9dd937aa0147e07b168455083edef93ada41cd3a6cd684e",
  "best_height": 7530
}
```


### 블록 조회
- api: `GET /blocks/{block_id}`
- ex: http://testchain.blocko.io/blocks/000010e5f5d5d8109979f5ed6bdf597e18526b0012aa85ed867234f1e6930852

```json
{
  "block_hash": "000010e5f5d5d8109979f5ed6bdf597e18526b0012aa85ed867234f1e6930852",
  "height": 6471,
  "confirmation_time": "2017-08-16T07:34:53Z",
  "parent": "000013a7e7c369c1be063205a83de8e60cb9fc4969ec4a079f6bbc652e975bd4",
  "children": [
    "00001daba12b9d8109af6920914eecb678c928c53ecc62f263f3b85494da6ab5"
  ],
  "transaction_list": [
    "a8e528fc9edf28cfa72868b65c3b3678d385ab28c51cf3254cd8c207c69e22da",
    "a05e7ecfd22aac562d3c2e0e52b42dbcb2af714a9a32c39475520a4c7d583c4e"
  ]
}
```


### 트랜잭션 조회
- api: `GET /transactions/{transaction_id}`
- ex: http://testchain.blocko.io/transactions/a05e7ecfd22aac562d3c2e0e52b42dbcb2af714a9a32c39475520a4c7d583c4e

```json
{
  "transaction_hash": "a05e7ecfd22aac562d3c2e0e52b42dbcb2af714a9a32c39475520a4c7d583c4e",
  "block_hash": [{
    "block_hash": "000010e5f5d5d8109979f5ed6bdf597e18526b0012aa85ed867234f1e6930852",
    "block_height": 6471
  }],
  "coinbase": false,
  "inputs": [{
    "transaction_hash": "730b29f8866700d3aa6f84800611eb9048ba532696aaa4c66ae320c344947850",
    "output_index": 0,
    "address": ["12NziPURoP4H7rr6WBpyjhepBptjYBZavJ"],
    "value": "5000000000"
  }],
  "outputs": [{
      "index": 0,
      "address": ["12M9ymUPRxMfpheSMt5NmqCuABQqi5Wky5"],
      "value": "100000000",
      "script": "76a9140ec7f0a9de5bcefded2611d61b973e39a54c0c5c88ac",
      "used": false
    }, {
      "index": 1,
      "address": ["12NziPURoP4H7rr6WBpyjhepBptjYBZavJ"],
      "value": "4899990000",
      "script": "76a9140f2109b07ca9eb070f7fdc18d60780a96bf80e5c88ac",
      "used": false
  }],
  "time": "2017-08-16T07:34:53Z",
  "addresses": ["12M9ymUPRxMfpheSMt5NmqCuABQqi5Wky5", "12NziPURoP4H7rr6WBpyjhepBptjYBZavJ"]
}
```


### 잔고 조회
- api: `GET /addresses/{address}/balance`
- ex: http://testchain.blocko.io/addresses/12M9ymUPRxMfpheSMt5NmqCuABQqi5Wky5/balance

```json
{
  "balance": 100000000
}
```


### 거래내역 조회
- api: `GET /addresses/{address}/history`
- ex.http://testchain.blocko.io/addresses/12M9ymUPRxMfpheSMt5NmqCuABQqi5Wky5/history

```json
[
  "a05e7ecfd22aac562d3c2e0e52b42dbcb2af714a9a32c39475520a4c7d583c4e"
]
```


### UTXO 조회
- api: `GET /addresses/{address}/unspentoutputs`
- ex: http://testchain.blocko.io/addresses/12M9ymUPRxMfpheSMt5NmqCuABQqi5Wky5/unspentoutputs

```json
[
  {
    "transaction_hash": "4e3c587d4c0a527594c3329a4a71afb2bc2db4520e2e3c2d56ac2ad2cf7e5ea0",
    "index": 0,
    "value": "100000000",
    "script": "76a9140ec7f0a9de5bcefded2611d61b973e39a54c0c5c88ac",
    "confirmations": 1066
  }
]
```


### 트랜잭션 전송
- api: `POST /transactions`
- parameter:

|Field|Type|Value|
|--|--|--|
|tx|string|signed raw transaction|
