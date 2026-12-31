---
layout:        post
title:         "SELinuxのポリシーパッケージ (.pp) を CIL に変換して中身を確認する"
type:          How-To
description:   "バイナリ形式のSELinuxポリシーパッケージ(.pp)を/usr/libexec/selinux/hll/ppコマンドで可読なCIL形式に変換し、内容を確認する方法を解説します。"
tags:          [selinux, linux, cil, policy-package]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2022-01-23T13:32:00Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:15:00Z
sources:
  - id:        ref-1
    resource:  https://github.com/SELinuxProject/selinux-notebook
    title:     "SELinuxProject/selinux-notebook: The SELinux Notebook"
  - id:        ref-2
    resource:  https://github.com/SELinuxProject/selinux-notebook/blob/main/src/types_of_policy.md
    title:     "SELinux Notebook -- Types of SELinux Policy"
date:          2022-01-21
category:      SELinux
cover:         /assets/cover6.jpg
redirect_from: /linux/selinux-convert-pp-to-cil
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

SELinuxのポリシーパッケージ (.pp) はバイナリファイルのため、中身を確認することができません。
そこで、.pp を CIL 形式に変換し、人間が解読できる形式にします。

### ポリシーパッケージからCILへの変換
CILへの変換は /usr/libexec/selinux/hll/pp コマンドを使って変換します。
```bash
~]# cat /root/my_tomcat_policy.pp | /usr/libexec/selinux/hll/pp
(typeattributeset cil_gen_require tomcat_t)
(auditallow tomcat_t self (tcp_socket (*)))
(auditallow tomcat_t self (udp_socket (*)))
(auditallow tomcat_t self (rawip_socket (*)))
```

### ポリシーパッケージの作成
上記のポリシーパッケージは以下のコマンドで作成しました。
```bash
~]# cat <<'EOS' > my_tomcat_policy.te
module my_tomcat_policy 1.0.0;
require {
        type tomcat_t;
        class tcp_socket *;
        class udp_socket *;
        class rawip_socket *;
}
auditallow tomcat_t self:{ tcp_socket udp_socket rawip_socket } *;
EOS
~]# checkmodule -M -m -o my_tomcat_policy.mod my_tomcat_policy.te
~]# semodule_package -o my_tomcat_policy.pp -m my_tomcat_policy.mod
~]# semodule -i my_tomcat_policy.pp
~]# semodule -lfull | grep my_tomcat_policy
```

以上です。

### 参考文献
- [SELinuxProject/selinux-notebook: The SELinux Notebook](https://github.com/SELinuxProject/selinux-notebook)
- [SELinux Notebook -- Types of SELinux Policy](https://github.com/SELinuxProject/selinux-notebook/blob/main/src/types_of_policy.md)

