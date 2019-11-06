本教程将引导利用 Srping Boot 和 neo-http-client 创建 web 请求客户端。

### 步骤1
通过 Gradle 构建引入 neo-http-client，当前版本为`0.1.1`
```groovy
dependencies {
    compile ("com.neo:neo-http-client:0.1.1")
}
```
客户端主要用到 neo-http-client 中 `HttpManager` 所提供了 `get`，`post`，`put`，`delete`四个方法，用于完成基本的 OLTP 操作。

### 步骤2
创建一个子类 `HelloHttpManager` 继承自 `AbstractHttpManager`，并
```java
public class HelloHttpManager extends AbstractHttpManager {

    // 声明各种服务接口
    private HelloService helloService = new HelloServiceImpl(this);

    public HelloHttpManager(String endPoint) {
        super(endPoint);
    }

    // 提供各服务接口的 get 方法
    public HelloService getHelloService() {
        return this.helloService;
    }

}
```

### 步骤3
创建业务接口实现类 `HelloServiceImpl`。
```java
public class HelloServiceImpl implements HelloService {

    private HttpManager httpManager;

    public HelloServiceImpl(HttpManager httpManager) {
        this.httpManager = httpManager;
    }

    @Override
    public Courses getCourses(String name) {
        String url = httpManager.getEndPoint() + "/courses?name=" + name;
        String res = httpManager.get(url);
        return Courses.fromJson(res);
    }

    @Override
    public void createCourses(Courses courses) {
        String url = httpManager.getEndPoint() + "/courses";
        httpManager.post(url, courses.toJson());
    }

    @Override
    public void updateCourse(Course course) {
        String url = httpManager.getEndPoint() + "/course";
        httpManager.put(url, course.toJson());
    }

    @Override
    public void deleteCourse(int id) {
        String url = httpManager.getEndPoint() + "/course?id=" + id;
        httpManager.delete(url);
    }

}
```

### 步骤4
注入 `HelloHttpManager`
```java
@Configuration
public class HelloConfig {
    @Bean
    public HelloHttpManager helloFactory() {
        HelloHttpManager manager = new HelloHttpManager("http://127.0.0.1:8080");
        return manager;
    }
}
```

### 步骤5
自动装配 `HelloHttpManager`，通过其获得 `HelloService`实例。
```java
    @Autowired
    private HelloHttpManager helloHttpManager;

    public Student getStudent() {
        // 业务逻辑...
        Courses courses = helloHttpManager.getHelloService().getCourses(name);
        // 业务逻辑...
    }
```