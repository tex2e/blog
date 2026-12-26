---
layout:        book
title:         "4. Entrust nShieldの内部モデルと通信プロトコル"
menutitle:     "4. HSM入門/Entrust nShieldの内部モデルと通信プロトコル"
type:          Book Chapter
description:   "Entrust nShieldのSecurity WorldとKey Blob、ACS・OCSクォーラム認証、hardserverとimpath通信、CodeSafe、Syslog署名付き監査ログを解説します。"
tags:          [crypto, hsm, entrust-nshield, pkcs11, protocol]
status:        stable
stale_after:   2027-12-23T00:00:00Z
generated:
  by:          antigravity/gemini
  at:          2026-12-23T15:10:00Z
sources:
  - id:        entrust-nshield-docs
    resource:  https://nshielddocs.entrust.com/
    title:     "Entrust nShield Documentation"
  - id:        pkcs11-spec
    resource:  https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html
    title:     "OASIS PKCS#11 Cryptographic Token Interface Base Specification v3.0"
  - id:        nshield-p11
    resource:  https://nshielddocs.entrust.com/security-world-docs/v13.9.6/pkcs-11-reference-guide-for-nshield-security-world-v13-9-6.pdf
    title:     "nShield PKCS #11 Reference Guide v13.9.6（第7・8章）"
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
section_number: 4
sections:
  - [./1-hsm-architecture, "HSMの基礎理論と共通アーキテクチャ"]
  - [./2-yubihsm, "YubiHSM 2の内部モデルと実装・運用"]
  - [./3-thales-luna, "Thales Luna HSMの内部モデルと通信プロトコル"]
  - [./4-entrust-nshield, "Entrust nShieldの内部モデルと通信プロトコル"]
  - [./5-aws-cloudhsm, "AWS CloudHSMの内部モデルと通信プロトコル"]
---

### 共通理論とEntrust nShieldの対応関係

第3章では鍵をPartition内に閉じ込めるKey-in-Box型のThales Luna HSM 7を確認しました。本章ではこれと対照的な鍵中心アーキテクチャであるSecurity Worldを採用するEntrust nShieldの内部モデルと通信プロトコルを解説します。なお、本章の記述はEntrust公式ドキュメント（nShield Documentation）に基づいて整理したものであり、実機モジュールでの動作確認は行っていません。

第1章のHSM共通概念をEntrust nShieldへ対応づけると、次の構成になります。

| 共通概念（第1章） | Entrust nShieldの実装 | 概要 |
| :--- | :--- | :--- |
| 論理分離の区画 | Security World / ACS・OCS保護領域 | 論理信頼境界とスマートカード集合による鍵の保護 |
| ロール・ACL | k-of-n クォーラム認証・nCore ACL | 管理用ACSと鍵利用用OCSによる多人数承認制御 |
| 鍵保管領域 | 外部暗号化ファイル（Key Blob） | Security World Master Keyで保護しホストやRFSへ保管 |
| 通信チャネル | hardserver＋impath（TCP 9004） | 認証・暗号化されたモジュール間／クライアント間経路 |
| 内部コード実行 | CodeSafe（SEE） | 耐タンパ暗号境界内での署名済みC/C++コード実行 |
| 監査機能 | 署名付き監査ログ（Syslog UDP 514） | 管理操作・鍵ライフサイクル・鍵利用を暗号署名して送信 |

Entrust nShieldには、ネットワークアプライアンス型のnShield Connect、PCIeカード型のnShield Solo、USB接続型のnShield Edge、クラウド提供型のnShield as a Serviceがあります。いずれも同じSecurity Worldソフトウェアスタックを共有しており、複数形態のHSMを同一の信頼境界へ混在させることが可能です。

### Security Worldとカードセット認証モデル

Entrust nShieldの最大の特徴は、個々のアプリケーション鍵をHSM内部の不揮発メモリではなく、暗号化された外部ファイルとして保管するSecurity World設計です。図にスマートカード認証、HSM暗号境界、外部ストレージの関係を示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/10-nshield-security-world.png" width="700px" alt="Entrust nShieldのSecurity Worldと外部Key Blob保管モデル" />
<figcaption>Entrust nShieldのSecurity Worldと外部Key Blob保管モデル</figcaption>
</figure>

すべての鍵保護の起点となるのが、耐タンパ筐体内部に保持されるSecurity World Master Keyです。これは外部ファイルを保護するルート鍵暗号化鍵（KEK）として機能します。各アプリケーション鍵は暗号化された**Key Blob**としてホストのファイルシステム上に保管され、暗号演算が必要なときにHSMへロードされて暗号境界内部で復号・利用されます。この構造により、HSM本体のメモリ容量に縛られない鍵数の拡張や、通常のファイルバックアップに近い運用による柔軟な災害復旧（DR）と鍵復旧が可能になります。

管理権限と鍵利用権限は、スマートカード集合によるk-of-nの**クォーラム認証**で厳格に分離されます。Security World自体の作成、災害復旧、モジュール追加といった最高レベルの管理操作には**ACS**（Administrator Card Set）の閾値枚数が必要です。一方、特定アプリケーションの鍵のロードや利用を認可するには**OCS**（Operator Card Set）を用います。たとえば3枚中2枚のOCSカードが提示されなければ鍵が復号されないように設定でき、デュアルカストディと職務の分離（SoD）を通じて単独管理者による不正利用を防止できます。

複数台のサーバやHSMでSecurity Worldを共有する場合は、**RFS**（Remote File Server）と呼ばれる専用ホストを配置します。RFSがSecurity Worldの構成情報、モジュール一覧、ACL、暗号化済みKey Blobのマスターコピーを保持し、各クライアントホストはRFSと同期することで同一の信頼状態を維持します。

| 構成要素 | 主な役割 | 保管・提示場所 |
| :--- | :--- | :--- |
| Security World Master Key | すべてのKey Blobを保護するルート鍵 | nShield HSM暗号境界内 |
| Key Blob | 暗号化されたアプリケーション鍵ファイル | ホストまたはRFS上 |
| ACS | Security Worldの作成・管理・復旧の承認 | 物理スマートカード集合（k-of-n） |
| OCS | 個別アプリケーション鍵のロード・利用認可 | 物理スマートカード集合（k-of-n） |
| RFS | 構成情報・ACL・Key Blobのマスター同期 | ネットワーク上の管理サーバ |

### hardserverとimpath通信プロトコル

クライアントホストからnShield HSMを呼び出す際のソフトウェア階層と主要なネットワークポートを図に示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/11-nshield-hardserver-impath.png" width="700px" alt="Entrust nShieldにおけるhardserverとimpath通信経路" />
<figcaption>Entrust nShieldにおけるhardserverとimpath通信経路（ネットワーク型の構成例）</figcaption>
</figure>

アプリケーション層はPKCS#11、JCA/JCE、Microsoft CAPI/CNGといった標準暗号API、あるいはEntrust固有のネイティブAPIである**nCore**を呼び出します。nCoreを利用すると、標準APIでは扱いにくい鍵単位の細かなACL定義やカスタムKey Blob操作へ直接アクセスできます。

API呼び出しを受け取るのが、クライアントホスト上で常駐動作する**hardserver**デーモンです。hardserverはローカルアプリケーションからの要求をルーティングし、nShieldモジュールとのセッションやチャネル管理を担います。nShield HSMとhardserver、またはRFSとの間のネットワーク通信には、認証と暗号化を施した**impath**プロトコル（TCPポート`9004`）が用いられます。これにより、ネットワーク経路上の中間者攻撃、マスカレード攻撃、リプレイ攻撃を防ぎつつ、非有人HSMから有人ホスト上のリモートオペレータ環境へカード提示を中継する構成にも対応できます。

代表的なデフォルトポートの役割を整理します。

| ポート | プロトコル | 用途 |
| :--- | :--- | :--- |
| `9000` / `9001` | TCP | Javaアプリ等からのローカル接続（9000は一般用、9001は特権用） |
| `9004` | TCP | hardserver間のimpath通信（RFS同期・リモートオペレータ等） |
| `9005` | TCP | Remote Administration Service接続 |
| `514` | UDP（既定） | SIEM・Syslogサーバへの署名付き監査ログ送信 |

### impathプロトコルとKey Blobの構造

TCPポート`9004`上で動作するimpath（intermodule path）は、Entrust独自のバイナリセキュアトランスポートです。通信の双方はハードウェア保護されたモジュール鍵や**nToken**で相互認証を行い、エフェメラルDiffie-Hellman（たとえば`DHPrime3072Ex`グループ）でセッション鍵を確立します。その内側で、`nCore`APIがマーシャリングしたコマンド構造体（`M_Command` / `M_Reply`）や多倍長整数（bignum）を、シーケンス番号・暗号化・MAC付きのフレームへ包んで送受信します。

なお、Entrustは`impath`のパケットヘッダや`M_Command`のバイナリ配置（`NFastApp_Marshal*`の内部ワイヤ形式）を公開していません。YubiHSM 2のSCP03やNTLSのTLSレコード層とは異なり、公開資料だけで独自クライアントを実装することは想定されておらず、`libcknfast.so`（PKCS#11）や`nfast`ライブラリ経由での利用が前提となります。

一方、外部ファイルとして保存されるKey Blobの配置構造は運用上重要です。Linux環境では通常`/opt/nfast/kmdata/local/`（環境変数`NFAST_HOME`配下の**kmdata**ディレクトリ）に次のファイル群が置かれます。

| ファイル名パターン | 格納内容 |
| :--- | :--- |
| `world` | Security World全体の構成情報・マスターパラメータ |
| `module_<ESN>` | 各nShieldモジュールの識別・信頼情報 |
| `card_<ID>` / `cards_<hash>` | ACS・OCSカードセットのメタデータ |
| `key_pkcs11_uc<ID>` | PKCS#11経由で作成された暗号化済みKey Blob（鍵本体＋ACL＋メタデータ） |

各Key Blobの内部には、暗号化された鍵本体に加えてACLと属性メタデータが同梱され、Security World Master KeyまたはOCS鍵によって暗号化と完全性保護が施されています。また、PKCS#11ライブラリ`libcknfast.so`には**Security Assurance Mechanism**（SAM）が組み込まれており、平文鍵の不用意なエクスポートなど安全でない鍵操作をライブラリ層でも遮断します。

制御トラフィック（TCP 9004）はimpathで暗号化されていますが、SIEMへ送出されるSyslog監査ログ（UDP 514）はテキスト形式で観測できます。

```bash
# impath(TCP 9004)の暗号化フレームと監査Syslog(UDP 514)の分離観測
sudo tcpdump -i any -X tcp port 9004
sudo tcpdump -i any -A udp port 514
```

### CodeSafeによる暗号境界内の任意コード実行

通常のHSMは署名や復号など固定の暗号コマンドのみを実行しますが、Entrust nShieldは**CodeSafe**と呼ばれる拡張機能によって、開発者が作成した任意のC/C++プログラムを耐タンパハードウェア内部で直接実行できます。

この実行環境は**SEE**（Secure Execution Engine）と呼ばれ、ホストOSから隔離されたサンドボックスとして動作します。一般的なOSやアプリケーションの特権境界を示す**リングモデル**（リング0のOS・カーネルからリング3のアプリケーションまで）の外側にある専用ハードウェア上で動作するため、ホストOSのリング0が侵害された場合でも、SEE内に配置した機密ロジックや中間データの機密性と完全性を保護できます。

### PythonによるEntrust nShield呼び出し例

次の例はLinux上の`libcknfast.so`で、カード1枚で認証できる1-of-NのOCSを使います。カードをリーダーに挿入し、トークンラベルとパスフレーズを実際の設定に合わせてください。実機での動作確認は行っていません。

前節の2-of-3のように複数枚が必要な場合、ロードシェアリングモード（`CKNFAST_LOADSHARING=1`）では、先に`preload`で必要枚数のカードを提示して論理トークンをロードします。その環境を引き継いでPythonを起動します。パスフレーズの検証は`preload`時に行われるため、後続の`token.open()`でPINを渡してもカードの再認証にはなりません。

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

# Entrust nShield 固有: NFAST_HOME/CKNFAST_* 環境変数・共有ライブラリ・OCSトークン・PIN
os.environ.setdefault("NFAST_HOME", "/opt/nfast")
os.environ.setdefault("CKNFAST_LOADSHARING", "1")
# モジュール保護鍵（Softcard/OCSなし）を使う構成では次の環境変数が併用される
# os.environ["CKNFAST_FAKE_ACCELERATOR_LOGIN"] = "1"

lib = pkcs11.lib("/opt/nfast/toolkits/pkcs11/libcknfast.so")
token = lib.get_token(token_label="app-ocs-token")
ocs_pin = os.environ["NSHIELD_OCS_PIN"]

# 以下は第2章と共通の PKCS#11 署名・検証処理
msg = b"Entrust nShield PKCS#11 sample payload"
with token.open(rw=True, user_pin=ocs_pin) as session:
    created = []
    try:
        ec_params = session.create_domain_parameters(
            KeyType.EC,
            {Attribute.EC_PARAMS: encode_named_curve_parameters("secp256r1")},
            local=True,
        )
        # store=True で kmdata/local/ 配下に暗号化Key Blobファイルとして永続化される
        pub, priv = ec_params.generate_keypair(label="nshield-demo-p256", store=False)
        created.extend([priv, pub])

        raw_sig = priv.sign(msg, mechanism=Mechanism.ECDSA_SHA256)
        ext_pub = serialization.load_der_public_key(encode_ec_public_key(pub))
        assert isinstance(ext_pub, ec.EllipticCurvePublicKey)
        ext_pub.verify(encode_ecdsa_signature(raw_sig), msg, ec.ECDSA(hashes.SHA256()))
        print("nShield ECDSA P-256 sign + external verify OK")
    finally:
        for obj in created:
            obj.destroy()
```

### 署名付き監査ログと他製品との対比

nShield HSMは、管理操作、鍵ライフサイクルイベント、および設定に応じた鍵利用イベントに対して暗号署名を付与した監査ログを生成します。転送経路としては標準的なSyslogが採用されており、hardserver設定ファイルの`[auditlog_settings]`セクション（`auditlog_addr`、`auditlog_port`）を指定して、イベントを集約・相関分析する**SIEM**（Security Information and Event Management）や外部ログ収集サーバへ監査証跡をリアルタイム送信します。これによりアカウンティングと説明責任を継続的に確保できます。既定ではUDPポート`514`が使用されますが、制御トラフィック用のTCPポート`9004`とは完全に分離されています。

第2章のYubiHSM 2および第3章のThales Luna HSM 7と比較した位置づけは次の通りです。

| 比較軸 | YubiHSM 2（第2章） | Thales Luna HSM 7（第3章） | Entrust nShield（第4章） |
| :--- | :--- | :--- | :--- |
| 論理分離の単位 | Domain（1〜16） | Application Partition | Security World / ACS・OCS保護領域 |
| 鍵の保管思想 | 本体メモリ（最大256個・合計126 KB） | Key-in-Box（Partition内保管） | 外部暗号化Key Blob＋RFS同期 |
| 認証・承認方式 | 対称AuthKey（SCP03） | Password / PEDクォーラム | ACS / OCSスマートカード（k-of-n） |
| 転送路と保護 | USB Bulk / HTTP＋SCP03 | NTLS（1792） / STC（5656） | hardserver＋impath（TCP 9004） |
| 任意コード実行 | 非対応 | Functionality Modules | CodeSafe（SEE） |
| 監査ログ転送 | 内蔵62件バッファ取得 | Auditor管理HMAC連鎖ログ | 署名付きSyslog（UDP 514） |

第5章では、オンプレミス機器を自社運用しないクラウドネイティブ型の代表として、AWS CloudHSMの内部モデルと通信プロトコルを整理し、4製品全体を総合比較します。

### 参考資料

- [Entrust nShield Documentation](https://nshielddocs.entrust.com/)
- [OASIS PKCS#11 Base Specification v3.0](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html)
- [nShield PKCS #11 Reference Guide v13.9.6（第7・8章）](https://nshielddocs.entrust.com/security-world-docs/v13.9.6/pkcs-11-reference-guide-for-nshield-security-world-v13-9-6.pdf)
- [YubiHSM 2 — Core Concepts](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html)
