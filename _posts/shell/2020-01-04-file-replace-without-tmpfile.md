---
layout:        post
title:         "入出力リダイレクタでファイルを上書き更新する"
type:          How-To
description:   "一時ファイルを作成せずBashの入出力リダイレクタとtrやsedを組み合わせて、ファイルを直接上書き更新する方法と仕組みの考察を解説します。"
tags:          [shell, bash, redirection, sed]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2020-01-04T10:19:20Z
date:          2020-01-04
category:      Shell
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
# sitemap: false
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:00:00Z
# draft:   true
---

一時ファイルを使わずに、Bashの入出力リダイレクタだけでファイルを上書き更新（置換）する方法について説明します。
上書きするには標準入力と標準出力を同時に使用する `<>` を使って `< ファイル名 1<> ファイル名` を書くことで上書き更新できます。なお `1<> file` はファイルディスクリプタ1の標準入力と標準出力としてfileを使うという意味です。

#### tr で上書きする例

```bash
$ echo "Hello, world\!" > test.txt
$ cat test.txt
Hello, world!
$ tr '\!' '?' < test.txt 1<> test.txt
$ cat test.txt
Hello, world?
```

#### sed で上書きする例

```bash
$ echo "Hello, world\!" > test.txt
$ cat test.txt
Hello, world!
$ sed 's/world/bash/g' < test.txt 1<> test.txt
$ cat test.txt
Hello, bash!
```

補足ですが、sed は `-i` オプションで上書き更新できるので、`<>` を使う必要はありません。

### 考察

`sort < hoge.txt > hoge.txt` のように、存在するファイルに対して入力と出力を同時に行うと、hoge.txt の内容は消えてしまいます。
しかしシェルでは、オープンしたファイルを削除しても、クローズされるまではファイル本体が残っていて、読み書き可能であることを利用した上書き更新に関する黒魔術 `(rm -f hoge.txt && sort > hoge.txt) < hoge.txt` が存在します。
なので `sort < hoge.txt 1<> hoge.txt` でファイルの上書き更新ができるのは、黒魔術のように、サブシェル内で元のファイルを削除するという処理をしているものと推測されます。
しかし、Bashの公式ドキュメントを読んでも `<>` リダイレクタに関する詳細な説明はないので、`<>` を使った上書き更新はあくまで「シェル芸」として節度を持って使うのが良いかと思います。

> **注意**: `1<>` で読み書き同時に開く方法はファイル末尾を切り詰めないため、変換後の出力が元ファイルより短くなると古いバイト列が残ります。安全に上書き更新したい場合は、一時ファイルや `moreutils` パッケージの `sponge` コマンド（例: `sed 's/world/bash/g' test.txt | sponge test.txt`）を使用してください。
