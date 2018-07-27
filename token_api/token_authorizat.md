＃获取登录信息access/_token

*请求地址：/oauth/token  

*请求类型：POST  

*请求参数： 

  |名字|类型|要求|描述|  

  | client_id|字符串|固定| api-client |  

  |client_secret|字符串|固定|api|  

  |grant_type|字符串|固定|password|  

  |scope|字符串|固定|read write|  

  |username|字符串|非固定|用户的账号信息(多为邮箱和手机号)|  

  | password |字符串|非固定|用户的密码(6-20位)|  

*返回值描述：

  |名字|类型|描述|  

  |access_token|字符串|请求获取到的用户登录信息Token|  

  |token_type|字符串|用户获取到的登录信息类型|  

  |scope| 字符串 |用户请求Token时携带的参数返回|  

*示例：

```
＃请求
POST https://api.5iquant.org/oauth/token
#Request.Body
{
  "client_id":"api-client"
  "client_secret":"api"
  "grant_type":"password"
  "scope	read":"write"
  "username":"用户账号"
  "password":"用户密码"
}
```
```
＃响应
{
  "access_token":"9f6c7ad2-b329-4840-acb7-e6e206ebb0ce",
    "token_type":"bearer",
    "scope":"read write"
}
```
