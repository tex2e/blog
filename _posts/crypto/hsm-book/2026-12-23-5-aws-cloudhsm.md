---
layout:        book
title:         "5. AWS CloudHSMの内部モデルと通信プロトコル"
menutitle:     "5. HSM入門/AWS CloudHSMの内部モデルと通信プロトコル"
type:          Book Chapter
description:   "AWS CloudHSMのクラスタとENI構成、IAMとHSMユーザの職務分離、Client SDK 5と二重TLS、CloudWatch監査ログを解説し、4製品を総合比較します。"
tags:          [crypto, hsm, aws-cloudhsm, pkcs11, protocol]
status:        stable
stale_after:   2027-12-23T00:00:00Z
generated:
  by:          antigravity/gemini
  at:          2026-12-23T15:15:00Z
sources:
  - id:        aws-cloudhsm-start
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started.html
    title:     "Getting started with AWS CloudHSM (AWS Documentation)"
  - id:        aws-cloudhsm-users
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-users.html
    title:     "Users in AWS CloudHSM (AWS Documentation)"
  - id:        pkcs11-spec
    resource:  https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html
    title:     "OASIS PKCS#11 Cryptographic Token Interface Base Specification v3.0"
  - id:        cluster-sync
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/cluster-synchronization.html
    title:     "AWS CloudHSM cluster synchronization"
  - id:        key-sync
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/concepts-key-sync.html
    title:     "AWS CloudHSM key concepts"
  - id:        e2e
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/client-end-to-end-encryption.html
    title:     "AWS CloudHSM client end-to-end encryption"
  - id:        mtls
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started-setup-mtls.html
    title:     "Set up mutual TLS between client and AWS CloudHSM"
  - id:        rfc8446
    resource:  https://www.rfc-editor.org/rfc/rfc8446.html
    title:     "RFC 8446 — TLS 1.3"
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
section_number: 5
sections:
  - [./1-hsm-architecture, "HSMの基礎理論と共通アーキテクチャ"]
  - [./2-yubihsm, "YubiHSM 2の内部モデルと実装・運用"]
  - [./3-thales-luna, "Thales Luna HSMの内部モデルと通信プロトコル"]
  - [./4-entrust-nshield, "Entrust nShieldの内部モデルと通信プロトコル"]
  - [./5-aws-cloudhsm, "AWS CloudHSMの内部モデルと通信プロトコル"]
---

### 共通理論とAWS CloudHSMの対応関係

第2章から第4章では、USB接続型およびオンプレミス設置型のHSMを確認しました。最終章となる本章では、クラウド上のマネージド専有HSMであるAWS CloudHSMの内部モデルと通信プロトコルを解説し、最後に4製品全体を横断比較します。なお、本章の記述はAWS公式ドキュメント（AWS CloudHSM User Guide）に基づいて整理したものであり、実クラスタでの動作確認は行っていません。

第1章のHSM共通概念をAWS CloudHSMへ対応づけると、次の構成になります。

| 共通概念（第1章） | AWS CloudHSMの実装 | 概要 |
| :--- | :--- | :--- |
| 論理分離の区画 | CloudHSMクラスタ（専有HSM群） | 顧客専用の単一テナントHSMをマルチAZで束ねる構成 |
| ロール・ACL | HSMユーザ（CO / CU / PRECO / AU） | コントロールプレーンのIAMとは分離したデータプレーン権限 |
| 鍵保管領域 | クラスタ内HSM＋自動同期 | 永続鍵を自動同期。セッション鍵は作成先のHSMのみ |
| 通信チャネル | Client SDK 5＋二重TLS | ホスト層とHSMファームウェア層の2段TLSでE2E暗号化 |
| バックアップ・HA | 自動暗号化バックアップ・マルチAZ | 最低24時間ごとおよび構成変更時の自動バックアップ |
| 監査機能 | CloudWatch Logs（必須・無効化不可） | クラスタ単位のロググループとHSM単位のログストリーム |

AWS CloudHSMは**パブリッククラウド**上における**責任の分担**（共有責任モデル / Shared Responsibility）を明確に体現したサービスです。ハードウェアの保守、冗長化、バックアップ基盤の維持といったコントロールプレーンはAWSが管理しますが、データプレーン上の暗号鍵、ユーザ認証情報、および平文データにはAWSの運用者であってもアクセスできない設計になっています。

### クラスタ構成とVPC・ENIネットワーク境界

AWS CloudHSMは1台以上の専有HSMを束ねた**CloudHSMクラスタ**として稼働します。顧客VPC、AWS管理VPC、バックアップおよびログ基盤の接続関係を図に示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/12-cloudhsm-cluster-vpc.png" width="700px" alt="AWS CloudHSMクラスタと顧客VPC・ENIの接続構造" />
<figcaption>AWS CloudHSMクラスタと顧客VPC・ENIの接続構造。HSM間の自動同期は永続鍵が対象です。</figcaption>
</figure>

物理HSMインスタンス自体はAWSが管理する分離VPC上に配置されます。クラスタにHSMを追加すると、顧客VPC内の指定サブネットへ**ENI**（Elastic Network Interface）が自動的に作成され、EC2等のクライアントアプリケーションはVPC内のプライベートIP経由でそのENIへ通信します。複数Availability Zone（AZ）へHSMを分散配置することで、単一障害点（SPOF）を排除し、単一AZ障害時のフェイルオーバーと負荷分散によって高い可用性を維持します。

クラスタ内の同期は、対象によって仕組みが異なります。

| 対象 | 同期の仕組み |
| :--- | :--- |
| トークン鍵（永続鍵） | クライアントが複製し、不整合があればサービス側でも再同期する |
| セッション鍵 | 作成先のHSMにだけ存在し、他のHSMへは複製されない |
| HSMユーザ | CloudHSM CLIが各HSMに変更を試みる。一部で失敗してもサービス側で自動修復されない |

ユーザを変更した後は、CloudHSM CLIの`user list`でHSM間に不整合がないか確認します。新しいHSMを追加する際は既存のHSMのバックアップから鍵・ユーザ・ポリシーが復元されます。これは運用中のユーザ変更とは別の処理です。

クラスタの有効化時、HSMの追加・削除時、および少なくとも24時間に1回、暗号化バックアップが自動取得されます。

### HSMユーザロールとIAMの職務分離

AWS CloudHSMを設計する際に最も重要なポイントは、AWS IAMとHSM内部のユーザ管理が完全に別レイヤーであるという点です。IAMはクラスタの作成・削除・バックアップ管理といったコントロールプレーン操作のみを制御します。鍵の生成や署名といったデータプレーン操作には、HSMモジュールへ直接ログインする専用ユーザロールを用います。

| ロール | 対象レイヤー | 主な権限 |
| :--- | :--- | :--- |
| AWS IAM | コントロールプレーン | クラスタ作成・削除、HSM増減、バックアップ操作 |
| PRECO | HSMデータプレーン（初期のみ） | 初回クラスタ有効化時の一時的なCOロール |
| Crypto Officer（CO） | HSMデータプレーン | HSMユーザ作成・削除、パスワード変更、M-of-Nクォーラム設定 |
| Crypto User（CU） | HSMデータプレーン | 鍵の作成・インポート・エクスポート・削除、暗号演算 |
| AU | HSM内部処理 | クラスタ内同期用のAppliance User |

**PRECO**（Pre-Crypto Officer）はクラスタ初期化直後にのみ存在する一時ユーザであり、パスワードを変更することで通常のCrypto Officerへ遷移します。**AU**（Appliance User）はクラスタ内部の同期処理に使われる特殊ロールです。コントロールプレーンとデータプレーンを分ける構成は職務の分離（SoD）と特権アカウント管理の基本であり、COが提供するM-of-Nクォーラム認証によってデュアルカストディも強制できます。運用中は権限のクリープを防ぐため、定期的なHSMユーザの棚卸しが欠かせません。

ここで第3章のThales Luna HSM 7との重要な用語差に注意してください。Thales Luna HSMではCrypto Officer（CO）が鍵管理を行い、Crypto User（CU）は既存鍵での暗号演算と公開オブジェクトの作成ができます。一方AWS CloudHSMでは、COはあくまでユーザ管理・クォーラム設定に専念し、CUが鍵管理と暗号演算の両方を担います。同じ名称のロールでも権限境界が異なるため、製品をまたいだ設計時には必ず一次資料で確認する必要があります。

### Client SDK 5と二重TLSによる通信プロトコル

クライアントアプリケーションとAWS CloudHSMクラスタ間の通信階層を図に示します。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/13-cloudhsm-e2e-tls.png" width="700px" alt="AWS CloudHSMにおけるClient SDK 5と二重TLSの暗号境界" />
<figcaption>AWS CloudHSMにおけるClient SDK 5と二重TLSの暗号境界</figcaption>
</figure>

現在の標準クライアントである**Client SDK 5**は、旧SDK 3で必要だったローカル常駐デーモンを不要にしたデーモンレス構造です。アプリケーションはClient SDK 5が提供するPKCS#11 v2.40ライブラリ、JCE、KSP、またはOpenSSL Engineを介してクラスタへ接続します。

まずクライアントは、HSMをホストするAWSサーバの証明書を検証し、外側のTLS接続を確立します。次に、顧客のCAが署名したクラスタ証明書をCAのルート証明書（`customerCA.crt`）で検証し、HSMとの間に内側の暗号化チャネルを確立します。図の2本の矢印はそれぞれの暗号化の終端を示します。クライアント側の「クラスタ証明書」の欄は、クラスタ証明書を検証するためのCA証明書を指します。AWSホスト層が外側のTLSを終端しても、内側の通信内容は復号できません。

`hsm2m.medium`では、内側の接続でHSMがクライアント証明書も検証する相互TLS（mTLS）を設定できます。クラスタでmTLSを強制すると、信頼された証明書を提示するクライアントだけが接続できます。接続後の鍵操作には別途CUの認証が必要です。

### 二重TLSプロトコルとパケット構造

Client SDK 5からHSMクラスタのENIへ接続する際は、セキュリティグループでTCPポート`2223`〜`2225`を双方向許可する必要があります。接続先ENIのIPアドレス一覧やクラスタCA証明書パス（`customerCA.crt`）は、`configure-pkcs11`コマンドが生成する`/opt/cloudhsm/etc/cloudhsm-pkcs11.cfg`（JSON形式）に保持されます。

下図では、**二重TLS**の保護範囲を説明するために、両層ともTLS 1.3とAES-GCMを使用すると仮定しています。実際のCloudHSMのパケットを採取したものではありません。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/19-cloudhsm-tls-in-tls.png" width="720px" alt="AWS CloudHSMの二重TLS（TLS-in-TLS）の模式図（TLS 1.3・AES-GCMを仮定）" />
<figcaption>二重TLSの模式図。内側のレコードを外側のアプリケーションデータとして運ぶ例です。</figcaption>
</figure>

この例では各層で5バイトのレコードヘッダをAADとし、16バイトの認証タグを検証します。内側のレコードが複数の外側レコードに分かれる場合もあります。図では各層の内側のコンテンツ種別やパディングを省略しています。TLS 1.2のAEADとの違いは第3章で説明した通りです。

### PythonによるAWS CloudHSM呼び出し例

本節のサンプルはAWS CloudHSM公式ドキュメント（Client SDK 5 / `boto3`）および`python-pkcs11`のAPI仕様に基づいて構成したものであり、実クラスタでの動作確認は行っていません。

まずコントロールプレーン側を`boto3`（`cloudhsmv2`クライアント）で照会し、クラスタ内の各HSMのAZ・ENIプライベートIP・バックアップ状態を確認する例を示します。

```python
import boto3

client = boto3.client("cloudhsmv2")
clusters = client.describe_clusters()["Clusters"]
for c in clusters:
    print(f"Cluster={c['ClusterId']} State={c['State']} Type={c.get('HsmType')}")
    for hsm in c.get("Hsms", []):
        print(f"  HSM={hsm['HsmId']} AZ={hsm['AvailabilityZone']} ENI-IP={hsm.get('EniIp')}")

backups = client.describe_backups(MaxResults=5)["Backups"]
for b in backups:
    print(f"Backup={b['BackupId']} State={b['BackupState']} Created={b['CreateTimestamp']}")
```

続いて、CUとしてログインし、署名と外部検証を行います。ここでは`store=False`でセッション鍵を作成するため、別のHSMには同期されません。フェイルオーバー後も同じ署名鍵が必要な場合は、あらかじめ永続鍵を作成し、アプリケーションからその鍵を検索して使います。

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

# AWS CloudHSM 固有: configure-pkcs11 設定・共有ライブラリ・<CU>:<PASS> 形式のPIN
# 事前準備: /opt/cloudhsm/bin/configure-pkcs11 --hsm-ca-cert customerCA.crt -a <ENI_IP>
lib = pkcs11.lib("/opt/cloudhsm/lib/libcloudhsm_pkcs11.so")
slots = lib.get_slots(token_present=True)
token = slots[0].get_token()

cu_user = os.environ["CLOUDHSM_CU_USER"]
cu_pass = os.environ["CLOUDHSM_CU_PASS"]
pin = f"{cu_user}:{cu_pass}"

# 以下は第2章と共通の PKCS#11 署名・検証処理
msg = b"AWS CloudHSM PKCS#11 sample payload"
with token.open(rw=True, user_pin=pin) as session:
    created = []
    try:
        ec_params = session.create_domain_parameters(
            KeyType.EC,
            {Attribute.EC_PARAMS: encode_named_curve_parameters("secp256r1")},
            local=True,
        )
        pub, priv = ec_params.generate_keypair(label="cloudhsm-demo-p256", store=False)
        created.extend([priv, pub])

        raw_sig = priv.sign(msg, mechanism=Mechanism.ECDSA_SHA256)
        ext_pub = serialization.load_der_public_key(encode_ec_public_key(pub))
        assert isinstance(ext_pub, ec.EllipticCurvePublicKey)
        ext_pub.verify(encode_ecdsa_signature(raw_sig), msg, ec.ECDSA(hashes.SHA256()))
        print("CloudHSM ECDSA P-256 sign + external verify OK")
    finally:
        for obj in created:
            obj.destroy()
```

第2章から本章までの4製品を同じ`python-pkcs11`コードから呼び出す際の差分を次の表に整理します。暗号演算の呼び出し自体はほぼ共通ですが、ライブラリパス、設定ファイル、PIN書式に明確な製品差があります。

| 項目 | YubiHSM 2（第2章） | Thales Luna HSM 7（第3章） | Entrust nShield（第4章） | AWS CloudHSM（第5章） |
| :--- | :--- | :--- | :--- | :--- |
| 共有ライブラリ | `yubihsm_pkcs11.dylib` / `.so` | `libCryptoki2_64.so` | `libcknfast.so` | `libcloudhsm_pkcs11.so` |
| 設定ファイル・環境変数 | `YUBIHSM_PKCS11_CONF` | `ChrystokiConfigurationPath` / `Chrystoki.conf` | `NFAST_HOME` / `CKNFAST_*` | `cloudhsm-pkcs11.cfg` |
| 接続先・ポート | `yhusb://` または HTTP `12345` | NTLS `1792` / STC `5656` | hardserver `9000/9001`・impath `9004` | ENI TCP `2223`〜`2225` |
| PKCS#11トークン対応 | HSM本体（単一トークン） | Partition / HA Group | OCS保護域 / Security World | クラスタ全体（仮想単一トークン） |
| PINの書式 | `<4桁hex AuthKeyID><password>` | `<CO password>（CUはユーザ種別も変更）` | `<OCS passphrase>（1-of-Nの例）` | `<CU_username>:<password>` |

### CloudWatch監査ログと4製品の総合比較

AWS CloudHSMの監査ログはすべてのクラスタで自動的に有効化されており、無効化することはできません。Amazon CloudWatch Logs上にクラスタごとに1つのロググループが作成され、その配下に各HSMインスタンスごとのログストリームが生成され、アカウンティングと説明責任の監査証跡として機能します。各HSMは独自のイベントシーケンスを記録するため、鍵を作成したHSMには鍵生成イベントが記録され、自動同期で鍵を受け取った他のHSMには同期受信イベントが記録されるというように、ストリーム間で内容が異なります。

最後に、第2章から本章までに解説した4つのHSM製品の設計を横断比較します。

| 比較軸 | YubiHSM 2（第2章） | Thales Luna HSM 7（第3章） | Entrust nShield（第4章） | AWS CloudHSM（第5章） |
| :--- | :--- | :--- | :--- | :--- |
| 形態・設置 | USB接続型マイクロHSM | オンプレ機器・PCIe・Cloud | オンプレ機器・PCIe・USB・Cloud | AWSマネージド専有クラスタ |
| 論理分離の単位 | Domain（1〜16） | Application Partition | Security World / ACS・OCS | CloudHSMクラスタ（単一テナント） |
| 鍵の保管思想 | 本体不揮発メモリ（最大256個・合計126 KB） | Key-in-Box（Partition内保管） | 外部暗号化Key Blob＋RFS同期 | クラスタ内保管・永続鍵を自動同期 |
| アクセス制御 | AuthKey＋64ビットCapability | RBAC（HSM SO / PO / CO / CU / Auditor） | ACS / OCSクォーラム＋nCore ACL | IAM（制御）＋CO / CU（データ） |
| 通信・E2E保護 | USB Bulk / HTTP＋SCP03 | NTLS（1792） / STC（5656） | hardserver＋impath（9004） | Client SDK 5＋二重TLS |
| バックアップ・HA | AES-CCM Wrap | Cloning Domain＋Backup HSM / HA Group | Key Blobファイル複製＋RFS | 自動バックアップ＋マルチAZ |
| 監査ログ | 内蔵62件SHA-256連鎖・Force Audit | 独立Auditor管理HMAC連鎖ログ | 署名付きSyslog（UDP 514） | CloudWatch Logs（無効化不可） |
| 任意コード実行 | 非対応 | Functionality Modules | CodeSafe（SEE） | 非対応 |
| 主な適合用途 | 検証・エッジ・単一ホスト直結 | 大規模共有・厳格な職務分離 | 多鍵数・独自ロジックの境界内実行 | AWS上の高可用性・運用省力化 |

どの製品を選んでも、暗号演算の呼び出し自体はPKCS#11やJCEなどの標準APIで抽象化でき、製品差が最も大きく現れるのは「論理分離」「ロール定義」「E2E通信終端」「バックアップ」「監査ログ」の5領域です。手元の検証であればYubiHSM 2で基礎実装を体得し、本番システムの選定時にはこれら5領域を本書および各ベンダーの公式ドキュメントと照らし合わせて要件に適合する製品を選択してください。

### 参考資料

- [Getting started with AWS CloudHSM](https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started.html)
- [Users in AWS CloudHSM](https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-users.html)
- [OASIS PKCS#11 Base Specification v3.0](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html)
- [AWS CloudHSM cluster synchronization](https://docs.aws.amazon.com/cloudhsm/latest/userguide/cluster-synchronization.html)
- [AWS CloudHSM key concepts](https://docs.aws.amazon.com/cloudhsm/latest/userguide/concepts-key-sync.html)
- [AWS CloudHSM client end-to-end encryption](https://docs.aws.amazon.com/cloudhsm/latest/userguide/client-end-to-end-encryption.html)
- [Set up mutual TLS between client and AWS CloudHSM](https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started-setup-mtls.html)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [YubiHSM 2 — Core Concepts](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html)
