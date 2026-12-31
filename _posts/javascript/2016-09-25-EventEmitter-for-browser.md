---
layout:        post
title:         "[JavaScript] node.js の EventEmitter をブラウザでも使う"
type:          How-To
description:   "browserifyとuglifyjsを用いてNode.js標準のEventEmitterをブラウザで利用可能なJSファイルとして切り出す手順。"
tags:          [javascript, nodejs, eventemitter, browserify]
status:        deprecated
generated:
  by:          human:tex2e
  at:          2016-12-05T14:01:50Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T07:20:00Z
date:          2016-09-25
category:      JavaScript
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      false
published:     true
---

> **追記（2026年12月）**: 記事内で利用している `cdn.rawgit.com` は 2019 年 10 月にサービスを終了しており読み込めません。現在のブラウザでは標準 API の **`EventTarget` / `CustomEvent`** を利用してください（Node.js 互換の `EventEmitter` が必要な場合は Vite や esbuild 等のバンドラーで `events` パッケージをバンドルしてください）。以下は 2016 年当時の記録です。

node.js の標準ライブラリの1つである EventEmitter をブラウザで使う方法。


結論
----------------

EventEmitter のソースコードを CDN として利用できるようにしておきました。
手っ取り早く使いたいという方はこちらを使ってください。

### 使い方

```html
<script src="https://cdn.rawgit.com/tex2e/86991945ee5cd982c9827c75b52eebe9/raw/EventEmitter.min.js"></script>
<script>
  class MyEmitter extends EventEmitter {};

  const myEmitter = new MyEmitter();
  myEmitter.on('event', () => {
    console.log('an event occurred!');
  });
  myEmitter.emit('event');
</script>
```


自分で用意する方法
----------------

### EventEmitter のコードの取り出し

Github の node レポジトリから EventEmitter だけを持ってくるのもいいですが大変なので、
ここでは browserify を使います。

```bash
$ browserify <(echo "require('events').EventEmitter") > EventEmitter.js
```

browserify は複数のファイルをまとめて、ブラウザでも実行できるようにしてくれますが、
今回は EventEmitter の機能だけを取り出したいので、出力されたファイルの先頭行と末尾の数行を変更します。

変更前

```js
(function e(t,n,r){function s(o,u){if(!n[o]){if(!t[o]){var a=typeof require=="function"&&require;if(!u&&a)return a(o,!0);if(i)return i(o,!0);var f=new Error("Cannot find module '"+o+"'");throw f.code="MODULE_NOT_FOUND",f}var l=n[o]={exports:{}};t[o][0].call(l.exports,function(e){var n=t[o][1][e];return s(n?n:e)},l,l.exports,e,t,n,r)}return n[o].exports}var i=typeof require=="function"&&require;for(var o=0;o<r.length;o++)s(r[o]);return s})({1:[function(require,module,exports){
// ...
// EventEmitter のコード
// ...

},{}],2:[function(require,module,exports){
require('events').EventEmitter

},{"events":1}]},{},[2]);
```

変更後

```js
var EventEmitter = (function () {
// ...
// EventEmitter のコード
// ...

return EventEmitter;
});
```

あとは、コード内で `module.exports = ...` という部分をコメントアウトすれば、ブラウザで使える EventEmitter.js の完成です。


### EventEmitter のコードの圧縮

EventEmitter.js から空白やコメントなどを除いて、ファイルサイズを減らすには uglifyjs を使います。

```js
$ uglifyjs EventEmitter.js > EventEmitter.min.js
```

以上です。
