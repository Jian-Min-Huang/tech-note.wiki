# Java 10 var來了
唐牛：抗議，他抄我！

司儀：有這種事嗎？

唐牛：我做什麼他做什麼。

司儀：不會吧？

唐牛：（扮鬼臉)

史提芬周：（也扮鬼臉）

唐牛：吶！你看見啦！

薛家燕：比賽就是這樣的！好像跑步游泳一樣，還不是你做什麼他就做什麼！有什麼好抗議的？抗議無效！

好啦，我絕不會說這個東西一眼看到以為是js，也不會說Scala跟Kotlin早就有了。

但反正沒關係，Java 10也有啦哈哈。

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/10-relnote-issues-4108729.html)[OpenJDK官網](https://openjdk.java.net/projects/jdk/10/)

以下是本人節錄的重點。

### Local-Variable Type Inference

### Garbage-Collector Interface

### Parallel Full GC for G1

### Thread-Local Handshakes

### Experimental Java-Based JIT Compiler

# Java 11 LTS after 8
Java 11又是一個重要里程碑，因為他是Java 8之後第一個LTS(延伸支援到2026/09)。

很有可能大家會跳過9、10直接上11，只是目前躊躇不前估計也是框架和工具的支援度不完全。

Spring宣布將在5.1版本後支援11，不過倒不是下面所有相依的框架都完美支援。

運氣不好應該還是要踩點小雷的，尤其那種annotation類的最恐怖，如果會影響生產力那還是在等一等。

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/11-relnote-issues-5012449.html#NewFeature)[OpenJDK官網](https://openjdk.java.net/projects/jdk/11/)。

以下是本人節錄的重點。

### HTTP Client (Standard)

### ZGC A Scalable Low-Latency Garbage Collector (Experimental) 

### Epsilon, A No-Op Garbage Collector 

### Local-Variable Syntax for Lambda Parameters

# Java 12 Pattern Match !?
目前最新的Java，整體功能來看，個人給的評價是持續進化的Java語言。

尤其是我最愛的Pattern Match他也終於從Scala和Kotlin抄來了哈哈。

Better late than never lol.

公告的新特性 [Oralce官網](https://www.oracle.com/technetwork/java/javase/12-relnote-issues-5211422.html#NewFeature)[OpenJDK官網](https://openjdk.java.net/projects/jdk/12/)

以下是本人節錄的重點。

### Switch Expressions

### Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)

### Microbenchmark Suite

### Abortable Mixed Collections for G1

### Promptly Return Unused Committed Memory from G1