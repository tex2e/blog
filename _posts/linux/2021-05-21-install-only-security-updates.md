---
layout:        post
title:         "apt upgradeでセキュリティアップデートのみ適用する"
type:          How-To
description:   "Ubuntuでapt upgradeの代わりにunattended-upgradeを使い、ドライランで確認しつつセキュリティ更新のみを適用する方法を説明します。"
tags:          [linux, ubuntu, apt, security-update]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-05-23T13:37:31Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:25:00Z
sources:
  - id:        ref-1
    resource:  https://askubuntu.com/questions/194/how-can-i-install-just-security-updates-from-the-command-line
    title:     "package management - How can I install just security updates from the command line? - Ask Ubuntu"
date:          2021-05-21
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

ubuntuにsshでログインするとセキュリティアップデートの有無が確認できます。
以下の例では6件あります。

```output
Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-72-generic x86_64)

25 updates can be installed immediately.
6 of these updates are security updates.
To see these additional updates run: apt list --upgradable

myname@host:~$
```

apt upgradeだと全てのアップデートを適用してしまいますが、
本番環境などでは実行できなくなるリスクを最小限にするためにセキュリティアップデートのみを入れたいときがあります。
そこで、セキュリティアップデートだけを入れる場合は unattended-upgrade コマンドを使います。
-v オプションは出力を冗長にします。
何がインストールされるかを確認するために --dry-run オプションを加えて実行するのも良いでしょう。

```bash
$ sudo unattended-upgrade -v --dry-run
$ sudo unattended-upgrade -v
```

実行例：

```output
$ sudo unattended-upgrade --dry-run
/usr/bin/dpkg --status-fd 10 --no-triggers --unpack --auto-deconfigure /var/cache/apt/archives/bind9-host_1%3a9.16.1-0ubuntu2.8_amd64.deb
/usr/bin/dpkg --status-fd 10 --configure --pending
/usr/bin/dpkg --status-fd 10 --no-triggers --unpack --auto-deconfigure /var/cache/apt/archives/libunbound8_1.9.4-2ubuntu1.2_amd64.deb
/usr/bin/dpkg --status-fd 10 --configure --pending
/usr/bin/dpkg --status-fd 10 --no-triggers --unpack --auto-deconfigure /var/cache/apt/archives/unbound-anchor_1.9.4-2ubuntu1.2_amd64.deb
/usr/bin/dpkg --status-fd 10 --configure --pending
/usr/bin/dpkg --status-fd 10 --no-triggers --unpack --auto-deconfigure /var/cache/apt/archives/bind9-dnsutils_1%3a9.16.1-0ubuntu2.8_amd64.deb /var/cache/apt/archives/bind9-libs_1%3a9.16.1-0ubuntu2.8_amd64.deb
/usr/bin/dpkg --status-fd 10 --configure --pending
/usr/bin/dpkg --status-fd 10 --no-triggers --unpack --auto-deconfigure /var/cache/apt/archives/unbound_1.9.4-2ubuntu1.2_amd64.deb
/usr/bin/dpkg --status-fd 10 --configure --pending

$ sudo unattended-upgrade

$
```

> **補足**: 本記事の `unattended-upgrade` の使い方は Ubuntu 22.04 / 24.04 LTS でも同様です（Ubuntu 20.04 LTS は 2025年5月に標準サポート EOL）。

以上です。

### 参考文献

- [package management - How can I install just security updates from the command line? - Ask Ubuntu](https://askubuntu.com/questions/194/how-can-i-install-just-security-updates-from-the-command-line)

