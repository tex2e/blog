---
layout:        post
title:         "Bashで一時ファイルを作る方法"
type:          How-To
description:   "Bashスクリプトでmktempコマンドにより安全に一時ファイルを作成し、trapを使って正常・異常終了時に確実に自動削除するベストプラクティスを解説します。"
tags:          [shell, bash, mktemp, trap]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2016-12-30T13:09:04Z
date:          2016-12-30
category:      Shell
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:00:00Z
published:     true
---

Bashで一時ファイルを mktemp で作る方法と、trap を使った一時ファイルの削除方法について説明します。
まず、一時ファイルの作成・削除でよく使う雛形を以下に示します。

```bash
# 一時ファイルを作る
tmpfile=$(mktemp)

# 生成した一時ファイルを削除する
function rm_tmpfile {
  [[ -f "$tmpfile" ]] && rm -f "$tmpfile"
}
# 正常終了したとき
trap rm_tmpfile EXIT
# 異常終了したとき
trap 'trap - EXIT; rm_tmpfile; exit -1' INT PIPE TERM

# この下に一時ファイルを使った処理を書く...
```


以下はコマンドの説明です。

### mktemp

まず、mktemp というコマンドは「一時ファイルとして利用できるファイル名」を返すコマンドです。
つまり、mktemp を実行した時点ではファイルは何一つ作られていません。
なので、mktemp によって得られたファイル名は、変数に保存しておく必要があります。

```bash
tmpfile=$(mktemp)
```

実際に使いたい場合は、変数名にリダイレクトさせるなり、変数名をプログラムの引数に渡したりして使います。

```bash
echo "Hello, world" > $tmpfile
cat $tmpfile
```

使い終わったら自分で削除しないとファイルは消えないので（OSが定期的に削除してくれる）、最後に一時ファイルを削除します。

```bash
rm "$tmpfile"
```

ただ、毎回自分で削除させるのは大変ですし、そもそも全てのコマンドが必ず正常終了で終わるとは限りません。つまり途中のコマンドがエラーで止まってしまった場合は、最後に書いた一時ファイルの削除するコマンドが実行されないかもしれないのです。そこで、trap を使います。

### trap

trap コマンドはシグナルを受け取るための処理を記述するためのコマンドで、いわゆるイベントハンドラです。
具体的には、正常終了した時に送られる EXIT シグナルや、
Ctrl+C で処理が中断された時に送られる INT（interrupt）シグナルなどを捕まえることができます。

例えば、正常終了の EXIT シグナルが送られた時に ok と表示させるには次のように書きます。

```bash
trap 'echo ok' EXIT
```

異常終了系の INT PIPE TERM などのシグナルが送られた時に ng と表示させるには次のように書きます。

```bash
trap 'echo ng' INT PIPE TERM
```

trap の第一引数に実行したいスクリプトを書くのですが、複数のコマンドを実行したいときは `cmd1; cmd2; ...` となって読みにくいので、関数にまとめてそれを呼び出すというのが一般的です。

```bash
function rm_tmpfile {
  rm -f "$tmpfile"
  echo 'Bye!'
}
trap rm_tmpfile EXIT
```

以上です。
