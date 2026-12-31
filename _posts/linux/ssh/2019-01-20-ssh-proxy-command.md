---
layout:        post
title:         "踏み台サーバ経由の多段SSH"
type:          How-To
description:   "~/.ssh/configのProxyCommandにssh -Wを指定し、踏み台サーバ経由で別サーバへ多段SSH接続する設定方法を説明します。"
tags:          [linux, ssh, proxycommand, bastion]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2019-01-20T06:19:42Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:20:00Z
date:          2019-01-20
category:      Linux
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from: /shell/ssh-proxy-command
comments:      true
published:     true
---

2つのリモートサーバ hostA、hostB があって、ローカル環境から hostA 経由で hostB にアクセスする多段SSHをする時の ~/.ssh/config の設定について説明します。

~/.ssh/config の設定ファイルに以下を追加することで、「ローカル => hostA => hostB」の接続ができるようになります。

```bash
$ vi ~/.ssh/config

Host hostA
  HostName 127.0.0.1
  User root

Host hostB
  HostName 192.168.1.2
  User root
  ProxyCommand ssh -W %h:%p hostA
```

「ローカル => hostA => hostB」の多段SSH接続ができるかの確認は以下のコマンドを実行します。

```bash
$ ssh hostB
```

### 追記: ProxyJump（OpenSSH 7.3 以降の推奨設定）

OpenSSH 7.3 以降では、`ProxyCommand` の代わりに簡潔で安全な `ProxyJump`（CLI では `-J`）を利用できます。

```bash
Host hostA
  HostName 127.0.0.1
  User root

Host hostB
  HostName 192.168.1.2
  User root
  ProxyJump hostA
```

設定ファイルを書かずにワンライナーで接続する場合は以下を実行します。

```bash
$ ssh -J hostA hostB
```

以上です。
