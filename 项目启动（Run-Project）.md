# 项目启动（Run Project） 

## 启动客户端（npm run dev:client）

**启动文件**

|--`server/node-client.js`

**配置代理**

|--`server/webpack-dev-proxy.js`，代理请求

|--`server/proxy-config.js`，代理配置文件

配置代理后，可以将前端发送的指定请求代理到指定的服务器上，解决开发环境下的跨域问题

**WebPack 配置**

|--`webpack.config.js'`

*Webpack* 配置文件

|--`webpack/loaders.js`

*loader* 相关配置

|--`webpack/plugins.js`

*plugin* 相关配置

|--`webpack/postcss.js`

*postcss* 相关配置

## 启动服务器（npm run dev:server）

**启动文件**

|--`server/node-server-koa.js`

配置端口，加载koa相关配置

**koa 配置**

|--`server/koa/app-koa`

koa相关配置，配置路由及中间件等
