### 前言
簡單來說，今天來講寫 API 這件事。

時至今日大家對於開 API 總會直接聯想到 HTTP 接口，酷炫一點的想到 gRPC，但其實古早時代並不是只有這兩個選項。實在是因為前後端這幾年的快速演進及微服務的興起才讓他推上這波高峰。

那古早時代到底是怎麼寫 API 的咧，其實不一定多古早，只是情境可能不一定每個人遇的到，這邊講一講我遇過的好了。

這邊的的文件，指的並不是 PM 在撰寫的需求文件。而是 RD 常會面臨到的 Coding Document。

如果你的程式碼易讀並加上適當的標記，透過工具應該可以產生出可讀的文件，javadoc 就是這麼個邏輯。不過前提當然是你的程式真的要易讀，哈哈。

而除了這種 Coding Document 之外，因應 Microservice 紅到你不要不要的今天。今天其實我是要講 REST Doc 的。

也就是身為後端你不可以能不做的日常生活，開 API。最常見是的 RESTFul 風格，也就是 HTTP 協議，當然我也是挺推薦 gRPC 但我跟他還沒熟到可以跟大家介紹，哈哈。

做為這樣一件跟喝水吃飯一樣簡單的事情，如何開的好，除了設計優良之外，好的文件也能幫助你溝通。今天會針對 Swagger 和 Spring REST Docs 來介紹

* swagger
* clean code, code as doc, test as doc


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