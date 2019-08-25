# Java 7 齊步走
小弟踏入業界的起跑點是1.6, 之前的演進只能請大家拜讀Google大神的介紹。

再這邊我們會從1.7開始講一些有感的演進，詳細的的我還是會放上Oracle官方和OpenJDK的連結

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/jdk7-relnotes-418459.html)[OpenJDK官網](https://openjdk.java.net/projects/jdk7/features/)

以下是本人節錄的重點。

https://www.oschina.net/news/20119/new-features-of-java-7

### 新增 Transfer Queue Interface, 實作類為 LinkedTransferQueue
可視為 BlockingQueue 的特規版 ...

### Garbage-First Collector (G1 GC) 熱身完畢
是一个服务器端的垃圾收集器用于替换 Concurrent Mark-Sweep Collector (CMS) ...

### ForkJoinPool

### ThreadLocalRandom

### Phaser

### 二进制数字表达方式

### 使用下划线对数字进行分隔表达，例如 1_322_222

### switch 语句支持字符串变量

### 泛型实例创建的类型推断

### try-with-resources 语句

### 同时捕获多个异常处理

# Java 8 3+1神器
重要的一個里程碑，目前一堆人的生產環境應該都卡在這裡，原因大概與Java 9的大變動、與 Google 的官司、Oracle 決定推行收費政策脫不了干係。

但之所以讓人願意採用，也是因為一路版本升上來這算是達到一個空前絕後的好，論速度、穩定度、支援度等等表現都非常不錯。

我覺得從 Java 8 開始就開始大幅借鏡並移植其他語言有的特性，讓這顆大樹也冒出了不少新芽。 

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/8-whats-new-2157071.html)[OpenJDK官網](https://openjdk.java.net/projects/jdk8/features)

以下是本人節錄的重點。

### 1

# Java 9 模組化
為這個勇氣可嘉的作法致敬，但效果如何卻是後話。

長遠發展來看，模組化絕對是不可避的趨勢。

但變動太大的結果使得這次的升級不若java 6 -> 7 -> 8 一樣順暢。

框架跟函式庫跟不上，一堆人都卡在java 8 不升 9，哈哈。

不過 java 9 還是出了許多有意義的功能，讓我們接著看下去。

公告的新特性 [Oralce官網](https://docs.oracle.com/javase/9/whatsnew/toc.htm#JSNEW-GUID-C23AFD78-C777-460B-8ACE-58BE5EA681F6)[OpenJDK官網](https://openjdk.java.net/projects/jdk9/)

以下是本人節錄的重點。

### Java Platform Module System

### jshell: The Java Shell (Read-Eval-Print Loop)

### Multi-Release JAR Files

### New for Javadoc in JDK 9

### Make G1 the Default Garbage Collector

### Process API Updates

### JEP 193: Variable Handles

### JEP 254: Compact Strings

### JEP 264: Platform Logging API and Service

### JEP 266: More Concurrency Updates

### JEP 269: Convenience Factory Methods for Collections

### JEP 274: Enhanced Method Handles

### JEP 277: Enhanced Deprecation

### JEP 285: Spin-Wait Hints

### New for Nashorn in JDK 9

### New for Client Technologies in JDK 9

https://www.javatpoint.com/java-9-features
https://yifeng.studio/2017/03/12/translation-java-9-features-with-examples/
https://www.geeksforgeeks.org/java-9-features-with-examples/
http://www.runoob.com/java/java9-new-features.html
https://www.pluralsight.com/blog/software-development/java-9-new-features
https://www.baeldung.com/new-java-9