#API调用指令  

1.基于Https协议的所有请求都应将请求头信息Content-Type设置为：'application/json'。  

2.所有输入和输出数据均为JSON格式。  

3.访问根URL：https://api.5iquant.org  

4.个人信息API、交易API、资产API相关接口需要登录信息。登录信息数据放在HTTP请求的公共参数中，授权是签名结果字符串。市场API相关接口不需要获取登录信息。  

5.必须声明请求标头信息：Accept-Language:en（英文）或者zh（中文）  

6.访问市场API需携带公共的请求需携带公共的请求参数。详情请查阅公共参数API。  

7. **？请求提交频率：每个IP每秒20次（针对交易和帐户API）;市场API没有限制**  

## /oauth/token  

在登录时需登录[iquant](https://api.5iquant.org/或者https://ex.5iquant.org)并在**账户中获取access\_token  

>access\_token:标记API调用者的登录信息  


**注意:access\_token等同于您的登录信息。为了您的用户信息以及资产安全,我们会每隔12小时刷新一次。access\_token失效后需重新获取验证您的登录信息.  

##生成token的字符串  

请求参数应包含access \ _token，并且所有参数都需要签名。  

#### 1.按字母顺序对所有参数进行排序。  


例如。请求的相关参数如下：  

POST请求：
```
{
  client_id:api-client
  client_secret:api
  grant_type:password
  scope	read:write
  username:用户账号
  password:用户密码
}
```
得到：
```
{
  "access_token":"9f6c7ad2-b329-4840-acb7-e6e206ebb0ce",
  "token_type":"bearer",
  "scope":"read write"
}
```
