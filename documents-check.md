## 校验
- [图形验证码](#image-auth)
- [检验用户名是否存在](#validate-username)

<a name="image-auth"></a>
#### 图形验证码 ####

- url  
**/api/check/image-auth**

- method  
**post**

- param  

| 字段 | 类型 | 是否必传 | 说明 |
| --- | --- | --- | --- |
| type | int | 是 | 1：代表主界面 |

- response  
Content-Type: image/png

<a name="validate-username"></a>
#### 检验用户名是否存在 ####

- url  
**/api/check/username**

- method  
**post**

- param  

| 字段 | 类型 | 是否必传 | 说明 |
| --- | --- | --- | --- |
| username | string | 是 | 用户名 |
- response

```json
{
    "data": true,
    "errcode": 0,
    "errmsg": "success"
}
```