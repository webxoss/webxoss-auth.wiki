## Web API

* API命名规范： `https://auth.webxoss.com/{SERVICE}/{ACTION}/{VERSION_NUMBER}`
    * `SERVICE` 服务名称，例：`accounts`
    * `ACTION` 请求的方法，例：`login`
    * `VERSION_NUMBER` 版本号，例：`v1`
    * API示例：`https://auth.webxoss.com/accounts/login/v1`

### 账户类API

#### 1. 跳转到的登陆界面

`http://auth.webxoss.com/accounts/login/v1`

方法：REDIRECT

参数：

* `state`: 一段附加的字符串，在最终的回调时将会把这一段内容传递回来（用于做盗链的校验）；

#### 2. 回调的地址

`http://webxoss.com/`

在登陆结束后，直接返回webxoss页面，并且在链接中附带登录的参数

方法：REDIRECT

回调附加参数：

* `token`: 登陆后的token内容
* `access_time`: 该token的有效期 // 有效时间以秒为单位计算
* `state`: 之前传入的状态内容，用于校验使用

例：在登陆完毕了之后，将会帮用户回调至`http://webxoss.com/?token=abcdefg&access_time=7200&state=webxoss`

#### 3. 更新Token时间

`http://auth.webxoss.com/accounts/refresh/v1`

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

* `result = -1`, Wrong Token

### 信息类API

#### 1. 上传用户的配置信息

`http://auth.webxoss.com/userinfo/configs/v1`

方法：POST

参数：

* `token`: 用户的token
* `config`: 用户的配置信息，这里一定要保证是json的字符串

返回：

错误情况：

* `result = -1`, Wrong Token
* `result = -2`, Not Object, 配置信息不是json对象

#### 2. 获取用户的配置信息

`http://auth.webxoss.com/userinfo/configs/v1`

方法：GET

参数：

* `token`: 用户的token

返回：

```
{
    result: 0,
    data: {
    其中为传入保存着的设置内容
    }
}
```

错误情况：

* `result = -1`, Wrong Token

#### 3. 获取用户的卡组名称列表

`http://auth.webxoss.com/userinfo/decks/list/v1`

方法：GET

参数：

* `token`: 用户的token

返回：

```
{
    result: 0,
    data: [
        '真游月五',
        '小玉'
    ]
}
```

错误情况：

* `result = -1`, Wrong Token

#### 4. 获取用户的指定卡组的内容

`http://auth.webxoss.com/userinfo/decks/v1`

方法：GET

参数：

* `token`: 用户的token
* `name`: 查询卡组的名称

返回：

```
{
    result: 0,
    data: {
        name: "小玉卡组",
        content: {"format":"WEBXOSS Deck","version":"1","content":{"mainDeck":[1267,1269,1640,1268,1268,1639,1639,1639,1639,1271,1271,1271,1271,1481,1270,1270,1270,1270,1315,254,254,1273,1273,1273,1273,1317,1484,1484,1272,1272,1272,1272,1316,1325,1325,1325,1325,1186,1320,1503],"lrigDeck":[1263,1262,1261,1310,1259,1266,1668,1668,1311,1491]}}
    }
}
```

错误情况：

* `result = -1`, Wrong Token
* `result = -3`, Not Found, 没有找到该卡组名称

#### 5. 更新用户的指定卡组的内容

`http://auth.webxoss.com/userinfo/decks/v1`

方法：POST

参数：

* `token`: 用户的token
* `name`: 卡组的名称
* `content`(str): 卡组的内容，即“编辑卡组”中卡组的代码
    * 如 `{"format":"WEBXOSS Deck","version":"1","content":{"mainDeck":[1267,1269,1640,1268,1268,1639,1639,1639,1639,1271,1271,1271,1271,1481,1270,1270,1270,1270,1315,254,254,1273,1273,1273,1273,1317,1484,1484,1272,1272,1272,1272,1316,1325,1325,1325,1325,1186,1320,1503],"lrigDeck":[1263,1262,1261,1310,1259,1266,1668,1668,1311,1491]}}`

返回：

```
{
    result: 0,
}
```

错误情况：

* `result = -1`, Wrong Token
* `result = -2`, Not Object, 参数中不是字符串对象

#### x. 获取用户保存的录像（预定中）

`http://auth.webxoss.com/v1/userinfo/replays`
