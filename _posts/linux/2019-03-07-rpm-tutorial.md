---
layout:        post
title:         "RPMパッケージのダウンロードとインストール"
menutitle:     "RPMパッケージのダウンロードとインストール (downloadonly, rpm -i / -ql)"
type:          How-To
description:   "Red Hat系Linuxでyumのdownloadonlyプラグインを用いてRPMパッケージを取得しrpmコマンドで導入・更新・確認・削除する方法。"
tags:          [linux, rpm, yum, centos]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2019-03-07T00:40:43Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:25:00Z
date:          2019-03-07
category:      Linux
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from: /shell/rpm-tutorial
comments:      true
published:     true
---

> **補足（CentOS 7 EOL / dnf）**: CentOS 7 は 2024年6月に EOL を迎えました。RHEL 8/9・Rocky Linux・AlmaLinux 環境では `yum` の代わりに `dnf download <package>`（`dnf-plugins-core` パッケージ）または `dnf install --downloadonly --downloaddir=./ <package>` を使用します。

Red Hat系では rpm（Red hat Package Manager）を使うことによってパッケージをインストールすることができます。
基本的には yum を使う方が、依存関係のパッケージも一緒にインストールしてくれるので、yum 一択という人もいますが、プロダクトとして提供するときはバージョンを固定しておきたい場合もあります。

rpmパッケージだけをダウンロードするには、CentOS 7 では downloadonly プラグインがデフォルトで使えるので、次のコマンドを入力します。

```bash
~]# yum install --downloadonly --downloaddir=./ <package>
```

すでにインストール済みのパッケージをダウンロードしたい場合は reinstall で実行します。

```bash
~]# yum reinstall --downloadonly --downloaddir=./ <package>
```

ダウンロードしたパッケージをインストールするには、次のコマンドを入力します。

```bash
~]# rpm -ivh ./*.rpm
```

オプションの意味は、インストールの `i`、詳細表示の `v`、プログレスバー表示の `h` です。
パッケージは1つずつインストールすることも可能ですが、全部の rpm ファイルを同時にインストールしないと依存関係でエラーになる場合があります。

既存のパッケージをアップデートするときは、オプションで `U` を指定します。
`i` と `U` を同時に指定することも可能です。

```bash
~]# rpm -Uvh ./*.rpm
```

バージョンの確認は `q`（Query）オプションを使います。
次のコマンドのどちらかでインストールしたパッケージのバージョンが確認できます。

```bash
~]# rpm -q <package>
~]# rpm -qa | grep <package>
```

パッケージの中のファイルの中身を表示するには query で `l` オプションを使います。
これを使うことで、どこにどのようなファイルが配置されるかを確認することができます。

```bash
~]# rpm -ql <package>
```

パッケージをアンインストールするには `e` オプションを使います。

```bash
~]# rpm -evh <package>
```
