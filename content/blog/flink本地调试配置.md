{
  "title": "flink本地调试配置",
  "date": "2022-02-12T14:59:18+08:00",
  "slug": "flink本地调试配置",
  "url": "/2022/02/12/flink本地调试配置/",
  "tags": [
    "java",
    "flink"
  ],
  "categories": [
    "flink"
  ],
  "description": "",
  "aliases": [
    "/flink/202302121459/"
  ]
}


Flink本地调试配置
<!-- more -->

### 1.本地调试配置webUI

```xml
<!-- pom文件添加webUI依赖 -->
<dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-runtime-web_${scala.binary.version}</artifactId>
    <version>${flink.version}</version>
    <scope>provided</scope>
</dependency>
```

```java
// 创建flink上下文的时候需要选择创建带有webUI的上下文对象
Configuration configuration = new Configuration();
// 设置webUI的端口号，默认为8081端口
configuration.setInteger("rest.port", 9999);
StreamExecutionEnvironment env = StreamExecutionEnvironment.createLocalEnvironmentWithWebUI(configuration);
```
