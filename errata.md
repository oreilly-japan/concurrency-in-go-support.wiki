# 「Go言語による並行処理」正誤表
下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](mailto:japan@oreilly.co.jp)までお知らせいただくか、Issue TemplateにしたがってこちらのレポジトリにIssueを報告してください。

## 第1刷
### p.4 1.1 2段落目
**誤**

> なぜShutterがそのような強い言葉を使ったのかを知るためには、

**正**

> なぜSutterがそのような強い言葉を使ったのかを知るためには、

**補足**

人名のSutterがShutterになっていました。

### p.52 3.2 サンプルコードおよび出力結果
**誤**

下記それぞれに `RWMutext` と余計な `t` が入っている

* `fmt.Fprintf(tw, "Readers\tRWMutext\tMutex\n")`
* `Readers  RWMutext  Mutex`

**正**

* `fmt.Fprintf(tw, "Readers\tRWMutex\tMutex\n")`
* `Readers  RWMutex  Mutex` 

**補足**

原著より存在する間違いでした。ePub版、mobi版では修正されています。
