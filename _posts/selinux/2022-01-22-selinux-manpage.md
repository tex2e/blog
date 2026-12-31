---
layout:        post
title:         "SELinuxのマニュアル(manページ)をインストールする"
menutitle:     "SELinuxのマニュアル(manページ)をインストールする"
type:          How-To
description:   "selinux-policy-docパッケージをインストールし、httpd_selinuxやpostgresql_selinuxなど対象別のSELinux用manページを閲覧する方法を解説します。"
tags:          [selinux, linux, manpage, documentation]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2022-01-23T13:32:23Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:15:00Z
date:          2022-01-22
category:      SELinux
cover:         /assets/cover6.jpg
redirect_from: /linux/selinux-manpage
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

httpd_selinuxのマニュアルを読むためには selinux-policy-doc パッケージをインストールします。
```bash
~]# yum install selinux-policy-doc
```
> **補足（RHEL 8/9・Rocky Linux・AlmaLinux）**: `dnf install selinux-policy-doc` で同様にインストールできます。

SELinuxのmanページは「対象の名前_selinux」で閲覧することができます。
例えば httpd に関する SELinux の内容を読みたい場合は「httpd_selinux」です。
```bash
~]$ man httpd_selinux
```

他にも、postgresql に関する SELinux のマニュアルは `man postgresql_selinux`、
SELinuxユーザ sysadm に関するマニュアルは `man sysadm_selinux` で読むことができます。

以上です。
