# Acquire K-Line Data

* Request description: Acquire k-line data for specified period, including latest 1000 datas
* Request type: GET
* Signature required: No
* Request Url:[https://api.coinex.com/v1/market/kline](https://api.coinex.com/v1/market/kline)
* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | market | String | Yes | See<API invocation description·market> |
  | limit | Integer | No | Less than or equal to 1000 |
  | type | String | Yes | 1min:1min;<br>3min:3min;<br>5min:5min;<br>15min:15min;<br>30min:30min;<br>1hour:1hour;<br>2hour:2hour;<br>4hour:4hour;<br>6hour:6hour;<br>12hour:12hour;<br>1day:1day;<br>3day:3day;<br>1week:1week; |

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | data\[0\]\[0\] | Interger | Time |
  | data\[0\]\[1\] | String | Opening price |
  | data\[0\]\[2\] | String | Closing price |
  | data\[0\]\[3\] | String | Highest price |
  | data\[0\]\[4\] | String | Lowest price |
  | data\[0\]\[5\] | String | Volume |
  | data\[0\]\[6\] | String | Amount |
  | data\[0\]\[7\] | String | Market |

* Example: 

```
# Request
GET https://api.coinex.com/v1/market/kline?market=btcbch&type=1min
# Response
{
  "code": 0,
  "data": [
    [
      1492358400, # Time
      "10.0",   # Opening
      "10.0",   # Closing
      "10.0",   # Highest
      "10.0",   # Lowest
      "10",     # Volume
      "100",    # amount
      "BCHUSDT", # market
    ]
  ],
  "message": "Ok"
}
```



