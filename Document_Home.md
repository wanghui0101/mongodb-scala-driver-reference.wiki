原文：http://mongodb.github.io/mongo-scala-driver/1.2/

# MongoDB Scala驱动文档
欢迎来到MongoDB Scala驱动文档中心。

## 开始
[开始](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started)中的内容包括了安装步骤和快速起步和运行的简单教程。

> 注意：  
实现是在MongoDB异步驱动的基础上构建了，并对它的[API](http://mongodb.github.io/mongo-java-driver/)进行了镜像。
MongoDB Scala驱动提供了一个在MongoDB异步驱动的基础上构建的符合语言习惯的Scala API。  
通常情况下，你**只需要**在你的代码中使用`org.mongodb.scala`和`org.bson`命名空间。你不要从`com.mongodb`命名空间中导入，因为这些API都是Scala驱动中等价的类型别名或对象。高级配置中的主要异常可通过[MongoClientSettings](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoClientSettings$)中的builder来使用，MongoClientSettings只有高级用户才会使用到。