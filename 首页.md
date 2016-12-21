原文：https://docs.mongodb.com/ecosystem/drivers/scala/

# MongoDB的Scala驱动
本部分内容是对能够通过Scala连接MongoDB的可用工具的概览。若想跳过此部分去查看更多关于细节的讨论，请访问[MongoDB Scala驱动教学](http://mongodb.github.io/mongo-scala-driver/1.0/getting-started/?_ga=1.189201772.675619294.1482198526)。

## MongoDB Scala Driver
[MongoDB Scala Driver](http://github.com/mongodb/mongo-scala-driver)是官方支持的Scala连接MongoDB的驱动。它是一个现代的符合语言习惯的支持异步和非阻塞IO的驱动。

### 兼容性
#### MongoDB的兼容性
下面的表格列出了与特定的MongoDB版本对应的Mongo Scala驱动的推荐版本。  
第一列是驱动的版本号。  

Scala驱动 | MongoDB 2.4 | MongoDB 2.6 | MongoDB 3.0 | MongoDB 3.2 | MongoDB 3.4  
---|---|---|---|---|---
1.2 | √ | √ | √ | √ | √
1.1 | √ | √ | √ | √
1.0 | √ | √ | √

更多驱动版本，请查看[Mongo Scala驱动兼容性手册](https://docs.mongodb.com/ecosystem/drivers/driver-compatibility-reference/#reference-compatibility-mongodb-scala)。  
驱动并不支持老版本的MongoDB。

#### 语言兼容性
下面的兼容性表格列出了与特定的Scala版本对应的Mongo Scala驱动的推荐版本。  
第一列是驱动的版本号。  


Scala驱动 | Scala 2.11
---|---
1.0 | √

更多驱动版本，请查看[Mongo Scala驱动语言兼容性手册](https://docs.mongodb.com/ecosystem/drivers/driver-compatibility-reference/#reference-compatibility-language-scala)。  
驱动并不支持老版本的MongoDB。

## Casbah
[Casbah](http://github.com/mongodb/casbah)是Scala连接MongoDB的遗留版本。它在[Java驱动](https://docs.mongodb.com/ecosystem/drivers/java/)的基础上进行了包装[wrappers]和扩展[extensions]，这意味着它拥有对于MongoDB来说更Scala友好的[Scala-friendly]接口。它支持对常用的Scala类型（包括集合和正则表达式）的序列化和反序列化，DBObject的Scala集合版本和DBList，还有一个能够流式编程的查询语言（DSL，Domain Specific Language）。

### 兼容性
#### MongoDB的兼容性
下面的表格列出了与特定的MongoDB版本对应的Casbah的推荐版本。  
第一列是驱动的版本号。  

Casbah | MongoDB 2.4 | MongoDB 2.6 | MongoDB 3.0 | MongoDB 3.2
---|---|---|---|---
3.0 | √ | √ | √ |
2.8 | √ | √ | √ | 

更多驱动版本，请查看[Casbah兼容性手册](https://docs.mongodb.com/ecosystem/drivers/driver-compatibility-reference/#reference-compatibility-mongodb-casbah)。  
驱动并不支持老版本的MongoDB。

#### 语言兼容性
下面的兼容性表格列出了与特定的Scala版本对应的Casbah的推荐版本。  
第一列是驱动的版本号。  

Casbah | Scala 2.9.3  | Scala 2.10  | Scala 2.11
---|---|---|---
3.1 | | √ | √
3.0 | | √ | √
2.8 | √ | √ | √

更多驱动版本，请查看[Casbah语言兼容性手册](https://docs.mongodb.com/ecosystem/drivers/driver-compatibility-reference/#reference-compatibility-language-casbah)。  
驱动并不支持老版本的MongoDB。

## 社区贡献的驱动
省略..