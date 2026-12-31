---
layout:        post
title:         "httpd に関するSELinuxブール値"
type:          Reference
description:   "ApacheやNginxなどのhttpdでよく使うSELinuxブール値の名前・デフォルト値・機能と主要なSELinuxタイプをまとめたリファレンスです。"
tags:          [selinux, httpd, apache, boolean]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-11-11T14:44:32Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:15:00Z
sources:
  - id:        ref-1
    resource:  https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/sect-managing_confined_services-the_apache_http_server-booleans
    title:     "14.3. ブール値 Red Hat Enterprise Linux 7 \\| Red Hat Customer Portal"
date:          2021-11-14
category:      SELinux
cover:         /assets/cover6.jpg
redirect_from: /linux/selinux-httpd-boolean
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

httpd のSELinuxブール値のOn/Offを切り替えることで、自分の手でSELinuxポリシーをチューニングする必要がなくなります。
以下はよく使う httpd に関する SELinux のブール値の一覧と簡単な説明です。

| ブール値の名前 | デフォルト値 | 説明
|---|---|---
| **httpd_builtin_scripting** | on | PHPコンテンツなどのスクリプトへのアクセスを許可する
| **httpd_can_network_connect** | off | リモートポートへの接続を許可する
| **httpd_can_network_connect_db** | off | データベースサーバーへの接続を許可する
| **httpd_can_network_relay** | off | リバースプロキシとして使用することを許可する
| **httpd_can_sendmail** | off | メールの送信を許可する
| **httpd_enable_cgi** | on | httpd_sys_script_exec_t タイプでラベル付けされたCGIスクリプトの実行を許可する
| **httpd_enable_homedirs** | off | ユーザのホームディレクトリへのアクセスを許可する

設定は以下のコマンドで実行できます。
```bash
~]# setsebool -P httpd_can_network_connect_db on
```

以上です。

#### 補足
httpd に関するSELinuxタイプの一覧：
- http_port_t : LISTENできるポート
- httpd_sys_content_t : Webコンテンツ
- httpd_sys_script_exec_t : 実行可能なコンテンツ (cgi-binの下など)
- httpd_log_t : ログを記録する場所

ApacheとNginxのドキュメントルート：
```
/usr/share/nginx/html(/.*)?    all files    system_u:object_r:httpd_sys_content_t:s0
/var/www(/.*)?                 all files    system_u:object_r:httpd_sys_content_t:s0
```

#### 参考文献
- [14.3. ブール値 Red Hat Enterprise Linux 7 \| Red Hat Customer Portal](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/sect-managing_confined_services-the_apache_http_server-booleans)
