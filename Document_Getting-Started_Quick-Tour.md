原文：http://mongodb.github.io/mongo-scala-driver/1.2/getting-started/quick-tour/

## 速成
下面的代码片段来自`QuickTour.scala`示例代码，这些代码可以从[这里](https://github.com/mongodb/mongo-scala-driver/blob/master/examples/src/test/scala/tour/QuickTour.scala)找到。  
> **注意：**  
请查阅[安装指导](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Installation-Guide)来安装MongoDB Scala驱动。  
指导中的`Helper`在[`速成入门`](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour-Primer)中有叙述。

### 建立连接
下面的代码展示了多种使用`MongoClient`对象连接本地数据库`mydb`的方式：
```scala
// To directly connect to the default server localhost on port 27017
val mongoClient: MongoClient = MongoClient()

// Use a Connection String
val mongoClient: MongoClient = MongoClient("mongodb://localhost")

// or provide custom MongoClientSettings
val clusterSettings: ClusterSettings = ClusterSettings.builder().hosts(List(new ServerAddress("localhost")).asJava).build()
val settings: MongoClientSettings = MongoClientSettings.builder().clusterSettings(clusterSettings).build()
val mongoClient: MongoClient = MongoClient(settings)

val database: MongoDatabase = mongoClient.getDatabase("mydb")
```

现在，`database`对象与MongoDB服务器中特定的数据库建立了一个连接。

> **注意：**  
API只在需要进行操作并且需要网络IO时，才会返回[`Observable[T]`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.Observable)的实现。对于`getDatabase("mydb")`来说，是不需要网络IO的。`MongoDatabase`实例提供了与数据库之间的交互方法，但是数据库可能并不存在，如果数据库不存在，那么就会在插入数据的时候创建；例如，创建集合或插入文档的时候。

#### MongoClient
[`MongoClient`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoClient)实例实际上代表的是给定的MongoDB服务器的连接池，而你只需要一个`MongoClient`的实例就够了，甚至在多个并发异步操作时也是这样。  

> **重点：**  
> 典型地，对于一个数据库集群你只创建一个`MongoClient`实例，并且在你的应用中随处使用。当你创建多个实例时：
> - 所有资源的使用限制都会应用到每个`MongoClient`实例中（例如，最大连接数）
> - 为了销毁实例，要确保调用了`MongoClient.close()`来清理资源

### 获取集合
上面的获取集合操作，需要在[`getCollection(String collectionName)`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoDatabase@getCollection[TResult](collectionName:String)(implicite:org.mongodb.scala.Helpers.DefaultsTo[TResult,org.mongodb.scala.collection.immutable.Document],implicitct:scala.reflect.ClassTag[TResult]):org.mongodb.scala.MongoCollection[TResult])方法中指定集合的名字：  
下面的示例获取了`test`集合：
```scala
val collection: MongoCollection[Document] = database.getCollection("test");
```

### 插入一个文档
一旦你获得了集合对象，你就可以将文档插入到集合中。例如，下面的JSON文档，有一个`info`字段，它包含一个嵌入式的文档：
```json
{
   "name" : "MongoDB",
   "type" : "database",
   "count" : 1,
   "info" : {
               "x" : 203,
               "y" : 102
             }
}
```
使用Scala驱动创建这个文档，可以使用[`Document`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.collection.immutable.Document)类。你也可以使用这个类来创建一个嵌入式的文档。

> **警告：**  
Scala驱动提供两种文档类型 - 不可变的[`Document`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.collection.immutable.Document)和可变的[`Document`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.collection.mutable.Document)。  
如果使用的是不可变的文档，如果你要在将来获取`_id`值，那么你必须精确地添加一个`_id`值。  
如果插入时没有指定`_id`值，那么驱动会自动创建一个，并传给服务器，但是`_id`值不会传回给用户。

```scala
val doc: Document = Document("_id" -> 0, "name" -> "MongoDB", "type" -> "database",
                             "count" -> 1, "info" -> Document("x" -> 203, "y" -> 102))
```
将文档插入集合，要使用`insertOne()`方法。使用`results()`来进行阻塞，直到observer执行完成：
```scala
collection.insertOne(doc).results();
```

> **重点：**  
> 在API中，所有方法都返回一个`Observable`对象，这个对象是一个"冷"流，意思是在被订阅之前什么都不会发生。  
下面的代码什么都不会执行：
```scala
val observable: Observable<Completed> = collection.insertOne(doc)
```
> 只有当`Observable`被订阅，数据请求操作才会发生：
```scala
// Explictly subscribe:
observable.insertOne(doc).subscribe(new Observer[Completed] {

  override def onNext(result: Completed): Unit = println("Inserted")

  override def onError(e: Throwable): Unit = println("Failed")

  override def onComplete(): Unit = println("Completed")
})
```
> 一旦文档被插入完成，`onNext`方法就会被调用，然后打印出"Inserted"，接下来`onCompleted`方法会打印"Completed"。如果出现了错误，`onError`方法会打印`Failed`。

### 添加多个文档
添加多个文档，你可以使用`insertMany()`方法。  
下面的示例会添加多个这种形式的文档：
```scala
{ "i" : value }
```
循环创建文档
```scala
val documents = (1 to 100) map { i: Int => Document("i" -> i) }
```
将文档插入集合，需要将文档列表传给`insertMany()`方法。
```scala
val insertObservable = collection.insertMany(documents)
```
由于我们没有订阅，所以没有文档插入，我们将两个操作插入和统计一起执行。

### 统计集合中的文档
一旦我们插入了`documents`列表，集合中就有101个文档（循环里有100个，再加上第1个）。我们可以使用[`count()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoCollection@count():org.mongodb.scala.Observable[Long])方法来进行统计。  
我们将这两个操作通过[`for`](http://docs.scala-lang.org/tutorials/tour/sequence-comprehensions.html)连接在一起。下面的代码会先插入文档，然后统计文档的数量，并打印出结果：
```scala
val insertAndCount = for {
  insertResult <- insertObservable
  countResult <- collection.count()
} yield countResult

println(s"total # of documents after inserting 100 small ones (should be 101):  ${insertAndCount.headResult()}")
```

### 查询集合
使用[`find()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoCollection@find[C](filter:org.bson.conversions.Bson)(implicite:org.mongodb.scala.Helpers.DefaultsTo[C,org.mongodb.scala.collection.immutable.Document],implicitct:scala.reflect.ClassTag[C]):org.mongodb.scala.FindObservable[C])方法来查询集合。

#### 查询集合中的第1个文档
查询集合中的第1个文档，需要调用[`FindObservable`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.FindObservable)的[`first()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.FindObservable@first():org.mongodb.scala.Observable[TResult])方法。  
`collection.find().first()`返回第1个文档，如果没有找到文档，`Observable`便会完成。这对于这需要查询1个文档的查询来说是非常有用的，如果你只关心第1个文档。  
使用`printHeadResult()`时，我们对其进行阻塞，直到observer完成，然后打印第1个结果：
```scala
collection.find().first().printHeadResult()
```
示例会打印出下面的文档：
```scala
{ "_id" : 0, "name" : "MongoDB", "type" : "database", "count" : 1, "info" : { "x" : 203, "y" : 102 } }
```

> **注意：**  
> 文档`_id`是"0"，这是我们之前在插入时精确指定的。  
MongoDB将"_"和"$"开头的保留字段名供内部使用。

#### 查询集合中的所有文档
查询集合中的所有文档，需要使用`find()`方法。`find()`方法返回一个`FindObservable`示例，它提供了一个流式的接口来链式编程或控制查询结果。下面的代码查询出了集合中所有的文档，并将它们打印出来（101个文档）。使用`printResults()`方法，我们对其进行阻塞，直到observer完成，然后打印出每个结果：
```scala
collection.find().printResults()
```

### 使用查询过滤器查询单个文档
我们可以创建一个过滤器，并传给find()方法来获取一个集合中文档的子集。例如，如果我们想查找"i"字段为71的文档，应该像下面这样做：
```scala
import org.mongodb.scala.model.Filters._

collection.find(equal("i", 71)).first().printHeadResult()
```
最后打印出结果：
```scala
{ "_id" : { "$oid" : "5515836e58c7b4fbc756320b" }, "i" : 71 }
```

> **注意：**  
使用[`Filters`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/filters/)、[`Sorts`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/sorts/)、[`Projections`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/projections/)和[`Updates`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/updates/)帮助类可以简便的构建查询。

### 通过查询条件获取文档集合
我们可以使用查询来获取文档中的集合。例如，如果我们想获取所有`"i" > 50`的文档，可以这样写：
```scala
collection.find(gt("i", 50)).printResults()
```
会打印出所有`i > 50`的文档。  
也可以指定一个范围，比如说`50 < i <= 100`：
```java
collection.find(and(gt("i", 50), lte("i", 100))).printResults()
```

### 文档排序
我们也可以使用[`Sorts`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.model.Sorts$)帮助类来进行文档排序。我们可以向`FindObservable`的`sort()`方法上添加一个排序。下面，我们使用[`exists()`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.model.Filters$@exists(fieldName:String,exists:Boolean):org.bson.conversions.Bson)和[`descending("i")`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.model.Sorts$@descending(fieldNames:String*):org.bson.conversions.Bson)来进行文档排序。
```scala
collection.find(exists("i")).sort(descending("i")).first().printHeadResult()
```

### 字段投影
有时我们并不是需要文档中包含的所有数据。[`Projections`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.model.Projections$)可以用于构建查询操作中的投影参数并限制字段的返回。  
下面，我们会对集合进行排序，并排除`_id`字段，然后输出第一个匹配的文档：
```scala
collection.find().projection(excludeId()).first().printHeadResult()
```

### 聚合
有时，我们需要对MongoDB中存储的数据进行聚合。[`Aggreagets`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/)提供了每个聚合类型的构建器。  
下面，我们做一个简单的两步操作，这两步操作会计算`i * 10`的值。首先，我们通过[`Aggregates.filter`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/#filter)来查询所有`i > 0`的文档。然后，我们来调整文档的格式，使用[`Aggregates.project`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/#project)与[`$multiply`](http://docs.mongodb.org/manual/reference/operator/aggregation/multiply/)操作符一起来计算"`ITimes10`"的值：
```scala
collection.aggregate(Seq(filter(gt("i", 0)),
  project(Document("""{ITimes10: {$multiply: ["$i", 10]}}""")))
).printResults()
```
对于[`$group`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/#group)操作来说，使用[`Accumulators`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#com/mongodb/client/model/Accumulators)可以执行任何[`累加操作`](http://docs.mongodb.org/manual/reference/operator/aggregation/group/#accumulator-operator)。下面，我们通过[`Aggregates.group`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/#group)与[`Accumulators.sum`](http://mongodb.github.io/mongo-scala-driver/1.2/builders/aggregation/#group)来一起对`i`求和。
```scala
collection.aggregate(singletonList(group(null, sum("total", "$i")))).first(printDocument);
```

> **注意：**  
当前，还没有[聚合表达式](http://docs.mongodb.org/manual/meta/aggregation-quick-reference/#aggregation-expressions)的辅助类。使用[`Document.parse()`](http://mongodb.github.io/mongo-scala-driver/1.2/bson/extended-json/)可以从扩展的JSON中快速的构建聚合表达式。

### 更新文档
MongoDB支持几种[更新操作符](http://docs.mongodb.org/manual/reference/operator/update-field/)。我们可以使用[Updates](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.model.Updates$)来修改数据库中的文档。  
更新最多一个文档（如果没有匹配到也可能是0个），可以使用[`updateOne`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoCollection@updateOne(filter:org.bson.conversions.Bson,update:org.bson.conversions.Bson):org.mongodb.scala.Observable[org.mongodb.scala.result.UpdateResult])方法来指定过滤器和要更新的文档。这里我们更新过滤器匹配的第1个文档，要求是将`i`等于`10`的文档的`i`值设置为`110`：
```scala
collection.updateOne(equal("i", 10), set("i", 110)).printHeadResult("Update Result: ")
```
更新所有匹配的文档，可以使用`updateMany`方法。这里，我们把所有`i`小于`100`的文档的`i`都加`100`。
```scala
collection.updateMany(lt("i", 100), inc("i", 100)).printHeadResult("Update Result: ")
```
更新方法返回一个[`UpdateResult`](http://api.mongodb.org/java/3.4/?com/mongodb/client/result/UpdateResult.html)，它提供了关于操作的信息，包括更新的文档数。

### 删除文档
删除最多一个文档（如果没有匹配到也可能是0个），可以使用[`deleteOne`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.MongoCollection@deleteOne(filter:org.bson.conversions.Bson):org.mongodb.scala.Observable[org.mongodb.scala.result.DeleteResult])方法：
```scala
collection.deleteOne(equal("i", 110)).printHeadResult("Delete Result: ")
```
删除所有匹配的文档，可以使用`deleteMany`方法。这里，我们把所有`i`大于或等于`100`的文档删除：
```scala
collection.deleteMany(gte("i", 100)).printHeadResult("Delete Result: ")
```
更新方法返回一个[`DeleteResult`](http://api.mongodb.org/java/3.4/?com/mongodb/client/result/DeleteResult.html)，它提供了关于操作的信息，包括删除的文档数。

### 批量操作
这些命令允许执行批量的插入/更新/删除操作。有两种类型的批量操作：
1. 有序的批量操作  
按一定的顺序执行所有操作，在第1个写错误时会报告
2. 无序的批量操作  
顺序执行所有操作，报告所有错误  
无序的执行，并不保证执行的顺序  

让我们来看两个简单的示例，示例中使用了有序和无序操作：
```scala
val writes: List[WriteModel[_ <: Document]] = List(
      InsertOneModel(Document("_id" -> 4)),
      InsertOneModel(Document("_id"-> 5)),
      InsertOneModel(Document("_id" -> 6)),
      UpdateOneModel(Document("_id" -> 1), set("x", 2)),
      DeleteOneModel(Document("_id" -> 2)),
      ReplaceOneModel(Document("_id" -> 3), Document("_id" -> 3, "x" -> 4))
    )

// 1. Ordered bulk operation - order is guaranteed
collection.bulkWrite(writes).printHeadResult("Bulk write results: ")

// 2. Unordered bulk operation - no guarantee of order of operation
collection.bulkWrite(writes, BulkWriteOptions().ordered(false)).printHeadResult("Bulk write results (unordered): ")
```

> **重点：**  
在MongoDB 2.6版之前，并不推荐使用批量写操作，因为这是第1个支持批量写的版本。这个方法在2.6版之前依然可以工作，但执行的时候出现问题，每个写操作每次只能执行一条。

----
上一篇：[速成入门](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour-Primer)  
下一篇：[管理操作速成](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour-Admin)