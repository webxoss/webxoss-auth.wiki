# Doc

## Web API

* API命名规范： `https://auth.webxoss.com/{SERVICE}/{ACTION}/{VERSION_NUMBER}`
    * `SERVICE` 服务名称，例：`accounts`
    * `ACTION` 请求的方法，例：`login`
    * `VERSION_NUMBER` 版本号，例：`v1`
    * API示例：`https://auth.webxoss.com/accounts/login/v1`

### 账户类API

#### 1. 跳转到的登陆界面

`https://auth.webxoss.com/accounts/login/v1`

方法：REDIRECT

参数：

* `status`: 一段附加的字符串，在最终的回调时将会把这一段内容传递回来（用于做盗链的校验）；

#### 2. 回调的地址

`https://webxoss.com/`

在登陆结束后，直接返回webxoss页面，并且在链接中附带登录的参数

方法：REDIRECT

回调附加参数：

* `token`: 登陆后的token内容
* `access_time`: 该token的有效期 // 有效时间以秒为单位计算
* `state`: 之前传入的状态内容，用于校验使用

例：在登陆完毕了之后，将会帮用户回调至`http://webxoss.com/?token=abcdefg&access_time=7200&state=webxoss`

#### 3. 更新Token时间

`https://auth.webxoss.com/accounts/refresh/v1`

注：更新Token后旧的Token将会无法使用。

方法：GET

参数：

* `token`: 需要刷新的Token；

返回：

```
{
    result: 0,
    data: {
        token: 'abcdefg',
        access_time: '7200'
    }
}
```

错误情况：

* `result=-1`, Wrong Token

### 信息类API

#### 1. 获取用户的配置情报

`https://auth.webxoss.com/v1/userinfo/configs`

#### 2. 获取用户的卡组内容

`https://auth.webxoss.com/v1/userinfo/decks`

#### 3. 获取用户保存的录像（预定中）

`https://auth.webxoss.com/v1/userinfo/replays`
