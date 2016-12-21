## 速成入门
此教程的目的是在进入到如何使用驱动和MongoDB之前，提供关于Scala驱动和它的异步API的背景知识。  
> **注意：**
请查阅[安装指导](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Installation-Guide)来安装MongoDB Scala驱动。

### 观察者[Observable]API
Scala驱动的异步编程并不依赖第三方框架。为了达到这一点，Scala的API使用了观察者模式的自定义实现，它包括3个特质类[trait]：  
1. Observable  
2. Observer  
3. Subscription  

`Observable`是一个可能会有无数序列元素的提供者，它根据来自`Subscription`中的命令进行发布。  
调用`Observable.subscribe(Subscriber)`的响应，`Observer`方法中可能的调用序列通过如下协议进行传递：
```
onSubscribe onNext* (onError | onComplete)?
```
这意味着，`onSubscribe`总是被通知的，通过一个可能的`onNext`信号（就像通过`Subscription`请求那样）的无限数量通知的，通过一个`onError`信号通知的（如果发生错误），或在没有元素可用时，通过一个`onComplete`信号通知的——只要`Subscription`没有被取消。  
此实现的灵感来源于[ReactiveX](http://reactivex.io/)和[reactive streams](http://www.reactive-streams.org/)这两个库，此实现还提供了与它们之间的互操作性[interoperability]。更多信息请参阅[整合教程](http://mongodb.github.io/mongo-scala-driver/1.2/integrations/)。

### 从异步回调到可观察者[Observables]
MongoDB的Scala驱动基于回调驱动的MongoDB异步驱动。它的API是异步驱动API的镜像，所有方法都会触发一个网络IO，并返回一个[`Observable[T]`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.Observable)，`T`是操作的响应类型。规则中的例外是那些在异步驱动中通过返回返回`Void`值的方法。由于`Observable[Void]`永远也不会调用`onNext`，与其它`Observables`组合时就会停止，因此在这些情况下，我们要返回一个[`Observable[Completed]`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org/mongodb/scala/Completed.html)。

#### Observable
[`Observable`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.Observable)是一个包装了Java接口的特质类，它的实现对它进行了扩展使其能够支持流式API。这里有一个示例[`FindObservable`](http://mongodb.github.io/mongo-scala-driver/1.2/scaladoc/index.html#org.mongodb.scala.FindObservable)，可以通过`collection.find()`进行访问。

> **注意：**  
所有API中返回的`Observables`都是冷的[cold]（囧，不知道怎么翻），这意味着在被订阅[subscribed to]之前都没有I/O发生。这样就可以保证观察者[observer]在最开始就可以看到完整的序列。因此，仅仅是创建`Observable`是不会发生网络IO的，直到调用了`Subscriber.request()`，驱动去执行这个操作。  
`Observable`的每个`Subscription`都与一个单独的MongoDB操作相关，它的订阅者会收到它自己的结果集。

#### 后台压力
默认情况下，一旦订阅了`Observable`，`Observer`特质类就会请求所有的结果。要特别注意，确保`Observer`能够处理所有来自`Observable`的结果。`Observer.onSubscribe`的自定义实现可以保存`Subscription`，以使得当`Observer`有这样的能力时只是去请求数据而已。

### 速成教程中的Helpers
在速成教程中，我们使用了定义在`Helpers.scala`中的隐式helper。这些helper会获取并打印结果，尽管这是一个异步代码的场景，但我们在下一个代码执行之前进行了阻塞，为的就是要确保数据库的状态。`Helpers`对象提供了以下方法：  
- results()
在`Observable`完成并返回结果之前进行阻塞
- headResult()
在`Observable`的第一个结果返回之前进行阻塞
- printResults()
在`Observable`完成之前进行阻塞，并打印每个结果
- printHeadResult()
在`Observable`的第一个结果返回之前进行阻塞，并打印第一个结果


---
上一篇：[安装指导](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Installation-Guide)  
下一篇：[速成教程](https://github.com/wanghui0101/mongodb-scala-driver-reference/wiki/Document_Getting-Started_Quick-Tour)