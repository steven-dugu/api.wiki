# Acquire Unexecuted Order List

* Request description: Acquire Unexecuted Order List. 
* Request type: GET 
* Signature required: Yes
* Request Header:
  <br>
  authorization:"xxxx" (32-digit capital letters, see generating methos in \<API invocation instruction\>)
* Request Url:[https://api.coinex.com/v1/order/pending](https://api.coinex.com/v1/order/pending)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | market | String | Yes | See <API invocation description·market> |
  | page | Interger | Yes | Page, start from 1|
  | limit | Interger | Yes | Amount per page(1-100) |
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
  | status | String | not\_deal: unexecuted;<br>part\_deal: partly executed;<br>done: executed;<br>To guarantee server performance, all cancelled unexecuted orders will be deleted. |
  | taker\_fee\_rate | String | taker fee |
  | type | String | sell: sell order;<br>buy: buy order;| 

* Example:

```
# Request
GET https://api.coinex.com/v1/order/pending?page=1&limit=1&market=BTCBCH&access_id=BFFA64957AA240F6BBEA26F4E07EC0D9&tonce=1513746038205

# Response
{
  "code": 0,
  "data": {
    "count": 1,                   # current page rows
    "curr_page": 1,               # current page
    "data": [                     # return in reverse of order time with latest order on top
      {
        "amount": "1.00",         # order count 
        "avg_price": "0.00",      # average order price
        "create_time": 1494320533,# order placing time
        "deal_amount": "0.001",   # executed amount
        "deal_fee": "130.3792",   # transaction fee
        "deal_money": "65189.6",  # executed value
        "id": 32,                 # order no.
        "left": 32,               # unexecuted amount
        "maker_fee_rate": "0",    # maker fee
        "market": "BTCBCH",       # market type
        "order_type": "limit",    # order type
        "price": "10.00",         # order price
        "status": "not_deal",     # order status
        "taker_fee_rate": "0.002",# taker fee
        "type": "sell"            # buy/sell type
      }
    ],
    "has_next": true              # Is there a next page
  },
  "message": "Ok"
}
```


