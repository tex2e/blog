---
layout:        post
title:         "UUID (GUID) とは"
type:          Concept
description:   "一意な識別子であるUUID（RFC 4122）とMicrosoftのGUIDの仕様上の違いや、バージョン別の生成方式と構造について解説します。"
tags:          [protocol, uuid, guid, rfc4122]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-04-06T11:59:54Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:05:00Z
sources:
  - id:        ref-1
    resource:  https://tools.ietf.org/html/rfc4122
    title:     "RFC4122"
  - id:        ref-2
    resource:  https://stackoverflow.com/questions/246930/is-there-any-difference-between-a-guid-and-a-uuid
    title:     "Is there any difference between a GUID and a UUID? - Stack Overflow"
  - id:        ref-3
    resource:  https://datatracker.ietf.org/doc/html/rfc9562
    title:     "RFC 9562 - Universally Unique IDentifiers (UUIDs)"
date:          2021-04-03
category:      Protocol
cover:         /assets/cover5.jpg
redirect_from: /misc/uuid-and-guid
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

GUIDとUUIDはどちらも一意な識別子を生成する方法ですが、
GUIDはMicrosoft社が定義・実装したもので、
UUIDは[RFC4122](https://tools.ietf.org/html/rfc4122)で定義されているものです [^rfc4122]。
基本的にはどちらも同じですが、厳密には若干仕様に違いがあります。

[^rfc4122]: [RFC 4122 - A Universally Unique IDentifier (UUID) URN Namespace](https://tools.ietf.org/html/rfc4122)

### GUIDとUUIDの違い

GUIDとUUIDの主な違いは、以下のものがあります [^1]。

1. GUIDは全ての桁が任意の16進数であるのに対して、
   UUIDはバージョンとバリアントフィールドは指定されたビットを入れないといけない
2. GUIDは出力が全て大文字でなければならない (MUST) に対して、
   UUIDは出力は小文字にすべきで、入力は大文字小文字の両方を受け付けるべき (SHOULD) 

[^1]: [Is there any difference between a GUID and a UUID? - Stack Overflow](https://stackoverflow.com/questions/246930/is-there-any-difference-between-a-guid-and-a-uuid)

### UUID

UUIDの形式は「8-4-4-4-12桁」の次のような構成をしています。Xには16進数（0～9, A～F）が入ります。ハイフンを除いて32桁（ハイフンを含めて合計36文字）です。

`{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}` (X = 0, ..., 9, A, ..., F)

UUIDには5つのバージョンがあり、3つ目のグループの最上位桁で表現します（例えばバージョン4のときは、`{XXXXXXXX-XXXX-4XXX-XXXX-XXXXXXXXXXXX}`）。
- UUIDバージョン1では、UUIDを生成するコンピュータのMACアドレスとナノ秒単位の時刻を使って計算します。
  このため、UUIDが作られたPCとその時刻がばれてしまいます。
- UUIDバージョン2では、ローカルのPOSIXのユーザID（UID）を計算に利用するようになりました。
- UUIDバージョン3では、URL、完全修飾ドメイン名(FQDN)、オブジェクト識別子(OIDs)、その他データから、MD5を使って導出します。
  しかし現在MD5は暗号理論的に破られているため、非推奨となっています。
- UUIDバージョン4では、疑似乱数を用いてUUIDを生成します。
- UUIDバージョン5は、バージョン3のハッシュ関数MD5をSHA-1に変更しただけで、他の部分は同じです。


UUIDの値が重複する確率は、毎秒1億個のUUIDを生成することを100年間繰り返して、ようやく50%の確率で衝突するといわれています。
ただし、この理論はUUIDが正しく生成されていることが前提で、実装に不備などがあるとこの通りにはなりません。

### 追記 (RFC 9562 による改定)

2024年5月に発行された **[RFC 9562](https://datatracker.ietf.org/doc/html/rfc9562)**（Universally Unique IDentifiers）は RFC 4122 を廃止（Obsoleted）し、新たに3つのバージョンを追加しました。

- **UUIDv6**: UUIDv1 の時刻フィールドを並べ替え、時系列ソート可能にした互換バージョン（新規利用では v7 を推奨）。
- **UUIDv7**: 先頭に Unix タイムスタンプ（ミリ秒精度）を配置し、残りを乱数で構成する時系列ソート可能な UUID。データベースの主キーなどでインデックスの断片化を抑える用途で広く推奨されています。
- **UUIDv8**: 実験的・独自仕様向けにビット配置を自由に定義できるカスタム形式。

従来の v3・v4・v5 も引き続き有効ですが、MACアドレスが露出する v1 やローカルUIDを使う v2 は非推奨（レガシー）扱いとなっています。

---
