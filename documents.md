# 接口文档
## 用户部分
- [登录](#login)
- [退出](#logout)
- [获取当前用户](#current-user)
- [修改密码](#change-password)

<a name="login"></a>
#### 登录 ####

- url  
**/common/auth/login**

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
        "username": "宋家宇",
        "hospitalID": 1,
        "avatar": "http://7xp8w2.com1.z0.glb.clouddn.com/2a8e4f24-45cc-4ddf-86c3-0b3dfd4afcab",
        "roleID": 1,
        "roleName": "测试",
        "loginTime": 1508813164,
        "perms": [
            "inquiry-reply",
            "change-password"
        ]
    },
    "errcode": 0,
    "errmsg": "success"
}
```

<a name="logout"></a>
#### 退出 ####

- url  
**/common/auth/logout**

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
**/common/auth/user/get**

- method  
**get**

- param  


- response

```json
{
    "data": {
        "id": 299,
        "username": "宋家宇",
        "avatar": "http://7xp8w2.com1.z0.glb.clouddn.com/2a8e4f24-45cc-4ddf-86c3-0b3dfd4afcab",
        "roleID": 1,
        "roleName": "测试",
        "loginTime": 1508813563,
        "perms": [
            "inquiry-reply",
            "change-password"
        ]
    },
    "errcode": 0,
    "errmsg": "success"
}
```

<a name="change-password"></a>
#### 修改密码 ####

- url  
**/common/auth/user/changepassword**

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