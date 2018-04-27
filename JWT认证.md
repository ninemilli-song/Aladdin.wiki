# 添加jwt

## 用户登陆

路径：`/auth/login`

文件：`server/koa/routes/auth.js`

* 验证用户名、密码

使用用户名、密码进行登陆操作

文件位置：`server/koa/lib/auth-password.js`

* JWT 认证签名

1. 设置有效期、面向的用户、jwt签发者
2. 使用secret进行认证
3. 将认证后得到的jwt token写到客户端cookie中，以便请求验证
4. 将认证的用户id写入到客户端cookie中，以便请求验证
5. *依赖库:* [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)

* JWT 验证拦截

1. 设置验证的secret、jwt签发者、jwt token所在的cookie名
2. 自定义验证（isRevoked）：用于验证jwt token认证的用户是否合法，即cookie中的用户id与jwt token中认证的用户id是否一致
3. 过滤掉登陆请求，登陆不需要认证，使用`unless()`
4. 依赖库：[koa-jwt](https://github.com/koajs/jwt)