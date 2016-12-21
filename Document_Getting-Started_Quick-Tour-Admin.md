原文：http://mongodb.github.io/mongo-scala-driver/1.2/getting-started/quick-tour-admin/

## 管理操作速成
这是Mongo驱动速成教程的第2部分。在速成教程中，我们看到了如何使用Mongo Scala驱动来执行基本的CRUD操作。这部分中，我们来看一些驱动中的管理类特性。  
下面的代码片段来自`QuickTourAdmin.scala`，代码可以在[这里](https://github.com/mongodb/mongo-scala-driver/blob/master/examples/src/test/scala/tour/QuickTourAdmin.scala)找到。
> **注意：**  
请查阅[安装指导](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Installation-Guide)来安装MongoDB Scala驱动。  
指导中的`Helper`在[`速成入门`](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour-Primer)中有叙述。

### 安装
我们先快速连接并穿件一个`mongoClient`，`datanase`和`collection`变量：
```scala
val mongoClient: MongoClient = MongoClient()
val database: MongoDatabase = mongoClient.getDatabase("mydb")
val collection: MongoCollection[Document] = database.getCollection("test")
```

> **注意：**  
调用`MongoClient`中的`getDatabase()`并不会创建一个数据库。仅当有写操作发生时才会创建。例如，创建索引或向之前不存在的集合中插入文档。

### 获取数据库列表
你提供通过`listDatabaseNames`方法来获取可用的数据库的列表。这里，我们使用`printResults`来打印数据库的名字：
```scala
mongoClient.listDatabaseNames().printResults()
```

### 删除数据库
你可以使用`MongoClient`实例通过名字来删除数据库。这里，我们会在完成之前进行阻塞：
```scala
mongoClient.getDatabase("databaseToBeDropped").drop().headResult()
```

### 创建集合
MongoDB中的集合会在插入文档时自动创建。使用[`createCollection`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoDatabase@createCollection(collectionName:String):org.mongodb.scala.Observable[org.mongodb.scala.Completed])方法，你也可以精确地创建一个集合，并自定义它的配置。例如，可以创建一个固定大小为1M大小的集合：
```scala
database.createCollection("cappedCollection",
  CreateCollectionOptions().capped(true).sizeInBytes(0x100000)
).printHeadResult("Collection Created! ")
```

### 获取集合列表
你可以获取数据库中集合的列表：
```scala
database.listCollectionNames().printResults("Collection Names: ")
```

### 删除集合
你可以通过`drop()`方法来删除集合：
```scala
collection.drop().headResult()
```

### 创建索引
MongoDB支持二级索引。创建一个索引，你只需要指定一个或几个字段的组合，每个字段都可以指定字段的排序方式。例如，`1`代表升序，`-1`代表降序。我们可以使用[`Indexes`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/indexes/)辅助类来创建索引：
```scala
collection.createIndex(ascending("i")).printResults("Created an index named: ")
```

### 获取集合的索引列表
使用[`listIndexes()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoCollection@listIndexes[C]()(implicite:org.mongodb.scala.Helpers.DefaultsTo[C,org.mongodb.scala.collection.immutable.Document],implicitct:scala.reflect.ClassTag[C]):org.mongodb.scala.ListIndexesObservable[C])方法来获取索引列表：
```scala
collection.listIndexes().printResults()
```
示例会打印出如下内容：
```scala
{ "v" : 1, "key" : { "_id" : 1 }, "name" : "_id_", "ns" : "mydb.test" }
{ "v" : 1, "key" : { "i" : 1 }, "name" : "i_1", "ns" : "mydb.test" }
```

### 文本索引
MongoDB也提供了文本索引来支持字符串内容的查找。文本索引可以包括任意值为字段或字符串数组的字段。可以使用`Indexes.text`来创建文本索引：  
下面的示例通过在索引文档中指定的字符串"text"创建了一个文本索引，然后插入一些示例文档。我们可以合并这两个操作：
```scala
val indexAndInsert = for {
  indexResults <- collection.createIndex(Document("content" -> "text"))
  insertResults <- collection.insertMany(List(
    Document("_id" -> 0, "content" -> "textual content"),
    Document("_id" -> 1, "content" -> "additional content"),
    Document("_id" -> 2, "content" -> "irrelevant content"))
  )
} yield insertResults

indexAndInsert.results()
```
从MongoDB 2.6版开始，文本索引现在被整合进了主查询语言，并默认启用：
```scala
// Find using the text index
collection.count(text("textual content -irrelevant")).printResults("Text search matches: ")

// Find using the $language operator
val textSearch: Bson = text("textual content -irrelevant", TextSearchOptions().language("english"))
collection.count(textSearch).printResults("Text search matches (english): ")

// Find the highest scoring match
collection.find(textSearch)
  .projection(metaTextScore("score"))
  .first()
  .printHeadResult("Highest scoring document: ")
```
打印：
```scala
Text search matches: 2
Text search matches (english): 2
Highest scoring document: { "_id" : 1, "content" : "additional content", "score" : 0.75 }
```
更多关于文本查询的信息，请查阅[文本索引](http://docs.mongodb.org/manual//core/index-text)和[$text查询操作符](http://docs.mongodb.org/manual//reference/operator/query/text)文档。

### 运行命令
不是所有命令都有其特定的辅助类，而你可以通过[`runCommand()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoDatabase@runCommand[TResult](command:org.bson.conversions.Bson)(implicite:org.mongodb.scala.Helpers.DefaultsTo[TResult,org.mongodb.scala.collection.immutable.Document],implicitct:scala.reflect.ClassTag[TResult]):org.mongodb.scala.Observable[TResult])方法来运行任何[命令](http://docs.mongodb.org/manual//reference/command)。这里，我们调用[`buildInfo`](http://mongodb.github.io/mongo-scala-driver/1.2/getting-started/quick-tour-admin/%7B%7B%20docsref%20%22reference/command/buildInfo%22%20%7D%7D)命令：
```scala
database.runCommand(Document("buildInfo" -> 1)).printHeadResult()
```

> **重点：**  
如果没有[`readPreference`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.package@ReadPreference=com.mongodb.ReadPreference)传给`runCommand`，那么命令会在主节点上执行。

---
上一篇：[速成](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour)