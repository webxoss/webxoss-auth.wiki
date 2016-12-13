# Doc

## Web API

* API命名规范： `https://auth.webxoss.com/{VERSION_NUMBER}/{SERVICE}/{ACTION}`
    * `VERSION_NUMBER` 版本号，例：`v1`
    * `SERVICE` 服务名称，例：`accounts`
    * `ACTION` 请求的方法，例：`login`
    * API示例：`https://auth.webxoss.com/v1/accounts/login`

### 账户类API

#### 1. 跳转到的登陆界面

`https://auth.webxoss.com/v1/token/login`

方法：REDIRECT

参数：

* `platform`: 请求的第三方登陆平台；
    * 例如：`TW` | `WB` | `FB` | ...
* `status`: 一段附加的字符串，在最终的回调时将会把这一段内容传递回来（用于做盗链的校验）；

#### 2. 回调的地址

`https://webxoss.com/callback` (?)

在登陆结束后，将要返回到的webxoss页面

方法：REDIRECT

回调附加参数：

* `token`: 登陆后的token内容
* `access_time`: 该token的有效期 // 有效时间以秒为单位计算

例：在登陆完毕了之后，将会帮用户回调至`https://webxoss.com/callback?token=abcdefg&access_time=7200`

#### 3. 更新Token时间

`https://auth.webxoss.com/v1/token/refresh`

注：更新Token后旧的Token将会无法使用。

方法：GET

参数：

* `token`: 需要刷新的Token；

返回：

```
{
    token: 'abcdefg',
    access_time: '7200'
}
```

### 信息类API

#### 1. 获取用户的配置情报

`https://auth.webxoss.com/v1/userinfo/configs`

#### 2. 获取用户的卡组内容

`https://auth.webxoss.com/v1/userinfo/decks`

#### 3. 获取用户保存的录像（预定中）

`https://auth.webxoss.com/v1/userinfo/replays`
