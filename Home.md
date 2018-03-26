# http://{env}.shishike.com/user-auth/oauth2/token

## 接口描述  
通过用户名密码获取授权令牌

## 接口地址
    HTTP请求方式: POST
    URI: /user-auth/oauth2/token
    返回数据格式: JSON

-------

## 参数说明
### 请求参数

| 字段名称　　| 类型 　 | 是否必须 | 字段描述 
| :-------- | :----- | :-- | :-------- 
| grantType | String | 否 | 授权类型，默认为密码模式(password)。 
| username  | String | 是 | 登录ERP的用户名 
| password  | String | 是 | 登录ERP的密码，需要对密码进行MD5加密，传值格式为：**md5(用户名 + ':' + 明文密码)**。产生出来的值为32位小写字符串

-------

### 响应参数
| 字段名称　   　| 类型 　 | 是否必须 | 字段描述 
| :----------- | :----- | :-- | :-------- 
| data.accessToken  | String | 是 | 授权令牌
| data.tokenType    | String | 否 | 令牌类型，默认为(bearer)
| data.expiresIn    | Integer| 否 | 令牌过期时间，单位秒<br/> (值仅供参考，在使用过程中会自动延长)
| data.refreshToken | String | 否 | 刷新授权令牌的令牌，暂不支持

-------

### 示例代码
请求

```
curl -X POST \
  http://deverp.shishike.com/user-auth/oauth2/token \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data;' \
  -F grantType=password \
  -F username=jiangchuan_cd \
  -F password=90603661b48333bb4bf1c51a007358a9
```

返回

```
{
    "msgId": "4455698ced1d47ebbb3b34b722c40bb7",
    "code": 0,
    "data": {
        "accessToken": "8089d36d1a378f40dfbd3ff2e1c6c379",
        "tokenType": "bearer",
        "expiresIn": 1800,
        "refreshToken": null
    },
    "msg": "成功[OK]",
    "msgContent": "[RESPONSE IS OK]",
    "utc": "20180306090312"
}

```