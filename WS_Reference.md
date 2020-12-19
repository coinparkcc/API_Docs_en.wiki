
## WebSocket API Subscribe 

## Subscribe Kline

* channel: bibox_sub_spot_$pair_kline_$period

After buliding the connection with WebSocket API, sending the data with the following format to server to subscribe data

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_$pair_kline_$period"
}
```

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| pair       | true  | string | Trading pair         |       | BTC_USDT, ETH_USDT......|
| period       | true  | string | K line period          |       | 1min, 5min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, day, week |

**the example of subscribing correctly**

* subscribe correctly

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ETH_BTC_kline_1min"
}
```

* The example of subscribing success return data

```js
[{
  "channel": "bibox_sub_spot_ETH_BTC_kline_1min",
  "data_type": 0, //Subscribe one time of returning total value sucessfully, then return increment value
  "data": 
  [
      {
          "time":1536310020000,
          "open":"0.06614",
          "high":"0.06659",
          "low":"0.06604",
          "close":"0.06652",
          "vol":"74056.89597166"
      },
      {
          "time":1536310080000,
          "open":"0.06652",
          "high":"0.06652",
          "low":"0.06652",
          "close":"0.06652",
          "vol":"100"
      }
  ]
}]
```
* `"data_type"` The type of data marked to be returned , 0-return total value, 1-return incremental value

* data description

```js
  "data": {
    "time": the starting time of K line period,
    "open": the openging price,
    "high": The highest price,
    "low": the lowest price,
    "close": the closing price
    "vol":  trading volume
  }

```

Client will receive the incremental data as long as **Kline** updates, for example
```json
[{
  "channel": "bibox_sub_spot_ETH_BTC_kline_1min",
  "data_type": 1, 
  "data": 
  [
      {
          "time":1536310020000,
          "open":"0.06614",
          "high":"0.06659",
          "low":"0.06604",
          "close":"0.06652",
          "vol":"74056.89597166"
      },
      {
          "time":1536310080000,
          "open":"0.06652",
          "high":"0.06652",
          "low":"0.06652",
          "close":"0.06652",
          "vol":"100"
      }
  ]
}]
```
Note: 2 closest k lines will be returned every time, when incremental value k line be returned


**example of subscribing wrongly**

subscribe wrongly (wrong pair, capitalized sensitively)

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_eth_btc_kline_1min"
}
```

The example of subscribing wrongly return data

```js
{
  "channel": "bibox_sub_spot_eth_btc_kline_1min",
  "error": 
  {
       "code": "3009",
       "msg":"推送订阅channel不合法"
  }
}
```

## Subscribe Market

* channel: bibox_sub_spot_ALL_ALL_market

After buliding the connection with WebSocket API, sending the data with the following format to server to subscribe data

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_market"
}
```

subscribe correctly

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_market"
}
```

The example of subscribing success return data 

```js
[{
  "channel": "bibox_sub_spot_ALL_ALL_market",
  "data_type": 0, 
  "data":
    [
        {
            "id":1,
            "coin_symbol":"ETH",
            "currency_symbol":"BTC",
            "last":"0.06604",
            "high":"0.06712",
            "low":"0.06421",
            "change":"+0.00121",
            "percent":"+1.87%",
            "vol24H":"54475636",
            "amount":"3571.11",
            "last_cny":"2000.91",
            "high_cny":"2000.95",
            "low_cny":"2000.83",
            "last_usd":"380.2",
            "high_usd":"381.43",
            "low_usd":"378.23"
        },
        ...  //others
    ]
}]
```

data description

```js
 {
     "id": pair id
     "coin_symbol": Trading Token
     "currency_symbol": Pricing Token
     "last": 24h the lastest price
     "high": 24h the highest price
     "low": 24h the lowest price
     "change": 24h price change
     "percent": 24h price change percentage
     "vol24H": 24h trading volume
     "amount": 24h trading amount
     "last_cny": The lastest price equivelant to CNY
     "high_cny": The highest price equivelant to CNY
     "low_cny": The lowest price equivelant to CNY
     "last_usd": The lastest price equivelant to USD
     "high_usd": The highest price equivelant to USD
     "low_usd": The lowest price equivelant to USD
 }
```

Client will receive the incremental data as long as **Market** updates, for example

```js
[{
  "channel": "bibox_sub_spot_ALL_ALL_market",
  "data_type": 1, 
  "data":
    [
        {
            "id":1,
            "coin_symbol":"ETH",
            "currency_symbol":"BTC",
            "last":"0.06604",
            "high":"0.06712",
            "low":"0.06421",
            "change":"+0.00121",
            "percent":"+1.87%",
            "vol24H":"54475636",
            "amount":"3571.11",
            "last_cny":"2000.91",
            "high_cny":"2000.95",
            "low_cny":"2000.83",
            "last_usd":"380.2",
            "high_usd":"381.43",
            "low_usd":"378.23"
        }
    ]
}]
```

## Subscribe Depth

* channel: bibox_sub_spot_$pair_depth

After buliding the connection with WebSocket API, sending the data with the following format to server to subscribe data

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_$pair_depth"
}
```

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| pair       | true  | string | Trading pair                |       | BTC_USDT, ETH_USDT......|


**the example of subscribing correctly**

subscribe correctly

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ETH_BTC_depth"
}
```

The example of subscribing success return data 

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_depth",
    "data_type": 0,
    "data": {
        "pair":"ETH_BTC",
        "update_time":1536648343927,
        "asks":[
            {
                "price":"0.0683",
                "volume":"1048.8046"
            },
            {
                "price":"0.06831",
                "volume":"1008.2509"
            },
            ... // other data
        ],
        "bids":[
            {
                "price":"0.06801",
                "volume":"2.3472"
            },
            {
                "price":"0.06793",
                "volume":"0.3458"
            },
            ... // other data
        ]
    }
}]
```
datadescription

```js
"bids": The depth list of buyers
"asks": The depth list of sellers 
{
    "price": order price,
    "volume": order amount
}
```

Client will receive the all measured data as long as **Depth** updates, for example

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_depth",
    "data_type": 0,
    "data": {
        "pair":"ETH_BTC",
        "update_time":1536648343927,
        "asks":[
            {
                "price":"0.0683",
                "volume":"1048.8046"
            },
            {
                "price":"0.06831",
                "volume":"1008.2509"
            },
            ... // other data
        ],
        "bids":[
            {
                "price":"0.06801",
                "volume":"2.3472"
            },
            {
                "price":"0.06793",
                "volume":"0.3458"
            },
            ... // other data
        ]
    }
}]
```

## Subscribe Deals

* channel: bibox_sub_spot_$pair_deals

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_$pair_deals"
}
```

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| pair       | true  | string | Trading pair                |       | BTC_USDT, ETH_USDT......|


**the example of subscribing correctly**

subscribe correctly

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ETH_BTC_deals"
}
```

The example of subscribing success return data 

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_deals",
    "data_type": 0,
    "data":[
        {
            "id":71890943,
            "pair":"ETH_BTC",
            "price":"0.06788",
            "amount":"9705.9732",
            "time":1536648308000,
            "side":2
        },
        {
            "id":71890942,
            "pair":"ETH_BTC",
            "price":"0.06788",
            "amount":"11914.8712",
            "time":1536648308000,
            "side":2
        },
        ... // other data
    ]
}]
```
data description

```js
{
    "id": Trading history id,
    "pair": Trading pair,
    "price": The average price of trading,
    "amount": trading amount,
    "time": trading timestamp,
    "side": Taker trading side, 1-Buy, 2-Sell
}
```

Client will receive the incremental data as long as **Deals** updates, for example

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_depth",
    "data_type": 1,
    "data":[
        {
            "price":"0.06788",
            "amount":"9705.9732",
            "time":1536648308000,
            "side":2
        },
        {
            "price":"0.06788",
            "amount":"11914.8712",
            "time":1536648308000,
            "side":2
        },
        ... // other data
    ]
}]
```

## Subscribe Ticker

* channel: bibox_sub_spot_$pair_ticker

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_$pair_ticker"
}
```

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| pair       | true  | string | Trading pair                |       | BTC_USDT, ETH_USDT......|


**the example of subscribing correctly**

subscribe correctly

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ETH_BTC_ticker"
}
```

The example of subscribing success return data 

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_ticker",
    "data_type": 0,
    "data":{
        "pair":"ETH_BTC",
        "last":"0.06837",
        "last_usd":"381.43",
        "last_cny":"2000.96",
        "high":"0.07401",
        "low":"0.06628",
        "buy":"0.06814",
        "buy_amount":"2654.5376",
        "sell":"0.06876",
        "sell_amount":"170.3094",
        "vol":"48027601",
        "percent":"-6.73%",
        "timestamp":1536650154258,
        "base_last_cny":"2000.96838961"
    }
}]
```
data description

```js
"data":{
   "pair": Trading pair
   "last": the lastest price
   "last_cny": The lastest price equivelant to CNY
   "last_usd": The lastest price equivelant to USD
   "high": 24h The highest price
   "low": 24h the lowest price
   "buy": The highest bid price
   "buy_amount": The highest bid amount
   "sell": The lowest ask price
   "sell_amount": The lowest ask amount
   "vol": 24h trading volume
   "percent": 24h price change percentage
   "timestamp": Timestamp
   "base_last_cny": The lastest trading price, equivalent to CNY (remains 8 decimals)
}
```

Client will receive the all measured data as long as **Ticker** updates, for example

```js
[{
    "channel": "bibox_sub_spot_ETH_BTC_ticker",
    "data_type": 0,
    "data":{
        "pair":"ETH_BTC",
        "last":"0.06837",
        "last_usd":"381.43",
        "last_cny":"2000.96",
        "high":"0.07401",
        "low":"0.06628",
        "buy":"0.06814",
        "buy_amount":"2654.5376",
        "sell":"0.06876",
        "sell_amount":"170.3094",
        "vol":"48027601",
        "percent":"-6.73%",
        "timestamp":1536650154258,
        "base_last_cny":"2000.96838961"
    }
}]
```

## Subscribe Login

* channel: bibox_sub_spot_ALL_ALL_login

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_login",
  "apikey": "thisisyourapikey",
  "sign": "thisissigneddata"
}
```

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| apikey       | true  | string | Your apikey                |       | |
| sign       | true  | string | Use your apisecret to sign the whole request data                |       | |

Note: Subscription Login channel will push user-related messages, including: assets, pending orders and history of orders


### Sign Steps

* 1.Before sign

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_login",
  "apikey": "thisisyourapikey"
}
```
* 2.**Sort in ascending** with the key of Object

```js
{
  "apikey": "thisisyourapikey",
  "channel": "bibox_sub_spot_ALL_ALL_login",
  "event": "addChannel"
}
```
* 3.Format the data and sign

```js
let data = {
             "apikey": "thisisyourapikey",
             "channel": "bibox_sub_spot_ALL_ALL_login",
             "event": "addChannel"
           };
let secret = "thisisyourapisecret";
let sign = CryptoJS.HmacMD5(JSON.stringify(data), secret).toString(); // 签名结果 thisissigneddata
```
* 4.Append the signed data to the request params

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_login",
  "apikey": "thisisyourapikey",
  "sign": "thisissigneddata"
}
```

### the example of completed signature
 
nodejs implements

```js

let CryptoJS = require("crypto-js");

function getSign(data) {
    let secret = "your apisecret";
    let sdic = Object.keys(data).sort();//sort in ascending
    let dataTmp = {};
    for(let ki in sdic){
        dataTmp[sdic[ki]] = data[sdic[ki]];
    }
    return CryptoJS.HmacMD5(JSON.stringify(dataTmp), secret).toString();
}

let data = {
   "event": "addChannel",
   "channel": 'bibox_sub_spot_ALL_ALL_login',
   "apikey": "your apikey"
};
let sign = getSign(data);//return the signed data
data.sign = sign;

```

### the example of subscribing correctly

#### subscribe correctly 

```js
{
  "event": "addChannel",
  "channel": "bibox_sub_spot_ALL_ALL_login",
  "apikey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "sign": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

#### the successful response

```js
[{
    "channel": "bibox_sub_spot_ALL_ALL_login",
    "data_type": 0,
    "data":{ result: '订阅成功' }
}]
```

Client will receive the incremental data as long as **the user-related data(assets, pending orders and history of orders)** updates, for example

#### Normal account assets

* credit --> normal

```js
[{
     "channel":"bibox_sub_spot_ALL_ALL_login",
     "binary":"0",                              //push compressed data or not, 0-no, 1-yes
     "data_type":1,
     "data":{
         "assets":{                             //Type of Assets
             "normal":{                         //Normal assets
                 "USDT":{
                     "balance":"20.52027574",
                     "freeze":"22.12000000"
                 }
             }
         }
     }
 }]
```

#### Credit account assets

* assets --> credit

```js
[{
     "channel":"bibox_sub_spot_ALL_ALL_login",
     "binary":"0",
     "data_type":1,
     "data":{
         "assets":{                                 //Type of Assets
             "credit":{                             //Credit assets
                 "BTC_USDT":{
                     "BTC":{
                         "balance":"100",
                         "freeze":"0.00000000"
                     },
                     "USDT":{
                         "balance":"10",
                         "freeze":"0.00000000"
                     }
                 }
             }
         }
     }
 }]
```
Note: Credit account assets are distinguished by Pair. The same currencies under different pairs (such as the USDT in ETH_USDT and BTC_USDT) are not related to each other.

#### Spot Pending orders

* orderpending

```js
[{
     "channel":"bibox_sub_spot_ALL_ALL_login",
     "binary":"0",
     "data_type":1,
     "data":{
         "orderpending":{                           //Type of Pending orders
             "id":159,
             "createdAt": 1512756997000,
             "account_type":0,  
             "coin_symbol":"LTC",                    //Trading Token
             "currency_symbol":"BTC",                //Pricing Token
             "order_side":2,                         //Trading side 1-Buy, 2-Sell
             "order_type":2,                         //2-limit order
             "price":"0.00900000",                   //order price
             "amount":"1.00000000",                  //order amount
             "money":"0.00900000",                   //currency amount (price * amount)
             "deal_amount":"0.00000000",             //deal amount
             "deal_percent":"0.00%",                 //deal percentage
             "unexecuted":"0.00000000",              //unexecuted amount
             "status":1                              //Status, -1-rejected，1-to be dealt, 2-dealt partly, 3-dealt totally, 4- cancelled partly, 5-cancelled totally, 6-to be cancelled
         }
     }
 }]
```

#### History of spot orders

* 关键字 history

```js
[{
     "channel":"bibox_sub_spot_ALL_ALL_login",
     "binary":"0",
     "data_type":1,
     "data":{
         "history":{                                    //Type of History orders
             "id":"123432223346763",
             "createdAt": 1512756997000,
             "account_type":0,
             "coin_symbol":"LTC",
             "currency_symbol":"BTC", 
             "order_side":2, 
             "order_type":2,
             "price":"0.00886500", 
             "amount":"1.00000000",
             "money":"0.00886500",
             "relay_id":"11221615825364891",            // Order id
             "fee":0
         }
     }
}]
```