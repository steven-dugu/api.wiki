# Acquire Latest Transaction Data

* Request description: Acquire latest transaction data，return up to 1000
* Request type: GET
* Signature required: No
* Request Url:[https://api.coinex.com/v1/market/deals](https://api.coinex.com/v1/market/deals)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | market | String | Yes | See<API invocation description·market> |
  | last\_id | Interger | No | Transaction history id, send 0 to draw from the latest record.|

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | id | Interger | Transaction No |
  | date | Interger | Transaction time |
  | date\_ms | Interger | Transaction time\(ms\) |
  | amount | String | Transaction amount |
  | price | String | Transaction price |
  | type | String | buy;<br>sell;|

* Example: 

```
# Request
GET https://api.coinex.com/v1/market/deals?market=BTCBCH&last_id=2
# Response
{
  "code": 0,
  "data": [
    {
      "amount": "0.0001",       # Transaction amount 
      "date": 1494214689,       # Transaction time(s) 
      "date_ms": 1494214689067, # Transaction time(ms)
      "id": 5,                  # Transaction No
      "price": "10.00",       # Transaction price
      "type": "buy"             # Transaction type: buy, sell
    }
  ],
  "message": "Ok"
}
```



