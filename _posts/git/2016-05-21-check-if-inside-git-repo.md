---
layout:        post
title:         "Gitレポジトリの中にいるか確認する方法"
type:          How-To
description:   "シェルでGitの作業ツリー内かを判定する方法と、.gitやベアリポジトリで終了コードだけを見ると誤判定する理由を実測例で解説します。"
tags:          [git, shell, cli]
status:        stable
stale_after:   2029-12-28T00:00:00Z
generated:
  by:          human:tex2e
  at:          2016-12-05T14:01:50Z
verified:
  - by: codex/gpt-6
    at: 2026-12-28T10:06:25Z
sources:
  - id: git-rev-parse
    resource: https://git-scm.com/docs/git-rev-parse
    title: "Git - git-rev-parse Documentation"
date:          2016-05-21
category:      Git
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      false
published:     true
---

シェルスクリプトで「ここは Git で管理しているファイルを編集する場所か」を調べたいときは、
`git rev-parse --is-inside-work-tree` の出力が `true` かどうかを調べます。

~~~sh
is_inside_work_tree() {
  [ "$(git rev-parse --is-inside-work-tree 2>/dev/null)" = "true" ]
}

if is_inside_work_tree; then
  echo "作業ツリー内です"
fi
~~~

リポジトリのルートでも、その下のサブディレクトリでも使えます。
`2>/dev/null` で標準エラー出力だけを捨て、標準出力を比較に使っています。
Git の実行に失敗した理由も知りたい場合は、リダイレクトを外してください。

## 終了コードだけで判定するとどうなるか

以前は次のように書いていました。

~~~sh
# 誤判定する例
if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "作業ツリー内です"
fi
~~~

この書き方だと、`.git` の中でも「作業ツリー内です」と表示されます。
試しに通常のリポジトリのルートから、次のように実行してみます。

~~~sh
$ git -C .git rev-parse --is-inside-work-tree
false
$ echo $?
0
~~~

実行場所を変えて、標準出力と終了コードを調べた結果が次の表です。

| 実行場所 | 標準出力 | 終了コード |
|---|---|---:|
| 通常のリポジトリのルート | `true` | 0 |
| その中の `.git` ディレクトリ | `false` | 0 |
| ベアリポジトリのルート | `false` | 0 |
| リポジトリの外 | なし（標準エラー出力にエラー） | 128 |

ベアリポジトリには作業ツリーがありません。この場合も Git は「作業ツリーの外」と判定できたので、正常終了します。
シェルの `if` は終了コードが 0 なら条件を満たすため、出力の `false` を捨てると区別がつきません。

もし作業ツリー内だけでなく、`.git` ディレクトリやベアリポジトリも含めて「Git リポジトリの中にいるか」を判定したい場合は、別のオプションを使い分けます。
`git rev-parse --is-inside-git-dir` は `.git` ディレクトリやベアリポジトリの中では `true`、通常の作業ツリー内では `false` を終了コード 0 で出力します。
作業ツリー・`.git`・ベアリポジトリをまとめて「リポジトリ内」とみなしたい場合は、`git rev-parse --git-dir >/dev/null 2>&1` の終了コード（リポジトリ内なら 0、外なら 128）で判定できます。

## git status との速度比較

`git status` の成否でも作業ツリー内かを調べられますが、変更されたファイルの一覧まで調べるので、どのくらい差があるか計ってみました。

2026年12月28日に macOS 27.2（arm64）、Git 2.54.0（Apple Git-157）で、追跡ファイルが1,026個あるこのブログのリポジトリで計測しました。
Python の `subprocess.run` で標準出力を捨てて交互に実行し、各コマンドの初回を除く20回の経過時間の中央値を取りました。プロセスの起動時間も含みます。

| コマンド | 実行時間の中央値 |
|---|---:|
| `git status` | 22.4 ms |
| `git rev-parse --is-inside-work-tree` | 19.4 ms |

今回の差は約3ミリ秒でした。リポジトリの規模や環境で時間は変わりますが、作業ツリー内かだけを知りたいときは、判定結果をそのまま読める `rev-parse` が便利です。

## 参考資料

- [Git の公式マニュアル（git rev-parse）](https://git-scm.com/docs/git-rev-parse)
