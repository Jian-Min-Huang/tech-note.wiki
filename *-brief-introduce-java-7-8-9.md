### Java 7 齊步走
敝人踏入業界的起跑點是Java 6, 之前的演進只能請大家拜讀Google大神的介紹。

在這邊我會從Java 7開始講一些有感的語法或是功能演進，詳細的我還是會放上Oracle官方和OpenJDK的連結。

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/jdk7-relnotes-418459.html)[OpenJDK官網](https://openjdk.java.net/projects/jdk7/features/)

以下是本人節錄的重點。

https://www.oschina.net/news/20119/new-features-of-java-7

* 新增 Transfer Queue Interface, 實作類為 LinkedTransferQueue
> 可視為 BlockingQueue 的特規版

* Garbage-First Collector (G1 GC) 熱身完畢
> 準備來把 Concurrent Mark-Sweep Collector (CMS) 換掉

* ForkJoinPool，很難一言以蔽之他的精神與博大，但無疑又為Concurrent注入了新血
> https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ForkJoinPool.html

* ThreadLocalRandom，多執行緒下的亂數產生問題
> https://docs.oracle.com/javase/tutorial/essential/concurrency/threadlocalrandom.html

* Phaser (可一起參見CyclicBarrier、CountDownLatch，功能上有點像)
> https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Phaser.html

* 二進制數字表達方式，例如 0b101
> https://docs.oracle.com/javase/7/docs/technotes/guides/language/binary-literals.html

* 使用底線對數字進行分隔表達，例如 1_322_222
> https://docs.oracle.com/javase/7/docs/technotes/guides/language/underscores-literals.html

* switch 可以使用 String
```
public String getTypeOfDayWithSwitchStatement(String dayOfWeekArg) {
     String typeOfDay;
     switch (dayOfWeekArg) {
         case "Monday":
             typeOfDay = "Start of work week";
             break;
         case "Tuesday":
         case "Wednesday":
         case "Thursday":
             typeOfDay = "Midweek";
             break;
         case "Friday":
             typeOfDay = "End of work week";
             break;
         case "Saturday":
         case "Sunday":
             typeOfDay = "Weekend";
             break;
         default:
             throw new IllegalArgumentException("Invalid day of the week: " + dayOfWeekArg);
     }
     return typeOfDay;
}
```

* 泛型實例創建的型別推斷
```
before: List<String> list = new ArrayList<String>(); 
after : List<String> list = new ArrayList<>();
```

* try-with-resources 語法，有實作Closeable的放在try裡頭就不用放在finally關了
```
try (Statement stmt = con.createStatement()) {
    // some logic here
} catch (SQLException ex) {
    logger.log(ex);
}
```

* 同時捕捉多個Exception
```
try {
    // some logic here
} catch (IOException | SQLException ex) {
    logger.log(ex);
}
```

### Java 8 3+1神器
重要的一個里程碑，目前很多人的生產環境都卡在這裡。

原因大概與Java 9的大變動和Oracle決定推行收費政策有一點關係。

但之所以讓人願意採用，也是因為一路版本升上來到這裡算是一個空前絕後的好。

論速度、穩定度、支援度表現都非常不錯。

而從Java 8開始就大幅借鏡並移植其他語言有的特性，讓這顆老樹也冒出了不少新芽。 

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/8-whats-new-2157071.html)[OpenJDK官網](https://openjdk.java.net/projects/jdk8/features)

以下是本人節錄的重點。

* aaa
> ddd

### Java 9 模組化
為模組化這個勇氣可嘉的作法致敬，但效果如何卻是後話。

長遠發展來看，模組化絕對是不可避的趨勢。

但變動太大的結果使得這次的升級不若Java 6 -> 7 -> 8 一樣順暢。

框架跟函式庫跟不上，一堆人都卡在Java 8不升9，哈哈。

不過Java 9還是出了許多有意義的功能，讓我們接著看下去。

公告的新特性 [Oralce官網](https://docs.oracle.com/javase/9/whatsnew/toc.htm#JSNEW-GUID-C23AFD78-C777-460B-8ACE-58BE5EA681F6)[OpenJDK官網](https://openjdk.java.net/projects/jdk9/)

以下是本人節錄的重點。

* Java Platform Module System (Jigsaw Project)
```
https://openjdk.java.net/projects/jigsaw/quick-start

基本上就是把jre拆了改一改，引用你會用到的部分就好。

但這聽起來就很狂野，難度跟影響是可想而知的。
```

* JShell: The Java Shell (Read-Eval-Print Loop)
> Java 也有 REPL 了！Scala表示抗議你抄我。

### Multi-Release JAR Files

### New for Javadoc in JDK 9

* Make G1 the Default Garbage Collector
> G1 GC變成正宮囉，哈哈。

* A New HTTP Client (善哉善哉，終於不用繼續用開源框架的解決方案了)
```
HttpRequest request = HttpRequest.newBuilder()
  .uri(new URI("https://postman-echo.com/get"))
  .GET()
  .build();
 
HttpResponse<String> response = HttpClient.newHttpClient()
  .send(request, HttpResponse.BodyHandler.asString());
```

* Process API Updates
```
ProcessHandle self = ProcessHandle.current();
long PID = self.getPid();
ProcessHandle.Info procInfo = self.info();
  
Optional<String[]> args = procInfo.arguments();
Optional<String> cmd =  procInfo.commandLine();
Optional<Instant> startTime = procInfo.startInstant();
Optional<Duration> cpuUsage = procInfo.totalCpuDuration();
```

* Interface Private Method (到底想把Interface搞成怎樣才滿意，哈哈)
```
interface InterfaceWithPrivateMethods {
     
    private static String staticPrivate() {
        return "static private";
    }
     
    private String instancePrivate() {
        return "instance private";
    }
     
    default void check() {
        String result = staticPrivate();
        InterfaceWithPrivateMethods pvt = new InterfaceWithPrivateMethods() {
            // anonymous class
        };
        result = pvt.instancePrivate();
    }
}}
```

* Publish-Subscribe Framework (Reactive Streams 要來囉)
> The class java.util.concurrent.Flow provides interfaces that support the Reactive Streams publish-subscribe framework.

* Factory Methods for Collection (現在可以直接用一個 of 來生 Collection 囉)
```
List<String> list = List.of("Java","JavaFX","Spring","Hibernate","JSP");
Set<String> set = Set.of("Java","JavaFX","Spring","Hibernate","JSP");
Map<Integer,String> map = Map.of(101,"JavaFX",102,"Hibernate",103,"Spring MVC");
```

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


-----


> About Me
>
> Jian-Min Huang
>
> wide range skill set backend engineer
> 
> Research, Architecture, Coding, DB, Ops, Infra.
> 
> mainly write Java but also ❤️ Scala, Kotlin and Go
>
> http://github.jianminhuang.cc
> 
> http://linkedin.jianminhuang.cc
> 
> http://note.jianminhuang.cc
>
> yfr.huang@hotmail.com