---
layout:        book
title:         "3. Thales Luna HSMの内部モデルと通信プロトコル"
menutitle:     "3. HSM入門/Thales Luna HSMの内部モデルと通信プロトコル"
type:          Book Chapter
description:   "Thales Luna HSM 7のApplication PartitionとRBACロール分離、NTLSとSTCの通信プロトコル、Cloning DomainによるバックアップとHA構成、HMAC監査ログをYubiHSM 2と対比して解説します。"
tags:          [crypto, hsm, thales-luna, pkcs11, protocol]
status:        stable
stale_after:   2027-12-23T00:00:00Z
generated:
  by:          antigravity/gemini
  at:          2026-12-23T14:55:00Z
sources:
  - id:        thales-luna-7-docs
    resource:  https://thalesdocs.com/gphsm/luna/7/docs/network/
    title:     "Thales Luna Network HSM 7 Documentation"
  - id:        pkcs11-spec
    resource:  https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html
    title:     "OASIS PKCS#11 Cryptographic Token Interface Base Specification v3.0"
  - id:        luna-sdk
    resource:  https://thalesdocs.com/gphsm/luna/7/docs/network/Content/PDF_Network/SDK%20Reference.pdf
    title:     "Luna Network HSM 7 SDK Reference"
  - id:        partition-roles
    resource:  https://www.thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_partition/partition_roles/partition_roles.htm
    title:     "Luna Partition Roles"
  - id:        rfc5246
    resource:  https://www.rfc-editor.org/rfc/rfc5246.html
    title:     "RFC 5246 — TLS 1.2"
  - id:        rfc8446
    resource:  https://www.rfc-editor.org/rfc/rfc8446.html
    title:     "RFC 8446 — TLS 1.3"
  - id:        luna-init
    resource:  https://thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_partition/partition_roles/init_co_cu.htm
    title:     "Thales — Initializing Crypto Officer and Crypto User Roles"
  - id:        yubihsm-core
    resource:  https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html
    title:     "YubiHSM 2 — Core Concepts"
date:          2026-12-23
category:      Crypto
cover:         /assets/cover4.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    true
section_number: 3
sections:
  - [./1-hsm-architecture, "HSMの基礎理論と共通アーキテクチャ"]
  - [./2-yubihsm, "YubiHSM 2の内部モデルと実装・運用"]
  - [./3-thales-luna, "Thales Luna HSMの内部モデルと通信プロトコル"]
  - [./4-entrust-nshield, "Entrust nShieldの内部モデルと通信プロトコル"]
  - [./5-aws-cloudhsm, "AWS CloudHSMの内部モデルと通信プロトコル"]
---

### 共通理論とThales Luna HSMの対応関係

第2章ではUSB接続型のマイクロHSMであるYubiHSM 2の内部モデルを整理しました。本章では対照的なエンタープライズ向け製品として、Thales Luna Network HSM 7の内部モデルと通信プロトコルを扱います。なお、本章の記述はThales公式ドキュメント（Luna Network HSM 7）に基づいて整理したものであり、YubiHSM 2の章とは異なり実機アプライアンスでの動作確認は行っていません。

第1章のHSM共通概念をThales Luna HSM 7へ対応づけると、次の構成になります。

| 共通概念（第1章） | Thales Luna HSM 7の実装 | 概要 |
| :--- | :--- | :--- |
| 論理分離の区画 | Application Partition | 1台の機器内に独立した仮想HSM区画を作成 |
| ロール・ACL | RBAC（HSM SO / PO / CO / CU / Auditor） | 機器管理・区画管理・鍵管理・演算・監査を厳格に分離 |
| 鍵保管領域 | Key-in-Box（Partition内保護領域） | 鍵と証明書を各Partition内の暗号境界に隔離保管 |
| 認証方式 | Password認証 / PED（多要素クォーラム） | パスワード方式と物理キーによるm-of-n認証を選択 |
| 通信チャネル | NTLS（TCP 1792） / STC（TCP 5656） | 相互TLSまたはPartition終端のE2E暗号化チャネル |
| キーラッピング・バックアップ | Cloning Domain・Backup HSM・HA Group | 共有ドメイン鍵でPartition間やバックアップ機へ複製 |
| 監査機能 | HMAC連鎖ログ（Auditor専用） | 独立ロールが管理する改ざん検知付き監査ログ |

Thales Luna HSM製品群には、ネットワーク経由で複数サーバから共有するLuna Network HSM、ホストのPCIeスロットへ直接搭載するLuna PCIe HSM、鍵複製と退避専用のLuna Backup HSM、クラウド上で提供されるLuna Cloud HSMがあります。本章では、通信プロトコルとマルチテナント分離の特徴が最も明確に現れるLuna Network HSM 7を中心に説明します。

### Partitionとロール分離モデル

Luna Network HSM 7は、1台の物理アプライアンス内部を複数の仮想HSMへ分割するKey-in-Box型の設計を採ります。図に機器全体と暗号境界内部のロール分離構造を示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/8-luna-partition-roles.png" width="700px" alt="Thales Luna HSMのPartition構造とロール分離" />
<figcaption>Thales Luna HSMのPartition構造とロール分離</figcaption>
</figure>

アプライアンス全体を統括する管理ロールが**HSM SO**（Security Officer）です。HSM SOは機器全体の初期化や区画の作成を担当しますが、初期化後の各区画に格納された鍵データや秘密情報へアクセスすることはできません。実際にアプリケーションが鍵を保管して暗号演算を行う論理区画が**Application Partition**です。Luna Network HSM 7では、1台の物理HSM上に複数のApplication Partition（代表構成で最大20区画）を収容し、区画ごとに独立したセキュリティポリシーと鍵空間を割り当てます。

Application Partitionの初期化とロールの設定には順序があります。まず**Partition SO**（PO）が区画を初期化し、ポリシーやCloning Domainを設定します。次にPOが**Crypto Officer**（CO）を初期化し、初期認証情報を設定します。COは区画内の鍵や証明書を管理します。

アプリケーションに既存の秘密鍵を使わせる場合は、COが必要に応じて**Crypto User**（CU）を初期化します。CUは既存の鍵を使って署名や復号を行えます。CUが作成できるのは公開オブジェクトに限られます。監査ログの設定や検証は独立した**Auditor**が担当します。

各ロールの管理範囲とPKCS#11との対応を次の表にまとめます。

| ロール | 対象範囲 | 主な権限 | PKCS#11での対応 |
| :--- | :--- | :--- | :--- |
| HSM SO | HSM機器全体 | HSM初期化、Partition作成 | 管理CLI（lunash / lunacm） |
| Partition SO（PO） | 単一Partition | 区画初期化、ポリシー設定、COの初期化 | SO相当（CKU_SO） |
| Crypto Officer（CO） | 単一Partition | 鍵・証明書の生成、削除、属性管理、CUの初期化 | User相当（CKU_USER） |
| Crypto User（CU） | 単一Partition | 既存鍵での暗号演算、公開オブジェクトの作成 | ベンダー拡張（CKU_CRYPTO_USER） |
| Auditor | HSM監査基盤 | 監査ログ設定、エクスポート、検証 | 仕様範囲外（専用ロール） |

認証方式は2種類から選択します。1つ目はパスワードと文字列のドメイン名を用いるPassword認証方式です。2つ目は専用の物理入力端末である**PED**（PIN Entry Device）と色分けされた物理キー（iKey）を組み合わせる多要素クォーラム認証方式です。PED方式では、Cloning Domainに赤色キー、監査ログ用ドメインに白色キーのように用途別の物理キーを用い、たとえば3本中2本が揃わなければ承認できないm-of-n運用（**デュアルカストディ**、2人制御）を実現できます。また、前述した5つのロール体系は中央管理で権限方針を強制する**非任意アクセス制御**（NDAC）と**RBAC**（ロールベースアクセス制御）の典型実装であり、職務の分離（SoD）を厳格に徹底します。

### 通信プロトコルとクライアント構成

クライアントアプリケーションからLuna Network HSM 7を呼び出す際のソフトウェア階層と2種類の通信経路を図に示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/9-luna-ntls-stc.png" width="700px" alt="Thales Luna HSMにおけるNTLSとSTCの暗号境界" />
<figcaption>Thales Luna HSMにおけるNTLSとSTCの暗号境界</figcaption>
</figure>

アプリケーション層は、PKCS#11（Linux/UNIXでは`libCryptoki2_64.so`、Windowsでは`cryptoki.dll`）、JCA/JCE、CNG/KSP、OpenSSL Engineといった標準暗号APIを介してLuna Clientライブラリを呼び出します。クライアント証明書、接続先アプライアンス、HA構成、ログ出力（`CkLog2`）などの動作設定は、**Chrystoki.conf**（Windowsでは`crystoki.ini`）に集約されます。これらの設定はテキストエディタで直接編集するよりも、クライアント側管理ツールの`lunacm:>`や`vtl`、アプライアンス側SSH・REST管理インタフェースの`lunash:>`から管理することが推奨されています。

ネットワーク経路には、**NTLS**（Network Trust Link Service）と**STC**（Secure Trusted Channel）の2つのプロトコルが用意されています。NTLSはクライアントとアプライアンスの間で交換したX.509証明書による相互TLS（mTLS）を確立する方式であり、TCPポート`1792`を使用します。暗号終端はアプライアンスOS側に置かれ、そこから内部バスを経由してHSM暗号境界内のApplication Partitionへ要求が渡されます。固定IP環境やIPv6環境での運用実績が長く、高スループットなデータセンター構成に適しています。

一方のSTCは、クライアントアプリケーションとHSM暗号境界内部の個別Application Partitionとの間で、直接エンドツーエンドの暗号化・相互認証・完全性検証を行う方式です。TCPポート`5656`上で動作し、アプライアンスOS上では復号できないまま素通りするため、仮にアプライアンスOSや同一ホスト上の他コンテナが侵害されても、他Partitionとの通信内容や鍵利用コマンドを盗聴・改ざんされにくい高い保証水準を提供します。これは機器内部であっても境界を細かく区切って検証する**ゼロトラスト**と多層防御の考え方そのものです。初期セットアップ段階ではTCPポート`1792`が併用される場合もありますが、稼働時の通信境界をPartition内部まで延伸できる点がSTCの本質的な特徴です。

| 比較項目 | NTLS | STC |
| :--- | :--- | :--- |
| プロトコル・ポート | mTLS（TCP 1792） | クライアント・Partition間E2E暗号化（TCP 5656） |
| 暗号化の終端 | アプライアンスOS | HSM暗号境界内の個別Partition |
| 認証情報 | クライアント・サーバX.509証明書 | Partitionごとの専用暗号ID |
| IPv6対応 | 対応 | 構成制約あり（公式仕様を確認） |
| 適した用途 | 固定IPの高速データセンター構成 | マルチテナント共有・クラウド・高保証要件 |

なお、ホスト直結のLuna PCIe HSMではネットワーク層の代わりにPCIeバスを介して通信しますが、クライアント側のAPI層やPartition・ロール分離モデルは同じ構造を保ちます。

### NTLSとSTCのプロトコル詳細とパケット構造

#### NTLSの証明書登録とHTL・ipcheckの検証手順

NTLS（TCP 1792）は標準的なTLS 1.2 / TLS 1.3の相互認証（mTLS）を基盤とし、クライアントとアプライアンスの間でX.509証明書を事前交換したうえで通信を確立します。基本的な登録手順では、クライアント側で`vtl createCert`と`vtl addserver`を実行し、アプライアンス側（`lunash:>`）で`client register`、`client assignPartition`、および`service restart ntls`を行います。

接続要求が到達すると、NTLSサービスはデフォルトで有効な`ntls ipcheck`によって送信元IPアドレスを検証します。ホスト名でクライアント登録を行っている場合、接続時にDNS名前解決を実行し、解決されたIPと実パケットの送信元IPを比較します。したがって、クライアントとアプライアンスの間にNATが存在すると検証に失敗するため、その環境では明示的に`ntls ipcheck disable`とする必要があります。

さらに、仮想マシンやクラウド上のクライアントでは、VMディスクごとクライアント証明書が複製・流用されるリスクが残ります。これを緩和する追加検証機構が**HTL**（Host Trust Link）と**OTT**（One-Time Token）です。`lunash:>`上で`client register -requirehtl -generateott`を実行して`<client_name>.ott`を生成し、クライアント側へ転送したうえで`<appliance_host_or_ip>.ott`へリネームして`htl/`ディレクトリへ配置します。クライアント側のHTLデーモンがこの使い捨てトークンをアプライアンスと照合することで、証明書だけでは防げないクローンVMの不正接続を排除します。

Luna Appliance Software 7.8.3およびLuna HSM Client 10.6.0以降ではTLS 1.3暗号スイートに対応しており、`lunash:>`上の`sysconf tls ciphers set`で許可スイートと優先順位を制御できます。

| バージョン | 代表的な暗号スイート | 16進数ID |
| :--- | :--- | :--- |
| TLS 1.3 | `TLS_AES_256_GCM_SHA384` | `0x1302` |
| TLS 1.3 | `TLS_CHACHA20_POLY1305_SHA256` | `0x1303` |
| TLS 1.3 | `TLS_AES_128_GCM_SHA256` | `0x1301` |
| TLS 1.2 | `ECDHE-RSA-AES256-GCM-SHA384` | `0xc030` |
| TLS 1.2 | `ECDHE-RSA-AES128-GCM-SHA256` | `0xc02f` |

ネットワーク上を流れるNTLS電文をRFC 5246 / RFC 8446の**TLSレコード層**で見ると、ハンドシェイクの先頭5バイトヘッダおよびAEAD認証付きデータレコードの構造は次の通りです。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/18-luna-ntls-packet.png" width="720px" alt="NTLS（TCP 1792）のClientHelloとTLS 1.3の暗号化レコード例" />
<figcaption>上段はClientHelloの一部、下段はTLS 1.3でAES-GCMを使った場合の模式図です。</figcaption>
</figure>

上段ではセッションIDや暗号スイート一覧の長さなどを省略しています。下段の破線は改ざんを検知する範囲です。暗号化せずに認証する追加データ（AAD）は、TLSのバージョンで異なります。

| バージョン | AEADのAAD | 長さ |
| :--- | :--- | :--- |
| TLS 1.2 | シーケンス番号、種別、バージョン、暗号化前のTLSCompressedの長さ | 13バイト |
| TLS 1.3 | TLSCiphertextの種別、互換用バージョン、暗号文長（タグ込み） | 5バイト |

TLS 1.3のAES-GCMでは認証タグは16バイトです。暗号化される内容にはアプリケーションデータに加え、内側のコンテンツ種別と任意のパディングも含まれます。

```bash
# NTLS(TCP 1792)のmTLSハンドシェイク観測例
sudo tcpdump -i any -X tcp port 1792
openssl s_client -connect <luna-ip>:1792 \
  -cert /usr/safenet/lunaclient/cert/client/<client>.pem \
  -key  /usr/safenet/lunaclient/cert/client/<client>Key.pem \
  -CAfile /usr/safenet/lunaclient/cert/server/CAFile.pem
```

#### STCの鍵合意プロトコルとNIST標準暗号仕様

STC（TCP 5656）についても生のバイナリヘッダ配置自体はThales非公開ですが、暗号プロトコルの全体像は公式ドキュメントおよびLuna K7暗号モジュールのFIPS 140-2 / FIPS 140-3 Level 3セキュリティポリシーで公開されています。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/20-luna-stc-handshake.png" width="700px" alt="STCの相互認証・鍵導出（SP 800-56B/56A・SP 800-108）とE2E転送フロー" />
<figcaption>STCの相互認証・鍵導出・暗号化通信の概念図。矢印は処理の流れを示し、実際の電文数やフィールド順は示していません。</figcaption>
</figure>

事前準備では、Partitionとクライアントの双方が長期のRSA-2048ビット以上のID鍵ペアを保持し、互いの公開鍵を登録します。FW 7.7.0以降では`lunash:>`上で`partition stcidentity export`（FW 7.4.x以前は`stc partition export`）によってPartitionの公開鍵ファイル（`.pid`）を出力し、クライアント側で`lunacm:> stc partitionregister`を実行して信頼関係を作ります。

接続確立のハンドシェイクでは、登録済みRSA公開鍵を用いて一時的なDiffie-Hellmanパラメータやナンスを安全に交換します（NIST SP 800-56B鍵輸送とNIST SP 800-56A鍵合意）。これにより長期鍵が将来漏洩しても過去通信を復号されない前方秘匿性を確保します。共有秘密が得られると、両端がNIST SP 800-108カウンタモードKDFを実行し、セッション用のAES暗号化鍵（AES-128/192/256）および完全性検証鍵（HMAC-SHA-256/384/512、またはAES-GCM）を導出します。

STCが有効化されたPartitionでは、すべての**ICD**（Inter-Command Dialogue）コマンドがSTCトンネル内へカプセル化されていなければ拒否されます。仮にアプライアンスOSが侵害されて生のICDコマンドを注入された場合でも、Partition側が暗号検証段階で即座に遮断できる点がNTLSとの決定的な差です。なお、パケットにはシーケンス番号が付与され、受信側で設定可能な**Packet Replay Window**（`stc replaywindow`）と照合してリプレイ攻撃を排除します。

#### STC運用パラメータとSCP03とのプロトコル対比

Thales公式ドキュメントで規定されている主なSTC制御パラメータの既定値と範囲は次の通りです。なお、新しいファームウェアでは一部パラメータの手動変更が非推奨化・統合されているため、実機適用時は対象バージョンの仕様を確認してください。

| パラメータ | 役割 | 既定値 | 設定範囲 |
| :--- | :--- | :--- | :--- |
| `activationtimeout` | STCハンドシェイク完了までのタイムアウト | 120秒 | 1〜240秒 |
| `rekeythreshold` | セッション鍵の自動再生成閾値（百万メッセージ単位） | 400 | 0〜4000（0で無効） |
| `replaywindow` | 追跡するシーケンス番号のリプレイウィンドウ幅 | 120パケット | 100〜1000パケット |

また、FW 7.4.x以前ではアプライアンスOSとHSM SO間のローカル通信を保護するSTC Admin Channelが存在しましたが、FW 7.7.0以降は廃止され、クライアント・Partition間のSTC構成へ整理されています。

最後に、第2章のYubiHSM 2 SCP03と本章のNTLS / STCをプロトコル仕様の観点で比較します。

| 比較軸 | YubiHSM 2 SCP03（第2章） | Thales Luna NTLS（第3章） | Thales Luna STC（第3章） |
| :--- | :--- | :--- | :--- |
| 認証主体・鍵種別 | AuthKey対称鍵（FW 2.3+はECも可） | X.509証明書（＋HTL/OTT） | Partition/Client RSA-2048+ ID鍵 |
| 鍵交換・KDF規格 | GlobalPlatform SCP03 CMAC-KDF | TLS 1.2/1.3 ハンドシェイク | SP 800-56B/56A＋SP 800-108 KDF |
| 対称暗号・MAC | AES-128-CBC＋連鎖CMAC | AES-GCM / ChaCha20-Poly1305 | AES-128/192/256＋HMAC / AES-GCM |
| 暗号化の終端 | YubiHSM 2 内部 | アプライアンスOS | Partition（Luna K7）内部 |
| リプレイ防止 | 単調増加カウンタ`ctr` | TLSレコードシーケンス番号 | スライディングReplay Window |
| 自動再鍵生成 | セッション単位で手動確立 | TLS再ネゴシエーション／KeyUpdate | `rekeythreshold`による自動再鍵生成 |
| 仕様公開範囲 | 完全公開（自作可能） | 外側TLSはRFC公開、RPCは非公開 | 暗号方式・規格は公開、ヘッダは非公開 |

### Cloning DomainによるバックアップとHA構成

Key-in-Box型のLuna HSMでは、鍵を平文で取り出すのではなく、**Cloning Domain**と呼ばれる暗号的な共有境界の内側にある別Partitionへ暗号化複製（クローニング）することでバックアップと冗長化を行います。Cloning Domainは、Password認証のHSMでは共有文字列、PED認証のHSMでは赤色のDomain PED Keyによって表現されます。

バックアップ専用機であるLuna Backup HSMや別筐体のLuna Network HSMが同じCloning Domainに所属していれば、Partition内の鍵を暗号化したまま安全に複製・復元できます。ファームウェア7.8.0以降では**Extended Domain Management**が導入されており、Partition Policy 44を有効にすることで1つのPartitionに対して最大3つのCloning Domainを割り当てられます。これにより、Password認証機とPED認証機の混在環境やドメイン移行時の相互運用性が改善されています。

可用性を高める構成としては、複数のLuna Partitionをクライアント側から1つの仮想トークンとして束ねる**HA Group**があります。Chrystoki.conf上でHA Groupを定義すると、Luna Clientライブラリが自動的に各メンバPartitionへ負荷分散を行い、1台のアプライアンスが停止しても稼働中のPartitionへ**フェイルオーバー**します。これにより単一障害点（SPOF）を排除して可用性を維持し、Backup HSMと組み合わせて鍵復旧やBC/DRの回復型コントロールを構成できます。すべてのメンバが同一のCloning Domainを共有していれば、新規作成した鍵もHA Group内の他Partitionへ同期できます。

### 独立Auditorロールによる監査ログ

Luna Network HSM 7の監査ログは、HSM SOやPartition SOとは完全に独立したAuditorロール（`lunash:>`上の`audit`ユーザ、`lunacm:>`上の`Auditor`）がファームウェアレベルで管理します。鍵管理権限を持つ管理者が自ら監査ログを改ざん・隠蔽できない職務分離が徹底されています。

各監査ログレコードには、HSM内部の**Audit Logging Secret**を用いたHMAC（SHA-256またはSHA-512）が付与されます。これにより、ログの追記順序の改変や一部エントリの削除をメッセージ完全性コントロール（MIC）として暗号学的に検出でき、アカウンティング、否認防止、説明責任を強化します。なお、すべての暗号演算を毎回記録するとHSMの処理性能を圧迫するため、対称鍵・非対称鍵の初回利用のみを記録するオプション（`-first`や`-symfirst`）のように、監査粒度とスループットを調整する仕組みが用意されています。

生成したログファイルを別のLuna HSMや検証環境で検証する場合、検証側のHSMはログ生成側と同じ認証方式および同じ監査用Cloning Domainで初期化されている必要があります。そのうえで、ログ生成側から`audit export file <filename>`コマンドでラップ済み秘密ファイル（`.lws`）を書き出し、SFTP等で安全に検証側へ転送してインポートすることで、オフライン環境でもHMACの正当性を検証できます。

### PythonによるThales Luna HSM呼び出し例

本節のサンプルはThales Luna公式ドキュメントおよび`python-pkcs11`のAPI仕様に基づいて構成したものであり、Luna実機での動作確認は行っていません。クライアント側設定ファイル（`/etc/Chrystoki.conf`）の抜粋は次の通りです。

```ini
Chrystoki2 = {
  LibUNIX64 = /usr/safenet/lunaclient/lib/libCryptoki2_64.so;
}
LunaSA Client = {
  NetClient = 1;
  ServerName00 = luna-hsm.internal;
  ServerPort00 = 1792;
  ServerHtl00 = 0;
  ClientCertFile = /usr/safenet/lunaclient/cert/client/app01.pem;
  ClientPrivKeyFile = /usr/safenet/lunaclient/cert/client/app01Key.pem;
  ServerCAFile = /usr/safenet/lunaclient/cert/server/CAFile.pem;
}
```

ここではPassword認証のPartitionで、Crypto Officer（CO）としてテスト用の鍵ペアを生成して署名します。`python-pkcs11` 0.10.1で`user_pin`だけを指定すると、ユーザ種別は`CKU_USER`になります。LunaではこれがCOに対応します。PINはAuthKey IDを付けずにCOのパスワードを渡します。

```python
import os
import pkcs11
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec
from pkcs11 import Attribute, KeyType, Mechanism
from pkcs11.util.ec import (
    encode_ec_public_key,
    encode_ecdsa_signature,
    encode_named_curve_parameters,
)

# Thales Luna 固有: 設定ファイル配置先・共有ライブラリ・Partitionラベル・PIN書式
os.environ.setdefault("ChrystokiConfigurationPath", "/etc")
lib = pkcs11.lib("/usr/safenet/lunaclient/lib/libCryptoki2_64.so")

# Partitionラベル（またはHA Groupの仮想トークンラベル）を指定
token = lib.get_token(token_label="app-part-01")
co_pin = os.environ["LUNA_CO_PIN"]

# 以下は第2章と共通の PKCS#11 署名・検証処理
msg = b"Thales Luna HSM PKCS#11 sample payload"
with token.open(rw=True, user_pin=co_pin) as session:
    created = []
    try:
        ec_params = session.create_domain_parameters(
            KeyType.EC,
            {Attribute.EC_PARAMS: encode_named_curve_parameters("secp256r1")},
            local=True,
        )
        # このセッションでのみ使うテスト鍵を生成
        pub, priv = ec_params.generate_keypair(label="luna-demo-p256", store=False)
        created.extend([priv, pub])

        raw_sig = priv.sign(msg, mechanism=Mechanism.ECDSA_SHA256)
        ext_pub = serialization.load_der_public_key(encode_ec_public_key(pub))
        assert isinstance(ext_pub, ec.EllipticCurvePublicKey)
        ext_pub.verify(encode_ecdsa_signature(raw_sig), msg, ec.ECDSA(hashes.SHA256()))
        print("Luna ECDSA P-256 sign + external verify OK")
    finally:
        for obj in created:
            obj.destroy()
```

#### CUで既存の鍵を使う場合

本番の署名アプリケーションにはCOの認証情報を渡さず、COがあらかじめ作成した署名鍵をCUから利用します。LunaのCUログインにはユーザ種別`CKU_CRYPTO_USER`を指定できるクライアントが必要です。上の例でPINだけをCU用に差し替えてもロールは切り替わりません。

次はCUでログイン済みのセッションを受け取る例です。鍵のラベルはPartition内で一意になるように設定します。

```python
from pkcs11 import KeyType, Mechanism, ObjectClass

def sign_with_cu(session, msg):
    key = session.get_key(
        object_class=ObjectClass.PRIVATE_KEY,
        key_type=KeyType.EC,
        label="app-signing-p256",
    )
    return key.sign(msg, mechanism=Mechanism.ECDSA_SHA256)
```

#### TLSレコードの観察

実機がなくても、Python標準ライブラリの`ssl.MemoryBIO`を使えばTLS ClientHelloの16進数ダンプをローカルで生成し、RFC標準のTLSレコード構造を観察できます。

```python
import ssl, struct

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE
ctx.minimum_version = ssl.TLSVersion.TLSv1_2
ctx.maximum_version = ssl.TLSVersion.TLSv1_3

out_bio = ssl.MemoryBIO()
tls_obj = ctx.wrap_bio(ssl.MemoryBIO(), out_bio, server_hostname="luna-hsm.internal")
try:
    tls_obj.do_handshake()
except ssl.SSLWantReadError:
    pass

raw = out_bio.read()
rec_type, rec_ver, rec_len = struct.unpack("!BHH", raw[:5])
print(f"Record header : {raw[:5].hex(' ')} (type=0x{rec_type:02x}, ver=0x{rec_ver:04x}, len={rec_len})")
print(f"Handshake hdr : {raw[5:9].hex(' ')} (ClientHello)")
print(f"ClientVersion : {raw[9:11].hex(' ')}")
print(f"ClientRandom  : {raw[11:43].hex(' ')}")
```

NTLS接続先が用意できている環境では、`ssl.SSLContext`へクライアント証明書・秘密鍵・CA証明書をロードし、`socket.create_connection((host, 1792))`をラップすることで、ネゴシエートされたTLSバージョンと暗号スイート（`TLS_AES_256_GCM_SHA384`など）をプログラムから検査できます。

### YubiHSM 2との設計思想の対比

第2章のYubiHSM 2と本章のThales Luna Network HSM 7を比較すると、同じHSM共通理論の上にありながら、想定する運用規模と信頼境界の違いが設計へ明確に表れています。

| 比較軸 | YubiHSM 2（第2章） | Thales Luna Network HSM 7（第3章） |
| :--- | :--- | :--- |
| 論理分離の単位 | Domain（1〜16のビットマスク） | Application Partition（独立仮想HSM） |
| アクセス制御モデル | AuthKeyと64ビットCapabilityの積集合 | RBAC（HSM SO / PO / CO / CU / Auditor） |
| 権限昇格の抑止 | Delegated Capabilityによる上限指定 | HSM SOからの鍵隔離・職務分離ロール |
| 認証方式 | 対称認証鍵（SCP03） | PasswordまたはPED多要素クォーラム |
| 転送路と保護 | USB Bulk / HTTP Connector＋SCP03 | NTLS（TCP 1792）またはSTC（TCP 5656） |
| バックアップ・HA | AES-CCM Object Wrap（外部ファイル化） | Cloning Domain＋Backup HSM / HA Group |
| 監査ログの仕組み | 62件循環バッファ・SHA-256連鎖・Force Audit | 独立Auditorロール・HMAC-SHA256/512連鎖 |
| 主な導入形態 | エッジ・単一ホスト直結・小規模検証 | データセンター共有・高保証マルチテナント |

YubiHSM 2は、最大256個、合計126 KBまでのオブジェクトを保管でき、Capabilityベースの柔軟なアクセス制御とSCP03セッション暗号化を実現しています。これに対しThales Luna HSM 7は、大規模組織での職務分離と高可用性を前提として、HSM SO・PO・CO・CU・Auditorの5ロール分離、Partition終端のSTCチャネル、Cloning DomainによるHA同期を組み込んでいます。

第4章では、同じくオンプレミスのエンタープライズHSMでありながらKey-in-Boxとは対照的なSecurity Worldモデルを採用するEntrust nShieldを取り上げます。

### 参考資料

- [Thales Luna Network HSM 7 Documentation](https://thalesdocs.com/gphsm/luna/7/docs/network/)
- [OASIS PKCS#11 Base Specification v3.0](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html)
- [Luna Network HSM 7 SDK Reference](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/PDF_Network/SDK%20Reference.pdf)
- [Luna Partition Roles](https://www.thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_partition/partition_roles/partition_roles.htm)
- [RFC 5246 — TLS 1.2](https://www.rfc-editor.org/rfc/rfc5246.html)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [Thales — Initializing Crypto Officer and Crypto User Roles](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_partition/partition_roles/init_co_cu.htm)
- [YubiHSM 2 — Core Concepts](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html)
