# jdk 1.7 齊步走
小弟踏入業界的起跑點是jdk 1.6, 之前的演進只能請大家拜讀Google大神的介紹

* 1.8
# Java 8 三神器

## Lambda

[http://itarchitect.hk/2014/05/21/java-lambda-stream-教學-part-2/](http://itarchitect.hk/2014/05/21/java-lambda-stream-教學-part-2/)

## Streams

peek Intermediate vs. Terminal Operations [https://www.baeldung.com/java-streams-peek-api](https://www.baeldung.com/java-streams-peek-api) [https://openhome.cc/Gossip/Java/ParallelStream.html](https://openhome.cc/Gossip/Java/ParallelStream.html)

## Optional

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

## Date


* 1.9
* 1.10
* 1.11
* 1.12