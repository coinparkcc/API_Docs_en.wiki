## Market Conditions Inquiry (apikey is not required)
### Network Test
* GET https://api.coinpark.com/v1/public?cmd=ping
```
Return Results:
{
    "result": {},
    "cmd":"ping"
}
```

### Trading Pairs Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=pairList
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters:
cmd: "api/pairList"
body: {
}

Return Results:
{
    "result":[
        {"id":1,"pair":"BIX_BTC"},
        {"id":2,"pair":"CP_BTC"},
        ...
    ],
    "cmd":"api/pairList"
}
```
### K Line Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=kline&pair=BIX_BTC&period=1min&size=10
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters:
cmd: "api/kline"
body: {
    pair,       //Trading Pairs, for example, BIX_BTC
    period,     //K line period, possible values ['1min', '3min', '5min', '15min', '30min', '1hour', '2hour', '4hour', '6hour', '12hour', 'day', 'week']
    size,       //from 1 to 1000, as default-return 1000
}

Return Results:
{
    "result":[
        {
            "time":1512660420000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"0"
        },
        {
            "time":1512660480000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"10"
        }
    ],
    "cmd":"api/kline"
}
```
### All Coins Market Quotes Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=marketAll
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters: 
cmd: "api/marketAll"
body: {
}

Return Results: 
{
    "result":[
        {
            "id":4,
            "coin_symbol":"BIX",
            "currency_symbol":"BTC",
            "last":"0.00002704",
            "high":"0.00003480",
            "low":"0.00001951",
            "change":"+0.00000715",
            "percent":"+35.95%",
            "vol24H":"641954",
            "amount":"16.55",
            "last_cny":"1.84",
            "high_cny":"2.37",
            "low_cny":"1.33",
            "last_usd":"0.27",
            "high_usd":"0.35",
            "low_usd":"0.19"
        },
        {
            "id":5,
            "coin_symbol":"ETH",
            "currency_symbol":"BTC",
            "last":"0.04341296",
            "high":"0.04884176",
            "low":"0.04321405",
            "change":"-0.00047878",
            "percent":"-1.09%",
            "vol24H":"86",
            "amount":"3.77",
            "last_cny":"2950.87",
            "high_cny":"3319.88",
            "low_cny":"2937.35",
            "last_usd":"432.60",
            "high_usd":"486.70",
            "low_usd":"430.62"
        }
    ],
    "cmd":"api/marketAll"
}
```
### Single Coin Market Quotes Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=market&pair=BIX_BTC
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters: 
cmd: "api/market"
body: {
    pair,       //Trading Pairs, for example, BIX_BTC
}

Return Results: 
{
    "result":{
        "id":4,
        "coin_symbol":"BIX",            //Trading coin
        "currency_symbol":"BTC",        //Pricing coin
        "last":"0.00002704",            //Last price
        "high":"0.00003480",
        "low":"0.00001951",
        "change":"+0.00000715",         //24h Change
        "percent":"+35.95%",            //24h Change Rate
        "vol24H":"641954",              //24h Volume
        "amount":"16.55",               //24h Trade Value
        "last_cny":"1.84",              //Last price (CNY)
        "high_cny":"2.37",
        "low_cny":"1.33",
        "last_usd":"0.27",              //Last price (USD)
        "high_usd":"0.35",
        "low_usd":"0.19"
    },
    "cmd":"api/market"
}
```
### Market Depth Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=depth&pair=BIX_BTC&size=10
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters: 
cmd: "api/depth"
body: {
    pair,       //Trading Pairs, for example, BIX_BTC
    size,       //from 1 to 200, as default-return 200
}

Return Results: 
{
    "result":{
        "pair":"LTC_BTC",
        "update_time":1510983122681,
        "asks":[                            //seller depth

        ],
        "bids":[                            //buyer depth
            {
                "price":"0.008596",         //Order Price
                "volume":"18.54306495"      //Order Volume
            },
            {
                "price":"0.00859289",
                "volume":"40.13567123"
            }
        ]
    },
    "cmd":"api/depth"
}
```
### Trading Records Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=deals&pair=BIX_BTC&size=10
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters: 
cmd: "api/deals"
body: {
    pair,       //Trading Pairs, for example, BIX_BTC
    size,       //from 1 to 200, as default-return 200
}

Return Results: 
{
    "result":[
        {
            "pair":"LTC_BTC",
            "price":"0.008601",                 //Traded price
            "amount":"24.12584739",             //Traded amount
            "time":"1512721748000",             //Time/Date
            "side":2                            //Trade side, 1-buy 2-sell
        },
        {
            "pair":"LTC_BTC",
            "price":"0.008611",                 
            "amount":"24.23584739",             
            "time":"1512721748000",             
            "side":2                            
        }
    ],
    "cmd":"api/deals"
}
```
### Market Ticker Inquiry
* GET https://api.coinpark.com/v1/mdata?cmd=ticker&pair=BIX_BTC
* POST https://api.coinpark.com/v1/mdata
```
Request Parameters: 
cmd: "api/ticker"
body: {
    pair,       //Trading Pairs, for example, BIX_BTC
}

Return Results: 
{
    "result":{
        "pair":"BIX_BTC",           //trading pair
        "buy":"0.00582132",         //Last bid price
        "buy_amount":"1",           //last bid volume
        "high":"0.00778847",        //24h High
        "last":"0.00582156",        //Last Traded Price
        "low":"0.00540611",         //24h Low
        "sell":"0.00582152",        //Last ask price
        "sell_amount":"1",          //last ask volume
        "timestamp":1510983122665,  //Time Stamp
        "vol":"70.50811953"         //24h Volume
        "percent":"+10.02%"         //24h Change Rate
        "last_cny":"621.53",        //Last Traded Price (CNY)
        "last_usd":"93.93"          //Last Traded Price (USD)
    },
    "cmd":"api/ticker"
}
```
## User Assets Information Inquiry (apikey is required)
### General Account Assets
POST https://api.coinpark.com/v1/transfer
```
Request Parameters: 
cmd: "transfer/assets"
body: {
    select       //Optional, 1-to request details about all coin assets, as default-return total assets of all coins
}

Return Results: 
{
    "result":{
        "total_btc":"107.71371658",             //Total assets (BTC)
        "total_cny":"5587362.53",               //Total assets (CNY)
        "total_usd":"4000.30",                  //Total assets (USD)
        "assets_list":[                         //Total assets details, if there is none, return []
            {
                "coin_symbol":"BTC",
                "balance":"102.31666784",       //Available assets
                "freeze":"0.01800000",          //Frozen assets
                "BTCValue":"1100.35043000",     //BTC Value
                "CNYValue":"59448654.69",       //CNY Value
                "USDValue":"8945419.86",        //USD Value
            },
            {
                "coin_symbol":"ETH",
                "balance":"100.00000000",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     
                "CNYValue":"59448654.69",       
                "USDValue":"8945419.86",        
            },
            {
                "coin_symbol":"LTC",
                "balance":"125.34853787",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     
                "CNYValue":"59448654.69",       
                "USDValue":"8945419.86",      
            },
            {
                "coin_symbol":"BIX",
                "balance":"712.79411732",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     
                "CNYValue":"59448654.69",      
                "USDValue":"8945419.86",        
            }
        ]
    },
    "cmd":"transfer/assets"
}
```
### Withdraw Information
POST https://api.coinpark.com/v1/transfer
```
Request Parameters: 
cmd: "transfer/withdrawInfo",
body: {
    id,  // Withdraw ID
}

Return Results: 
{
    "result":{
      	"id":228,
	"createdAt": 1512756997000,
	"coin_symbol":"LTC",                        // Coin
	"to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // Withdraw Address
	"status":3,                                 // Status, -2: Unapproved; -1, cancelled; 0: Pending Review; 1: Approved (Ready for coins issuing); 2: Issuing 3: Issued
	"amount":"1.00000000",                      // Withdraw Amount
	"fee":0.1                                   // Trading Fee
    },
    "cmd":"transfer/withdrawInfo"
}
```

## Order (apikey is required)
### Place an order
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/trade",
index: 12345,       //random numbers, data type-int, unique identification for certain cmd in batch requests
body: {
    pair,           //Trading pairs, BIX_BTC, BIX_ETH, etc.
    account_type,   //Account type, 0-General Account
    order_type,     //Order type, 2-limit price order
    order_side,     //Trade side, 1-buy, 2-sell
    price,          //Order Price
    amount,         //Order Amount
}

Return Results: 
{
    "result": 34,     //Return Entrusting Order ID
    "index": 12345,   //User-defined random numbers
    "cmd":"orderpending/trade"
}
```
### Cancel an order
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/cancelTrade"
index: 12345,       //random numbers, data type-int, unique identification for certain cmd in batch requests
body: {
    orders_id,  //Entrusting Order ID
}

Return Results: 
{
    "result":"撤销中",
    "index": 12345,   //User-defined random numbers
    "cmd":"orderpending/cancelTrade"
}
```
### Current Entrusting Order
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/orderPendingList"
body: {
    pair,             //Optional, Trading Pairs, compatible parameters
    account_type,     //Optional, Account type, 0-General Account
    page,             //Page number, starts from 1
    size,             //Size
    account_type,     //Optional, Trading coin
    currency_symbol,  //Optional, Pricing coin
    order_side        //Optional, Trade side, 1-buy, 2-sell
}

Return Results: 
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //Account type, 0-General Account
                "coin_symbol":"LTC",                    //Trading coin
                "currency_symbol":"BTC",                //Pricing coin
                "order_side":2,                         //Trade side, 1-buy, 2-sell
                "order_type":2,                         //Order type, 2-limit price order
                "price":"0.00900000",                   //Entrusting order price, 0 for market price order
                "amount":"1.00000000",                  //Entrusting order amount, 0 for market price buy order
                "money":"0.00900000",                   //Entrusting order value, 0 for market price sell order
                "deal_amount":"0.00000000",             //Executed amount
                "deal_percent":"0.00%",                 //Executed proportion
                "unexecuted":"0.00000000",              //Unexecuted amount
                "status":1                              //Status: 1-Pending Execution, 2-Partially executed, 3-Completely executed, 4-Partially Cancelled, 5-Completely Cancelled, 6-Pending Cancellation
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```

### Entrusting Order History
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/pendingHistoryList"
body: {
    pair,             //Optional, Trading Pairs, compatible parameters
    account_type,     //Optional, Account type, 0-General Account
    page,             //Page number, starts from 1
    size,             //Size
    account_type,     //Optional, Trading coin
    currency_symbol,  //Optional, Pricing coin
    order_side,       //Optional, Trade side, 1-buy, 2-sell
    hide_cancel       //Optional, Hide cancelled orders, 0-no, 1-yes
}

Return Results: 
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //Account type, 0-General Account
                "coin_symbol":"LTC",                    //Trading coin
                "currency_symbol":"BTC",                //Pricing coin
                "order_side":2,                         //Trade side, 1-buy, 2-sell
                "order_type":2,                         //Order type, 2-limit price order
                "price":"0.00900000",                   //Entrusting order amount, 0 for market price buy order
                "amount":"1.00000000",                  //Entrusting order amount, 0 for market price buy order
                "money":"0.00900000",                   //Entrusting order value, 0 for market price sell order
                "deal_price":"0.00900000",              //Average Executed Price
                "deal_amount":"1.00000000",             //Executed amount
                "deal_money":"0.00900000",              //Executed value
                "deal_percent":"100%",                  //Executed proportion
                "status":3                              //Status: 1-Pending Execution, 2-Partially executed, 3-Completely executed, 4-Partially Cancelled, 5-Completely Cancelled, 6-Pending Cancellation
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```

### Entrusting Order Details
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/order"
body: {
    id,           //Entrusting Order id
}

Return Results: 
{
    "result":{
        "id":159,
         "createdAt": 1512756997000,
         "account_type":0,                       //Account type, 0-General Account
         "pair":"LTC_BTC",                       //Trading Pairs
         "coin_symbol":"LTC",                    //Trading coin
         "currency_symbol":"BTC",                //Pricing coin
         "order_side":2,                         //Trade side, 1-buy, 2-sell
         "order_type":2,                         //Order type, 2-limit price order
         "price":"0.00900000",                   //Entrusting order amount, 0 for market price buy order
         "amount":"1.00000000",                  //Entrusting order amount, 0 for market price buy order
         "money":"0.00900000",                   //Entrusting order value, 0 for market price sell order
         "deal_amount":"0.00000000",             //Executed amount
         "deal_percent":"0.00%",                 //Executed proportion
         "unexecuted":"0.00000000",              //Unexecuted amount
         "status":1                              //Status: 1-Pending Execution, 2-Partially executed, 3-Completely executed, 4-Partially Cancelled, 5-Completely Cancelled, 6-Pending Cancellation
    },
    "cmd":"orderpending/order"
}
```

### Trade Record Details
POST https://api.coinpark.com/v1/orderpending
```
Request Parameters: 
cmd: "orderpending/orderHistoryList"
body: {
    pair,             //Optional, Trading Pairs, compatible parameters
    account_type,     //Optional, Account type, 0-General Account
    page,             //Page number, starts from 1
    size,             //Size
    account_type,     //Optional, Trading coin
    currency_symbol,  //Optional, Pricing coin
    order_side        //Optional, Trade side, 1-buy, 2-sell
}

Return Results: 
{
    "result":{
        "count":1,              //Total trade records
        "page":1,               //Current Page
        "items":[               //Trade Record Details
            {
                "id":228,
                "createdAt": 1512756997000,
                "account_type":0,                           //Account type, 0-General Account
                "coin_symbol":"LTC",                        //Trading coin
                "currency_symbol":"BTC",                    //Pricing coin
                "order_side":2,                             //Trade side, 1-buy, 2-sell
                "order_type":2,                             //Order type, 2-limit price order
                "price":"0.00886500",                       //Traded Price
                "amount":"1.00000000",                      //Traded Amount
                "money":"0.00886500",                       //Traded value (displayed in pricing coin )
                "fee":0                                     //Trading Fee
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```