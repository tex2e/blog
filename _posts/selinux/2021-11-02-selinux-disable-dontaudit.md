---
layout:        post
title:         "SELinuxのサイレント拒否を無効化/有効化する"
menutitle:     "SELinuxのサイレント拒否を無効化/有効化する (semodule -DB)"
type:          How-To
description:   "トラブルシューティング時にすべての拒否ログを記録するため、semodule -DBでdontauditのサイレント拒否を無効化および再有効化する方法を解説します。"
tags:          [selinux, linux, semodule, dontaudit]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-10-27T10:51:03Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:15:00Z
date:          2021-11-02
category:      SELinux
cover:         /assets/cover6.jpg
redirect_from: /linux/selinux-disable-dontaudit
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

SELinux がアクセスを拒否するとき、その拒否ログが audit.log に記録されない場合があります。
SELinuxのアクセス拒否で監査ログが埋まらないようにするためです。
ログが読みやすくなるメリットもありますが、トラブルシューティング時は調査が困難になるデメリットもあります。

### サイレント拒否の無効化

一時的に dontaudit ルールを無効にし、すべての拒否をログに記録できるようにするには、`semodule -DB` コマンドを実行します。

サイレント拒否を無効化 (-D) して、ポリシーを再構築 (-B) するコマンド：
```bash
~]# semodule -DB
```

### サイレント拒否の有効化

逆に、dontaudit ルールを有効にして、重要ではないアクセス拒否のログを記録しないようにするには、`semodule -B` コマンドを実行します。

サイレント拒否を有効化して、ポリシーを再構築 (-B) するコマンド：
```bash
~]# semodule -B
```

以上です。
