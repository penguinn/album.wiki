## 用户部分
- [注册](#signin)
- [登录](#login)
- [退出](#logout)
- [获取当前用户](#current-user)
- [修改密码](#change-password)

<a name="signin"></a>
#### 注册 ####

- url  
**/api/user/sign-in**

- method  
**post**

- param  

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| username | string | 用户名 |
| password | string | 密码 |

- response

```json
{
    "data": {
        "id": 299,
        "username": "姓名",
        "hospitalID": 1,
        "avatar": "http://www.baidu.com",
        "roleID": 1,
        "roleName": "测试",
        "loginTime": 1508813164,
    },
    "errcode": 0,
    "errmsg": "success"
}
```

<a name="login"></a>
#### 登录 ####

- url  
**/api/user/login**

- method  
**post**

- param  

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| username | string | 用户名 |
| password | string | 密码 |

- response

```json
{
    "data": {
        "id": 299,
        "username": "姓名",
        "hospitalID": 1,
        "avatar": "http://www.baidu.com",
        "roleID": 1,
        "roleName": "测试",
        "loginTime": 1508813164,
    },
    "errcode": 0,
    "errmsg": "success"
}
```

<a name="logout"></a>
#### 退出 ####

- url  
**/api/user/logout**

- method  
**post**

- param  

- response

```json
{
    "data": true,
    "errmsg": "success",
    "errcode": 0
}
```

<a name="current-user"></a>
#### 获取当前用户 ####

- url  
**/api/user/current-user**

- method  
**get**

- param  


- response

```json
{
    "data": {
        "id": 299,
        "username": "姓名",
        "avatar": "http://www.baidu.com",
        "roleID": 1,
        "roleName": "测试",
        "loginTime": 1508813563,
    },
    "errcode": 0,
    "errmsg": "success"
}
```

<a name="change-password"></a>
#### 修改密码 ####

- url  
**/api/user/change-password**

- method  
**post**

- param  

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| password | string | 密码 |
| newPassword | string | 新密码 |

- response

```json
{
    "data": true,
    "errmsg": "success",
    "errcode": 0
}
```