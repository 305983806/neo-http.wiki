本教程将引导利用 Srping Boot 和 neo-http-server 创建 “Hello World” Restful Web 服务。

### 步骤1
通过 Gradle 构建引入 neo-http-server，当前版本为`0.1.1`
```groovy
dependencies {
    compile ("com.neo:neo-http-server:0.1.1")
}
```
服务端主要用到 neo-http-server 的 `HttpFilter`、`SignatureHttpFilter`和`RestExceptionHandler`。    
- **HttpFilter**：主要提供了一套请求与响应规范，包括提供`RequestId`的生成；
- **SignatureHttpFilter**：派生自`HttpFilter`，在其基础上，增加了请求签名机制；
- **RestExceptionHandler**：处理请求时可能抛出的异常的处理，处理结果都是封装成一个ResponseEntity对象。通过ResponseEntity我们可以指定需要响应的状态码、header和body等信息。并且确保不会将内部未经处理的非结构化的异常信息响应给前端。

### 步骤2
以下通过 Spring Boot 例子注入`HttpFilter`，同理可注入`SignatureHttpFilter`。
```java
@Configuration
public class DefaultConfig {
    @Bean
    public HttpFilter httpFilter() {
        return new HttpFilter();
    }
}
```

### 步骤3
将 `RestExceptionHandler` 和 `HttpFilter` 加入自动扫描，此处我们将整个包加入自动扫描，您也可以按需扫描。
```java
@SpringBootApplication(scanBasePackages = {"com.neo.*"})
public class Server {
    public static void main(String[] args) {
        SpringApplication.run(Server.class, args);
    }
}
```

### 返回结果
调用 API 服务后返回数据采用统一格式，返回的HTTP状态码为2xx，代表调用成功；返回 4xx 或5xx的HTTP状态码代表调用失败。调用成功返回的数据格式为JSON。本文档中的返回示例为了便于用户查看，做了格式化处理，实际返回结果是没有进行换行、缩进等处理的。

#### 返回成功
JSON返回结果包括请求是否成功信息和具体的业务数据。示例如下：
```json
Request URL: http://localhost:8080/courses?name=%E7%8E%8B%E5%BC%A0%E4%B8%89
Request Method: GET
Status Code: 200 

{
    "requestId": "ceb06ae9ed774f4fafb5f10d1244a529",
    "code": "0",
    "message": "OK",
    "result": {
        "courses": [
            {
                "name": "语文",
                "id": 1
            }
        ]
    }
}
```

#### 错误结果
调用接口出错后，将不会返回结果数据，具体的错误信息请参考 [错误响应](https://github.com/305983806/neo-http/wiki/%E9%94%99%E8%AF%AF%E5%93%8D%E5%BA%94)。    
错误结果分为业务错误与系统错误，当调用出现业务错误时，HTTP 请求返回一个 2xx状态码；当调用出错时，HTTP 请求返回一个 4xx 或 5xx 的 HTTP 状态码。返回的消息体中是具体的错误代码及错误信息。另外还包含一个全局唯一的请求ID：RequestId。在调用方找不到错误原因，可以联系服务端技术人员，并提供该 RequestId，以便快速解决问题。

##### 业务错误
```json
Request URL: http://localhost:8080/courses?name=%E7%8E%8B%E4%BA%94
Request Method: GET
Status Code: 200 

{
    "requestId": "7ae7c602c87242deb78d5ad6839d167e",
    "code": "hello.1001",
    "message": "该学生还未注册任何课程。"
}
```

##### 系统错误
```json
Request URL: http://localhost:8080/courses
Request Method: GET
Status Code: 400 

{
    "requestId": "58fa6e9ddc3d443baa3524fddd4fb226",
    "code": "sys.MissingParameter",
    "message": "必填参数没有填，请检查调用时是否填写了此参数，并重试请求。 : name"
}
```