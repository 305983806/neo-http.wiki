# 构建标准化 RESTful Web 服务
本教程将引导利用 Srping Boot 和 neo-http-server 创建 “Hello World” Restful Web 服务。

## 构建目标
在这里，你将会构建一个接受 HTTP GET 请求的服务，服务请求资源如下：
```url
http://localhost:8080/courses
```
并返回一个 `JSON` 格式的 Courses 数组：
```json
{"courses":[{"id":1,"name":"语文"}]}
```