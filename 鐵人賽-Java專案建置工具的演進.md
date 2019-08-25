# 建置你的成果
現代專案幾乎都是以 Maven or Gradle 作為主要建置工具。

他們兩個能紅也各有其背景，今天我們一樣要從無工具一路講到現代工具。

COME ON ! LET'S GO !

### Manual with Bash
硬派的作法，現在習慣IDE的人應該極少人有這樣做過。

（謎之音：阿不是先裝個Eclipse就萬事ok了嗎，你這什麼老人作法！？哈哈。

用文字編輯器編輯.java檔案、用javac指令編譯、加入-cp來把相依函式庫放進classpath。

最後再用java指令跑起來，其實這些東西即使是現在都還是在做，只是IDE都幫你做掉了。

知識嘛，總是越多越多，我個人覺得懂了這些對學其他語言也有幫助。

其實大家都是這樣的，你把指令關鍵字換一下就變其他的語言了。

### Ant
Ant, 全名是Another Neat Tool。

官方的FAQ是這樣描述它的。

> Ant is a Java-based build tool. In theory, it is kind of like Make, without Make's wrinkles and with the full portability of pure Java code.

這就是一個java寫的build tool，有點像C的Make。

用一個build.xml來描述要執行的任務（編譯原始碼、建立jar檔、測試與生成報告、取得原始碼、其它擴充任務）。

在交給Ant Runtime來執行。

而因為可帶屬性參數與編寫邏輯，所以Ant可以做的事情自然也就很多了，可擴充性很高。

從任務這個角度看來其實在這時已經慢慢可以看到專案建置標準化這件事。

在那個時代這個算是很成功的工具，Maven未出時這個簡直是一統漿糊，直到現在還是有死忠粉絲。

但他的短版在兩個點，一個是擴充度真的太高，過度自由化就不容易統一流程。第二個是經典難解問題，函式庫相依性地獄。

相依性地獄是直到後來才依靠Ivy來處理掉這個問題。

### Maven
開門見山的說，它能紅就是解決了Ant的缺點。

### Gradle
你解決了他的缺點，我是來解決你的缺點，但是我解決了你的缺點代表你以前解決的缺點變成我的缺點。

好，不講解應該沒人知道我在說什麼哈哈。

會紅絕對不是靠Android跟Google。

### Other
Sbt,Go,Js,C#,C,Python

https://openhome.cc/Gossip/JUnit/Ant.html
http://www.codedata.com.tw/java/understanding-gradle-1-ant/