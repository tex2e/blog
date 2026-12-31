---
layout:        post
title:         "CentOSでsemanageコマンドをインストールする"
type:          How-To
description:   "CentOS 7およびCentOS 8/Stream 9の最小インストール環境で、yumやdnfを使ってsemanageやaudit2allowを含むパッケージを導入する手順を解説します。"
tags:          [selinux, centos, semanage, yum]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-12-04T08:35:06Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:45:00Z
sources:
  - id:        ref-1
    resource:  https://www.tohoho-web.com/ex/selinux.html
    title:     "とほほのSELinux入門 - とほほのWWW入門"
date:          2021-12-13
category:      SELinux
cover:         /assets/cover6.jpg
redirect_from: /linux/install-semanage
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

> **追記（2026年12月）**: CentOS 7 は 2024年6月30日に EOL を迎えています。現行の RHEL 9 / Rocky Linux 9 / AlmaLinux 9 では `dnf install policycoreutils-python-utils` を使用してください。

policycoreutils-pythonパッケージには、semanageコマンドやaudit2allowコマンドなどのSELinuxの拒否ルールを修正するためによく使うコマンドが含まれています。
CentOSを最小インストールすると、コマンドが使えないので、yum / dnf でインストールします。

CentOS 7 でsemanageコマンドをインストールする場合：
```bash
~]# yum install policycoreutils-python
```
CentOS 8 や CentOS Stream 9 でsemanageコマンドをインストールする場合：
```bash
~]# dnf install policycoreutils-python-utils
```
以上です。

#### 参考文献
- [とほほのSELinux入門 - とほほのWWW入門](https://www.tohoho-web.com/ex/selinux.html)
