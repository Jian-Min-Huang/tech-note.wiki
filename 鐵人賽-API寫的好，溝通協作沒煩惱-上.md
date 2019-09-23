### 前言
簡單來說，今天來講寫 API 這件事。

時至今日大家對於開 API 總會直接聯想到 HTTP 接口，酷炫一點的想到 gRPC，但其實古早時代並不是只有這兩個選項。實在是因為前後端這幾年的快速演進及微服務的興起才讓他推上這波高峰。

那古早時代到底是怎麼寫 API 的咧，其實不一定多古早，只是情境可能不一定每個人遇的到，這邊講一講我遇過的好了。

一個當然是函式庫的方式 .jar 檔給別人引入，通常什麼核心函式庫很長這樣做。另外像是開源的函式庫也是這樣，這還有延伸問題是函式庫相依，不過這我們今天不討論。

另外還有一個 RMI (Remote Method Invoke)，遠程方法調用，聽起來就很白話。就是幫你的 local method 加上網路層可以遠端呼叫，算是 Java 實作 RPC (Remote Process Call) 的一個方法。

進階的像是 Akka 那種 message 當 method invoke 的風格，或是 socket 接收命令的這種作法，今天都不再我們的討論範圍 (那你講那麼多屁話是想被毆飛嗎)

哈哈，開頭讓我廢話一下嘛，我們今天要講的主題而是主流為主，就是 HTTP 啦 (還是有人想聽其他的協定，我不信 XD)

### HTTP (HyperText Transfer Protocol)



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