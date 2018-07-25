# Acquire Executed Order List

* Request description: Acquire executed order list, including datas in last 2 days.
* Request type: GET 
* Signature required: Yes
* Request Header:
  <br>
  authorization:"xxxx" (32-digit capital letters, see generating methos in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/finished](https://api.coinex.com/v1/order/finished)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes |access_id|
  | market | String | Yes | See <API invocation description·market> |
  | page | Integer | Yes | page, start from 1|
  | limit | Integer | Yes | Amount per page(1-100) |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |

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
  | status | String | not\_deal: unexecuted;<br>part\_deal: partly executed;<br>done: executed;<br>To guarantee server performance, all cancelled unexecuted orders will be deleted. |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;|

* Example:

```
# Request
GET https://api.coinex.com/v1/order/finished?access_id=EFF0C4057AA240F6AAE52634E07EC0DC&limit=10&market=BTCBCH&page=1&tonce=1513746038205

# Response
{
  "code": 0, 
  "data": {
    "count": 1,                   # current page rows
    "curr_page": 1,               # current page 
    "data": [                     # return in reverse of (executed) order time with latest order on top
      {
        "amount": "1.00",            # order amount
        "avg_price": "0.00",         # average executed price
        "create_time": 1494320533,   # order placing time
        "deal_amount": "0.001",      # executed amount
        "deal_fee": "130.3792",      # transaction fee
        "deal_money": "65189.6",     # executed value
        "finished_time": 1494320533, # order time
        "id": 32,                    # order no.
        "maker_fee_rate": "0",       # maker fee
        "market": "BTCBCH",          # market type
        "order_type": "limit",       # order type
        "price": "10.00",            # order pricd
        "status": "not_deal",        # order status
        "taker_fee_rate": "0.002",   # taker fee
        "type": "sell"               # buy/sell type
      }
    ], 
    "has_next": true,             # is there a next page
  }, 
  "message": "Ok"
}
```



