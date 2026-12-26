---
layout:        book
title:         "1. HSMの基礎理論と共通アーキテクチャ"
menutitle:     "1. HSM入門/基礎理論と共通アーキテクチャ"
type:          Book Chapter
description:   "HSMが必要な理由とユースケース、KMSやTPMとの違い、耐タンパ性とFIPS 140-3、5層アーキテクチャ、主要4製品比較、鍵ライフサイクルと論理分離モデル、標準APIと固有機能の境界を解説します。"
tags:          [crypto, hsm, pkcs11, fips140, security]
status:        stable
stale_after:   2027-12-23T00:00:00Z
generated:
  by:          antigravity/gemini
  at:          2026-12-23T14:25:00Z
sources:
  - id:        fips-140-3
    resource:  https://csrc.nist.gov/pubs/fips/140-3/final
    title:     "NIST FIPS 140-3: Security Requirements for Cryptographic Modules"
  - id:        nist-sp-800-57
    resource:  https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final
    title:     "NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management"
  - id:        pkcs11-spec
    resource:  https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html
    title:     "OASIS PKCS#11 Cryptographic Token Interface Base Specification v3.0"
  - id:        softhsm2
    resource:  https://github.com/softhsm/SoftHSMv2
    title:     "SoftHSMv2 (Software PKCS#11 Cryptographic Store)"
  - id:        cissp-notes
    resource:  https://tex2e.github.io/blog/security/cissp-notes
    title:     "CISSP 学習ノート"
  - id:        rfc8446
    resource:  https://www.rfc-editor.org/rfc/rfc8446.html
    title:     "RFC 8446 — TLS 1.3"
  - id:        cloudhsm-sharing
    resource:  https://docs.aws.amazon.com/cloudhsm/latest/userguide/share-keys.html
    title:     "AWS CloudHSM — Share and unshare keys"
  - id:        nist-ig
    resource:  https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Module-Validation-Program/documents/fips140-2/FIPS1402IG.pdf
    title:     "NIST — Implementation Guidance for FIPS 140-2"
  - id:        gcp-protection
    resource:  https://docs.cloud.google.com/kms/docs/protection-levels
    title:     "Google Cloud KMS — Protection levels"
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
section_number: 1
sections:
  - [./1-hsm-architecture, "HSMの基礎理論と共通アーキテクチャ"]
  - [./2-yubihsm, "YubiHSM 2の内部モデルと実装・運用"]
  - [./3-thales-luna, "Thales Luna HSMの内部モデルと通信プロトコル"]
  - [./4-entrust-nshield, "Entrust nShieldの内部モデルと通信プロトコル"]
  - [./5-aws-cloudhsm, "AWS CloudHSMの内部モデルと通信プロトコル"]
---

### 本書の構成と到達目標

**HSM**（Hardware Security Module）は、耐タンパ性を備えたハードウェアの内部で暗号鍵を保護し、秘密鍵を平文で外部に取り出さずに署名や復号を実行できる専用装置です。

本書は、「HSMという名前は聞いたことがあるが、なぜ通常のファイル保管では不十分なのか、プログラムからどう呼び出すのか、主要製品ごとに何が大きく違うのかがまだピンとこない」という開発者を対象とした技術解説書です。特定のベンダー製品に偏らず、まず複数のHSM製品に共通する目的・理論・アーキテクチャを整理し、第2章でYubiHSM 2を使って内部モデルからPKCS#11実装・運用までを一貫して確認します。そのうえで第3章以降では、エンタープライズおよびクラウドの主要製品であるThales Luna HSM、Entrust nShield、AWS CloudHSMの設計思想と通信プロトコルを横断比較します。

各章の主題と到達目標は次の通りです。

| 章 | 主題 | 到達目標 |
| :--- | :--- | :--- |
| 第1章 | HSMの基礎理論と共通アーキテクチャ | HSMが必要な理由、周辺技術との違い、FIPS 140-3、5層構造、主要4製品比較、鍵ライフサイクルの理解 |
| 第2章 | YubiHSM 2の内部モデルと実装・運用 | Domain・Capability・SCP03の仕組み、環境構築、PKCS#11実装と運用設計の習得 |
| 第3章 | Thales Luna HSMの内部モデルと通信プロトコル | PartitionとRBAC分離、NTLSとSTCの通信境界、Cloning Domain、HMAC監査ログの理解 |
| 第4章 | Entrust nShieldの内部モデルと通信プロトコル | Security WorldとKey Blob、ACS/OCS認証、hardserverとimpath、CodeSafeの理解 |
| 第5章 | AWS CloudHSMの内部モデルと通信プロトコル | クラスタとENI構成、IAMとHSMユーザの分離、二重TLS、4製品の総合比較の理解 |

なお、手元にHSM実機がなくても学習を進められます。PKCS#11の呼び出し手順や鍵操作のコードはソフトウェア実装の[SoftHSMv2](https://github.com/softhsm/SoftHSMv2)でローカル再現できるほか、第2章のSCP03プロトコル検証や第3章のTLSレコード観測には実機不要で動かせるPythonスクリプトを掲載しています。まずは本章で「HSMは何を守り、どの前提で設計されているか」という全体像を押さえてください。

### なぜHSMが必要なのか

#### ソフトウェア鍵の限界と「非抽出性」による被害封じ込め

暗号の安全性はアルゴリズムを秘密にすることではなく、鍵を秘密にすることに依存するというのが**ケルクホフスの原理**です。ところがソフトウェアのみで暗号処理を行う一般的なシステムでは、秘密鍵をファイルや環境変数、シークレット管理サーバに保存し、署名や復号のたびにホストOSのメモリ空間へ読み込みます。

この構成では、次のような経路から秘密鍵そのもの（鍵マテリアル）が複製・窃取されるリスクをゼロにできません。

- アプリケーションの脆弱性やリモートコード実行（RCE）
- 権限昇格や管理者アカウントの乗っ取り
- 実行中プロセスのメモリダンプやスワップ領域からの読み出し
- 誤設定されたディスクバックアップやコンテナイメージからの流出

例えば、署名秘密鍵をコピーされると、元のサーバを隔離した後も別の環境で署名を作成される恐れがあります。過去の通信を復号できるかどうかは鍵交換方式によって変わります。**前方秘匿性**（Forward Secrecy）を備えた一時鍵による鍵交換（ECDHEなど）では、後からサーバ証明書の秘密鍵だけが漏洩しても、過去のセッションの通信内容は復号できません。

HSMで署名鍵を生成し、鍵属性とポリシーで鍵の取り出しを禁止することで、**鍵の非抽出性**（Non-exportability）を確保できます。アプリケーションは署名対象のデータやダイジェストを送り、署名値を受け取ります。第2章のように暗号化した鍵の持ち出し（Wrap）を許可する場合は、復元に使うWrap Keyの保護も必要です。

一方、侵害されたアプリケーションが認証済みのセッションを使える間は、不正な署名をHSMに要求できてしまいます。鍵ごとに操作権限を絞り、侵害時にはホストの隔離、既存セッションの終了、認証情報の失効を行います。どの操作が監査ログに残るかも、製品と設定ごとに確認しておきます。

| 観点 | ソフトウェアでの鍵保管 | HSMでの鍵保管 |
| :--- | :--- | :--- |
| 秘密鍵の置き場所 | ファイル・環境変数・ホストRAM | 耐タンパ専用ハードウェアの内部 |
| 暗号演算の実行場所 | ホストOSのCPU・メモリ上 | HSM内部の専用プロセッサ上 |
| サーバ侵害時の影響 | 鍵が複製されオフラインで永続的に悪用可能 | 非抽出設定で鍵の複製を制限。認証済みの操作には対策が必要 |
| 事後の追跡性 | ホスト側ログは攻撃者に改ざんされやすい | 監査対象の操作を記録し、外部へ退避 |

#### HSMが使われる代表的なユースケース

HSMは特別な研究機関だけでなく、私たちが日常的に利用する基盤システムの「最も漏洩してはならない根っこの鍵（Trust Anchor）」を守る場面で広く使われています。

- PKI（公開鍵基盤）の認証局: ルートCAや中間CAの署名秘密鍵を保護します。ここが漏洩すると、任意のドメインや組織になりすます偽証明書を無制限に発行されてしまいます。
- 金融・決済システム（PCI DSS等）: クレジットカードのPIN検証鍵、決済電文のMAC鍵、EMVチップ向け鍵などを保護し、業界規制で専用ハードウェアの利用が求められることがあります。
- コード署名・ソフトウェアサプライチェーン: OSアップデート、ファームウェア、コンテナイメージ、リリースバイナリへの署名鍵を守り、マルウェアの混入・なりすまし配布を防ぎます。
- TLS終端・高信頼Webサービス: 大規模ロードバランサや金融・政府系サービスのTLS秘密鍵を保護します。
- IoT・車載機器の製造プロビジョニング: 工場出荷時に個々のデバイスへ焼き込むデバイス証明書やルート鍵を、安全な暗号境界内で発行・管理します。

### 周辺技術との違い（KMS・TPM・Vault・スマートカード）

「鍵を安全に守る仕組み」はHSM以外にも存在するため、初学者が最初に迷いやすい周辺技術との違いを整理します。

| 技術・製品例 | 鍵の保管・保護方式 | 主な用途・規模 | 代表API・互換性 | 特徴・位置づけ |
| :--- | :--- | :--- | :--- | :--- |
| シークレット管理ツール（HashiCorp Vault 等） | ソフトウェア暗号化（外部HSM/KMSで保護する場合もある） | DBパスワード、APIトークン、動的シークレット | HTTP REST API | 利便性と運用自動化に優れる。単体ではホストOS侵害時の耐性はソフトウェア境界にとどまる |
| クラウドKMS（AWS KMS / Google Cloud KMS 等） | サービスや鍵の設定に応じてソフトウェア、HSM、外部鍵管理などを利用 | クラウド内のデータ暗号化、エンベロープ暗号化 | クラウド固有API（REST/SDK） | 運用負荷が極めて低い。PKCS#11等の汎用APIや細かな顧客側制御に制約がある場合がある |
| TPM（Trusted Platform Module） | PC・サーバの基板に載ったセキュリティチップ | ディスク暗号化（BitLocker等）、端末認証、ブート検証 | TCG TSS API（PKCS#11非標準が多い） | 1台のホスト固有の信頼起点。低スループットで、複数サーバからの共有やHA構成は想定外 |
| スマートカード / YubiKey（PIV 等） | 個人携行型の耐タンパICチップ | 個人のログイン認証、SSH・メール署名、管理者の二要素認証 | PC/SC、PIV、OpenPGP、PKCS#11 | 「人」が物理的に所持して使う設計。サーバ側の高並列・大量トランザクション向けではない |
| HSM（専用モジュール・専有クラスタ） | 物理的な保護を備えた専用暗号境界 | 認証局、決済、コード署名、大規模サービス、高保証鍵管理 | PKCS#11、JCA/JCE、CNG/KSP、固有API | 非抽出性・高スループット・論理分離・厳格な職務分離・改ざん検知監査を一体で提供 |

例えばGoogle Cloud KMSでは、鍵ごとに保護レベルを選択します。`SOFTWARE`はソフトウェアで暗号演算を行い、`HSM`と`HSM_SINGLE_TENANT`はそれぞれ共有型と専有型のHSMを使います。`EXTERNAL`では外部の鍵管理システムに鍵を保管します。

実務では「すべての秘密情報にHSMを使う」わけではありません。APIキーやDB接続情報にはシークレット管理ツール、クラウド上のストレージ暗号化や一般的なアプリ連携にはマネージドKMSで十分なケースが大半です。一方、「PKCS#11互換が必須」「規制や監査でFIPS認定の専有暗号境界が要求される」「クラスタ内の暗号鍵・認証情報・監査ログに対する完全な顧客統制が必要」「高スループットな署名・復号をオンプレミスやエッジで回したい」といった要件が重なる場面で、HSMが選択されます。

### HSMの物理保護とFIPS 140-3のセキュリティレベル

ソフトウェアで「鍵を外に出さない」と宣言するだけでは、物理的に機器へアクセスできる攻撃者やOSを乗っ取った攻撃者を止められません。HSMは、保護対象となる鍵・暗号処理・認証ロジックを閉じ込める範囲を**暗号境界**（Cryptographic Boundary）として厳密に定義し、ソフトウェアだけでなく物理設計と第三者認証でその境界を守ります。

#### 物理攻撃への耐性とゼロ化

HSM内部で押さえておきたい基本機構は3つです。

- **ハードウェアTRNG**（真性乱数生成器）: 暗号鍵の予測不可能性は乱数の質で決まります。HSMは熱雑音などの物理エントロピー源を用いたハードウェア乱数生成器を内蔵し、起動直後のエントロピー不足や仮想マシンの状態複製による乱数衝突を避けながら鍵を生成します。
- 物理実装への攻撃対策: 攻撃者はアルゴリズムを正面から解読する代わりに、物理的な振る舞いを突くことがあります。処理中の消費電力や電磁波・処理時間から鍵を推測する**サイドチャネル攻撃**、電圧やクロックに異常を与えて誤計算を起こさせ鍵を割り出す**フォールト分析攻撃**（フォールト注入攻撃）、チップ内部の配線へ直接針を当てて信号を読む**プロービング攻撃**などが代表例です。HSMは遮蔽、ノイズ付加、電圧・温度センサー、保護樹脂（エポキシ封止）などでこれらを緩和します。
- 改ざん検知と**ゼロ化**（Zeroization）: ゼロ化とは、秘密鍵や認証用データなどの機密性の高いセキュリティパラメータを復元できないように消去する処理です。例えば、筐体の開封をセンサーで検知し、自動的にゼロ化する機器があります。検知条件や消去対象は製品によって異なります。

#### FIPS 140-3（およびFIPS 140-2）のセキュリティレベル

米国NISTの**FIPS 140-3**は、FIPS 140-2を引き継ぐ暗号モジュールのセキュリティ規格です。以下は、4段階のセキュリティレベルの違いを理解するために、ハードウェアの物理保護を中心に代表例をまとめたものです。認証についても、Level 2のロールベース認証から、Level 3では操作者を個別に識別するIDベース認証へと要件が強化されます。具体的な要件は規格の版やモジュールの構成によって異なります。

| レベル | 物理保護の例 |
| :--- | :--- |
| Level 1 | 通常の製造品質を満たす部品や筐体を使用 |
| Level 2 | 開封すると痕跡が残るシールやコーティングを使用 |
| Level 3 | 硬質樹脂による封止や、筐体の開封を検知してゼロ化する仕組みで内部へのアクセスから鍵を保護 |
| Level 4 | 全方向からの侵入を検知して応答する仕組みに加え、温度や電圧などの環境異常への対策を強化 |

例えばFIPS 140-2のLevel 3では、モジュールの構成によっては不透明な硬質樹脂による封止も認められます。Level 3という表示だけでは、開封時に鍵が自動的に消去されるかは判断できません。製品を選ぶ際は、対象の型番とファームウェアが認証範囲に含まれるか、どのような物理保護が備わっているかを、認証に対応するSecurity Policyで確認してください。

### 共通アーキテクチャの階層構造

ここからは、開発者がHSMをプログラムから扱うときの共通構造を見ていきます。アプリケーションからHSMを呼び出すソフトウェアスタックは、ベンダーが異なっても概ね5つの階層に分かれます。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/1-hsm-common-layers.png" width="680px" alt="HSMの共通階層アーキテクチャ" />
<figcaption>HSMの共通階層アーキテクチャ</figcaption>
</figure>

なお本書の図解全体を通じて、青はアプリケーション・標準API、緑はベンダーライブラリ・設定・プロトコル処理、橙は転送路・ネットワーク経路、紫はHSM暗号境界と内部の暗号保護、灰はHSM外部のOSやストレージ・管理ロール、赤破線は拒否・エラーを表す配色で統一しています。

最上層のアプリケーションは、暗号処理を依頼する利用側のプログラムです。多くの場合、アプリケーションは特定のHSM製品に直接依存するコードを書かず、2層目の**標準暗号API**を介して呼び出します。代表的な標準暗号APIとして、C言語の共有ライブラリ境界を定める**PKCS#11**（Cryptoki）、JavaのJCA/JCE、WindowsのCNG/KSPがあります。

3層目のベンダーライブラリは、各HSMメーカーが提供する共有ライブラリ（`.so`、`.dylib`、`.dll`）やドライバであり、標準暗号APIの呼び出しを製品固有のコマンド電文へ変換します。4層目の転送路は、ホストとHSMを結ぶ物理・論理経路です。PCIeカード型であればPCIeバス、ネットワークアプライアンス型であればTLS over TCP/IP、USBドングル型であればUSB通信が用いられます。最下層の5層目が、耐タンパ筐体の中で鍵の保管と暗号演算を実行するHSM暗号境界です。

ここで重要な点は、PKCS#11は「アプリケーションとベンダーライブラリの間のC言語API仕様」であり、転送路上の通信プロトコルではないという事実です。したがって、図の右側にあるようにベンダー固有の**ネイティブAPI**を使う経路であっても、ベンダーライブラリの下層（転送路と暗号境界）では同じ製品固有プロトコルが動作します。標準暗号APIはベンダー間の移植性を高める役割を担い、ネイティブAPIは標準仕様に収まらない製品固有の管理機能へアクセスする役割を担います。

### 主要HSM製品の比較

暗号境界や階層構造の考え方は共通ですが、製品の設置形態、マルチテナント分離、鍵の保管思想、バックアップ方式には明確な違いがあります。本書で取り上げる代表的な4製品（Thales Luna HSM、Entrust nShield、AWS CloudHSM、YubiHSM 2）を比較します。

| 比較軸 | Thales Luna HSM | Entrust nShield | AWS CloudHSM | YubiHSM 2 |
| :--- | :--- | :--- | :--- | :--- |
| 形態・設置 | オンプレミス機器、クラウド接続 | オンプレミス機器、HSMaaS | AWS上のマネージド専有クラスタ | USB接続型（エッジ・サーバ直結） |
| 論理分離の単位 | Partition | Security World / Module | クラスタ（単一テナント専有） | Domain（1〜16） |
| 鍵の保管思想 | Key-in-Box（Partition内保管） | Security World（暗号化外部ファイル） | クラスタ内保管・永続鍵を同期 | 本体不揮発メモリ（最大256個・合計126 KB） |
| 標準暗号API | PKCS#11、JCA/JCE、CNG/KSP | PKCS#11、JCA、CNG | PKCS#11、JCE、OpenSSL連携 | PKCS#11（yubihsm_pkcs11） |
| ネイティブAPI | 独自管理CLI・SDK | nCore（鍵単位の細かなACL） | AWS管理API・専用クライアント | python-yubihsm、libyubihsm |
| 内部コード実行 | Functionality Modules (FM) | CodeSafe (SEE) | 非公開 | 非対応（固定ファームウェア） |
| バックアップ方式 | Backup HSM、Cloning Domain | Security World Master Keyとカードセット | 自動バックアップ・クラスタ複製 | AES-CCM Wrap Keyによるエクスポート |

Thales Luna HSMのような**Key-in-Box**型の設計は、鍵を機器内の隔離区画（Partition）に閉じ込め、専用Backup HSMやCloning Domainを通じて複製する思想です。一方、Entrust nShieldが採用する**Security World**型の設計は、複数のHSMに共通する論理ドメインのマスター鍵で鍵ファイルを暗号化し、HSM外部のファイルとして柔軟に保管・水平展開する思想です。

YubiHSM 2は、データセンター向けの大規模アプライアンスよりも大幅に低コストかつ省スペースなマイクロHSMとして設計されています。保管できるオブジェクトは最大256個、合計126 KBまでに限られ、CodeSafeのような任意コード実行機能も持ちませんが、暗号境界内での鍵保護、論理分離、暗号化バックアップ、改ざん検知付き監査ログといったHSMの核心的な要件は共通して備えています。

### 鍵のライフサイクルと論理分離モデル

HSMを単なる計算機ではなくセキュリティ基盤として運用するには、**論理分離**と**鍵ライフサイクル**の2つのモデルを理解する必要があります。NIST SP 800-57でも体系化されている通り、暗号鍵は「作って終わり」ではなく、生成から破棄までの全段階で保護方針を貫く必要があります。

<figure>
<img src="{{ site.baseurl }}/media/book/hsm/2-hsm-key-lifecycle.png" width="700px" alt="HSMにおける論理分離と鍵のライフサイクル" />
<figcaption>HSMにおける論理分離と鍵のライフサイクル</figcaption>
</figure>

図の上段は論理分離を示しています。1台の物理HSMを複数のアプリケーションや部署で共有する場合、すべての鍵を同じ空間に置くと、あるアプリケーションの認証情報が漏洩した際に他サービスの鍵まで悪用される恐れがあります。図ではThales LunaのPartitionを例にしています。YubiHSM 2ではDomainとCapability、Entrust nShieldではSecurity World内の鍵の保護方式とACL、AWS CloudHSMではクラスタ内の鍵の所有者と共有設定によって利用範囲を制御します。各製品では、アクセス元の**サブジェクト**（アプリケーションや管理者）から保護対象の**オブジェクト**（鍵や証明書）への操作を**ACL**（Access Control List）やロールで制御します。これにより、別区画との不適切な干渉を防ぎつつ、**最小権限の原則**を徹底します。さらに、鍵を管理する管理者と暗号演算のみを行うアプリケーションの役割を分け、単独で重要処理全体を完了させない**職務の分離**（SoD; Separation of Duties）を実現します。

図の下段は鍵ライフサイクルです。鍵はHSM内部の乱数生成器で生成されるか安全な経路で投入された後、日常的には暗号境界の外に出さずに署名や復号へ利用されます。障害や機器交換に備える段階では、**鍵暗号化鍵**（KEK; Key Encrypting Key）を用いて鍵本体とメタデータを暗号化して取り出す**キーラッピング**（Key Wrapping）を行い、暗号化バックアップとして保管します。復元時には同じラッピング鍵を持つ移行先HSMへインポートして**鍵復旧**（Key Recovery）を行い、**事業継続性**（BC）と**災害復旧**（DR）を支えます。役割を終えた鍵は暗号境界内から完全に破棄（ゼロ化）します。

#### エンベロープ暗号化とダイジェスト署名

HSMを実システムに組み込む際に押さえておきたいのが、大容量のデータをそのままHSMへ流し込まないという設計原則です。HSMの接続帯域や内蔵プロセッサの処理能力はホストCPUに比べて有限であるため、実務では次の2つのパターンが定番となります。

- **エンベロープ暗号化**（Envelope Encryption）: 大容量のファイルやデータベースレコードはホスト側で高速な共通鍵である**データ暗号化鍵**（DEK; Data Encrypting Key）を使って暗号化し、サイズのごく小さいDEKだけをHSM内のKEKでラップ（暗号化）・アンラップ（復号）します。暗号化済みDEKをデータ本体と一緒に保存しておけば、HSMの負荷を抑えつつ、鍵保護の起点だけを暗号境界内に集約できます。
- ダイジェスト署名: 大きなバイナリや証明書・文書にデジタル署名を行う場合、ハッシュ計算（SHA-256やSHA-384など）はホスト側で実行し、固定長（数十バイト）のダイジェストだけをHSMへ渡してRSAやECDSAの署名処理を行います。なお、Pure Ed25519のようにプロトコル仕様上メッセージ全体を内部へ渡してハッシュと署名を一体で計算するアルゴリズムでは、この分割を行えない製品もあります。

### 標準仕様とベンダー固有機能の境界

複数のHSMを比較すると、PKCS#11のような標準仕様でカバーされる領域と、各ベンダーの固有仕様に委ねられる領域が明確に分かれます。

| 機能領域 | 標準仕様（PKCS#11等） | ベンダー固有領域（ネイティブAPI等） |
| :--- | :--- | :--- |
| 乱数生成・ハッシュ・HMAC | 標準メカニズムで共通化可能 | 追加オプションのみ固有 |
| 非対称暗号（RSA / ECDSA / EdDSA / ECDH） | 標準メカニズムで共通化可能 | 鍵属性の制約や未対応曲線に製品差 |
| 対称暗号（AES） | 標準メカニズムで共通化可能 | 利用可能モード・パディングに製品差 |
| 鍵の論理分離・区画管理 | スロットやトークンとして間接表現 | Partition / Security World / Domainの作成・権限管理 |
| 認証鍵・ロール・ACL管理 | User PIN / SO PINの概念のみ | m-of-nカード認証、AuthKey、Capability委譲 |
| メタデータ込みバックアップ | 基本的なWrap/Unwrapメカニズムのみ | Cloning Domain、Security World、独自Wrap形式 |
| 監査ログ・厳格監査モード | 仕様範囲外 | 製品固有コマンド・ログフォーマット |

アプリケーションの暗号演算コードはPKCS#11で書いて移植性を保ち、区画作成・権限付与・バックアップ・監査ログ収集はネイティブAPIや管理CLIで扱うという役割分担が、HSM運用における一般的な設計パターンです。識別・認証・認可・**アカウンティング**（記録と監査）という観点で見ると、PKCS#11は主に認証後の認可された暗号演算を担い、**説明責任**の裏付けとなる**監査証跡**の取得や検証は各製品の固有機能へ委ねられる構造になっています。

次の第2章では、コンパクトなUSB接続型HSMであるYubiHSM 2を具体例として、ここで整理した共通理論が実際の通信プロトコル、PKCS#11コード、権限分離、バックアップ、監査ログへどのように落とし込まれているかを確認していきます。

### 参考資料

- [NIST FIPS 140-3: Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final)
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final)
- [OASIS PKCS#11 Base Specification v3.0](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html)
- [SoftHSMv2 (GitHub)](https://github.com/softhsm/SoftHSMv2)
- [CISSP 学習ノート](https://tex2e.github.io/blog/security/cissp-notes)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [AWS CloudHSM — Share and unshare keys](https://docs.aws.amazon.com/cloudhsm/latest/userguide/share-keys.html)
- [NIST — Implementation Guidance for FIPS 140-2](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Module-Validation-Program/documents/fips140-2/FIPS1402IG.pdf)
- [Google Cloud KMS — Protection levels](https://docs.cloud.google.com/kms/docs/protection-levels)
- [YubiHSM 2 — Core Concepts](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-core-concepts.html)
