# Cancel Withdrawal

* Request description: Cancel withdrawal. 
* Request type: DELETE
* Signature required: Yes
* Request Header:  
  authorization:"xxxx"(32-digit capital letters, see generating method in \<API invocation instruction\>)

* Request Url:[https://api.coinex.com/v1/balance/coin/withdraw](https://api.coinex.com/v1/balance/coin/withdraw)

* Request parameter: 

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | access_id | String | Yes | access_id |
  | tonce | Integer | Yes | Tonce is a timestamp with a positive Interger that represents the number of milliseconds from Unix epoch to the current time. Error between tonce and server time can not exceed plus or minus 60s |
  | coin_withdraw_id | Integer | Yes | coin withdrawal id |

* Example: 

```
# Request
DELETE https://api.coinex.com/v1/balance/coin/withdraw?coin_withdraw_id=206&access_id=4DA36FFC61334695A66F8D29020EB589&tonce=1513746038205
# Response
{
    "code": 0,
    "data": {},
    "message": "Ok"
}
```



