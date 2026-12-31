---
layout:        post
title:         "Ubuntu22.04で固定IPの設定やDNSの変更をする (netplan)"
type:          How-To
description:   "Ubuntu 22.04のNetplan設定YAMLを編集し、固定IPアドレス・DNSサーバ・デフォルトゲートウェイを設定して適用する手順を解説します。"
tags:          [linux, ubuntu, netplan, networking]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2023-05-01T14:28:39Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:25:00Z
date:          2023-05-01
category:      Linux
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

Netplan とは Linux のネットワーク設定を YAML ファイルで定義する仕組みです。
Ubuntu 18.04 以降で採用された Netplan を使う場合、`/etc/network/interfaces` や `/etc/resolv.conf` を直接書き換えるのは禁止されています。

Netplan を使うことで、静的IPや接続先のDNSの一覧、デフォルトゲートウェイの設定を行うことができます。
設定ファイルは /etc/netplan/ の中に格納されています。

既存の設定ファイルは /etc/netplan/00-installer-config.yaml です。

```yml
network:
  ethernets:
    ens160:
      addresses:
      - 172.17.50.177/20
      nameservers:
        addresses:
          - 172.17.50.22
          - 172.17.50.23
        search: []
      routes:
      - to: default
        via: 172.17.48.1
  version: 2
```

- addresses: で自分自身の静的IPアドレスを指定します。
- nameservers: で接続先DNSサーバの一覧を指定します。
- routes: でデフォルトゲートウェイを指定します。

ファイルを編集したら、以下のコマンドで設定を適用します。

```bash
sudo netplan apply
```

> **補足（Ubuntu 22.04 / 24.04）**: 設定ファイルのパーミッションが広すぎる場合に警告が出るため、`sudo chmod 600 /etc/netplan/*.yaml` の設定を推奨します。また、適用前に `sudo netplan try` を使うと、疎通確認できない場合に自動でロールバックされるため安全です。

自分自身の静的IPは `ip a` コマンドで確認できます。また、デフォルトゲートウェイは `ip route` コマンドの default 行で確認できます。
DNSは `curl google.com` で名前解決できるかで確認できます。上手くできない場合は、`dig @DNSサーバのIP google.com` でDNSサーバが生きているかを確認してください。

以上です。
