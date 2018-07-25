# Place Market Order

* Request description:place market order. 
* Request type: POST 
* Signature required: Yes
* Request Header: 
  <br>
  authorization:"xxxx" (32-digit capital letters, see generating methods in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/market](https://api.coinex.com/v1/order/market)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | market | String | Yes | See <API invocation description·market> |
  | type | String | Yes | sell: Sell order;<br>buy:Buy order; |
  | amount | String | Yes | Order amount(sell:table number,buy:table amount)<br>when amount min. 0.001, accurate to 4 decimal places;<br>when amount min. 0.01, accurate to 2 decimal places |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | order count |
  | avg\_price | String | average price |
  | create\_time | Interger | time when placing order |
  | deal\_amount | String | count |
  | deal\_fee | String | transaction fee |
  | deal\_money | String | amount |
  | finished\_time | Interger | complete time |
  | id | Interger | Order No. |
  | maker\_fee\_rate | String | maker fee |
  | market | String | See <API invocation description·market>|
  | order\_type | String | limit:limit order;<br>market:market order;|
  | price | String | order price |
  | status | String | not\_deal: unexecuted;<br>part\_deal: partly executed;<br>done: executed; |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;|

* Example:

```
# Request
POST https://api.coinex.com/v1/order/market
# Request.Body
{
  "access_id":" BFFA64957AA240F6BBEA26F4E07EC0D9",
  "amount": "56.5",  # order count
  "type": "sell",    # order type
  "market":"BTCBCH",  # market type
  "tonce: 1513746038205,
  "source_id": "123" # user defines number and return
}
# Response
{
  "code": 0,
  "data": {
    "amount": "56.5",              # order count       
    "avg_price": "11641.3",        # average order price
    "create_time": 1496798479,     # order placing time 
    "deal_amount": "56.5",         # executed amount
    "deal_money": "657733.4561",   # executed value
    "id": 300032,                  # order no.
    "left": "0",                   # unexecuted amount
    "maker_fee_rate": "0.001",     # maker rate
    "market": "BTCBCH",            # market
    "order_type": "market",        # order type: limit: limit order;market: market order;
    "price": "7000",               # order price
    "source_id": "123",            # user-defined no.
    "status": "done",              # order status: done:executed;part_deal:partly executed;not_deal:unexecuted;
    "taker_fee_rate": "0.002",     # taker rate
    "type": "sell"                 # order type: sell: sell;buy: buy;
  },
  "message": "Ok"
}
```



