# Cancel Order

* Request description: Cancel unexecuted order. 
* Request type: DELETE
* Signature required: Yes
* Request Header:
  authorization:"xxxx" (32-digit capital letters, see generating methos in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/pending](https://api.coinex.com/v1/order/pending?id=123&market=BTCBCH&tonce=1513746038205&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9
)
* Request parameter: 
  
  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | id | Integer | Yes | Unexecuted order No |
  | market | String | Yes | See <API invocation description·market> |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds since Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | amount | String | order count |
  | avg\_price | String | average price |
  | create\_time | Interger | time when placing order |
  | deal\_amount | String | count |
  | deal\_fee | String | transaction fee |
  | deal\_money | String | executed value |
  | finished\_time | Interger | complete time |
  | id | Interger | Order No. |
  | maker\_fee\_rate | String | maker fee |
  | market | String | See <API invocation description·market>|
  | order\_type | String | limit:limit order;<br>market:market order;|
  | price | String | order price |
  | status | String | cancel: unexecuted;<br>part\_deal: partly executed;<br>done: executed; |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;|

* Example:

```
# Request
DELETE https://api.coinex.com/v1/order/pending?id=123&market=BTCBCH&tonce=1513746038205&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9

# Response
{
  "code": 0,
  "data": {
    "amount": "56.5",              # order count       
    "avg_price": "11641.3",        # average order price
    "create_time": 1496798479,     # order placing time
    "deal_amount": "56.5",         # executed amount
    "deal_fee": "1315.4669122",    # transaction fee
    "deal_money": "657733.4561",   # executed value
    "id": 300032,                  # order no.
    "left": "0",                   # unexecuted amount
    "maker_fee_rate": "0.001",     # maker fee
    "market": "BTCBCH",            # market
    "order_type": "limit",         # order type: limit:limit order;market:market order;
    "price": "10",                 # order price
    "source_id": "123",            # user-defined no.
    "status": "done",              # order status: done:executed;part_deal:partly executed;not_deal:unexecuted;
    "taker_fee_rate": "0.002",     # taker fee
    "type": "sell"                 # order type: sell:sell;buy:buy; 
  },
  "message": "Ok"
}
```



