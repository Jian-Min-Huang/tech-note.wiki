# Java 7 齊步走
https://www.oschina.net/news/20119/new-features-of-java-7

小弟踏入業界的起跑點是1.6, 之前的演進只能請大家拜讀Google大神的介紹。

再這邊我們會從1.7開始講一些有感的演進，詳細的的您還是需要去參造人家整理好的或是 [Oralce官網](https://www.oracle.com/technetwork/java/javase/jdk7-relnotes-418459.html)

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
Java 8 算是重要里程碑吧，目前一堆人的生產環境應該都卡在這裡，原因大概與Java 9的大變動、與 Google 的官司、Oracle 決定推行收費政策脫不了干係。

[Oralce官網](https://www.oracle.com/technetwork/java/javase/8-whats-new-2157071.html)

... 講古一下

### Lambda

[http://itarchitect.hk/2014/05/21/java-lambda-stream-教學-part-2/](http://itarchitect.hk/2014/05/21/java-lambda-stream-教學-part-2/)

### Streams

peek Intermediate vs. Terminal Operations [https://www.baeldung.com/java-streams-peek-api](https://www.baeldung.com/java-streams-peek-api) [https://openhome.cc/Gossip/Java/ParallelStream.html](https://openhome.cc/Gossip/Java/ParallelStream.html)

### Optional

* Consumer \(forEach\)

  ```java
  @FunctionalInterface
  public interface Consumer<T> {
    void accept(T t);
  }
  ```

* Function \(map\)

  ```java
  @FunctionalInterface
  public interface Function<T, R> {
    R apply(T t);
    ...
  }
  ```

* Predicate \(filter\)

  ```java
  @FunctionalInterface
  public interface Predicate<T> {
    boolean test(T t);
  }
  ```

* Supplier \(orElseGet\)

  ```java
  @FunctionalInterface
  public interface Supplier<T> {
    T get();
  }
  ```

### Date

# Java 9 模組化
為勇者致敬，但效果如何卻是後話。
... 講古

[Oralce官網](https://docs.oracle.com/javase/9/whatsnew/toc.htm#JSNEW-GUID-C23AFD78-C777-460B-8ACE-58BE5EA681F6)

# Java 10 var來了
... 講古

[Oralce官網](https://www.oracle.com/technetwork/java/javase/10-relnote-issues-4108729.html)

# Java 11 LTS after 8
... 講古

[Oralce官網](https://www.oracle.com/technetwork/java/javase/11-relnote-issues-5012449.html#NewFeature)

# Java 12 Pattern Match !?
... 講古

[Oralce官網](https://www.oracle.com/technetwork/java/javase/12-relnote-issues-5211422.html#NewFeature)