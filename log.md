# Blog Knowledge Update Log

このファイルは [Open Knowledge Format (OKF v0.2)](./index.md) に基づくブログ記事およびメタ情報の変更履歴（逆時系列）です。
記事の新規作成・更新・鮮度検証・非推奨化を行った際は、`ruby scripts/okf.rb log` または手動追記で記録してください。

## 2026-12-31
- **Update**: [_posts/keyboard/2021-07-05-xmodmap.md](./_posts/keyboard/2021-07-05-xmodmap.md) — xmodmap記事2件にX11前提・Wayland代替注記を追記し、keyboardカテゴリ残り記事（win-keymap-caps-to-ctrl, keyboard-layout-jp）を再検証 (`antigravity/gemini`)
- **Update**: [_posts/keyboard/2020-05-16-ahk-type-underscore-without-shift.md](./_posts/keyboard/2020-05-16-ahk-type-underscore-without-shift.md) — AutoHotkey v1.1対象およびv2非互換の注記をAHK記事8件へ追記し再検証 (`antigravity/gemini`)
- **Deprecation**: [_posts/keyboard/2020-08-29-ahk-hot-corner-trayclock.md](./_posts/keyboard/2020-08-29-ahk-hot-corner-trayclock.md) — Windows 10 EOL・Windows 11のタスクバー構造変更・AHK v1.1前提のためdeprecated化 (`antigravity/gemini`)
- **Update**: [_posts/selinux/2021-12-13-install-semanage.md](./_posts/selinux/2021-12-13-install-semanage.md) — CentOS 7 EOLとRHEL 9/Rocky Linux 9/AlmaLinux 9のdnfコマンド注記を追記し再検証 (`antigravity/gemini`)
- **Deprecation**: [_posts/selinux/2021-11-24-selinux-minimal-install.md](./_posts/selinux/2021-11-24-selinux-minimal-install.md) — CentOS 7 EOLに伴いdeprecated化し、RHEL 9互換OSでのdnf install policycoreutils-python-utilsを追記 (`antigravity/gemini`)
- **Deprecation**: [_posts/linux/2019-07-12-virtual-box-centos.md](./_posts/linux/2019-07-12-virtual-box-centos.md) — CentOS 7 EOLに伴いdeprecated化し、AlmaLinux/Rocky Linux 9+の利用案内を追記 (`antigravity/gemini`)
- **Deprecation**: [_posts/latex/2020-07-20-texlive2020-in-wsl.md](./_posts/latex/2020-07-20-texlive2020-in-wsl.md) — 旧TeX Live 2020手順のためdeprecated化し、公式Quick installとLuaLaTeX補足を追加 (`antigravity/gemini`)
- **Deprecation**: [_posts/latex/2019-10-04-upgrade-to-texlive2019-on-ubuntu.md](./_posts/latex/2019-10-04-upgrade-to-texlive2019-on-ubuntu.md) — 旧TeX Live 2018→2019移行手順のためdeprecated化し、公式ガイドへ誘導 (`antigravity/gemini`)
- **Deprecation**: [_posts/latex/2019-06-30-basictex2019-on-macos.md](./_posts/latex/2019-06-30-basictex2019-on-macos.md) — 旧BasicTeX 2019・brew cask廃止のためdeprecated化し、brew install --caskへ誘導 (`antigravity/gemini`)
- **Deprecation**: [_posts/latex/2018-06-16-texlive2018-on-ubuntu.md](./_posts/latex/2018-06-16-texlive2018-on-ubuntu.md) — 旧TeX Live 2018手順のためdeprecated化し、公式Quick installへ誘導 (`antigravity/gemini`)
- **Update**: [_posts/protocol/2019-12-11-quic-tls.md](./_posts/protocol/2019-12-11-quic-tls.md) — RFC 9001（2021年5月標準化）およびdraft版差異の注記を追加し再検証 (`antigravity/gemini`)
- **Update**: [_posts/protocol/2019-11-16-draft-ietf-quic-tls.md](./_posts/protocol/2019-11-16-draft-ietf-quic-tls.md) — RFC 9001（2021年5月標準化）への注記を追加し再検証 (`antigravity/gemini`)
- **Update**: [_posts/protocol/2019-11-13-draft-ietf-quic-transport.md](./_posts/protocol/2019-11-13-draft-ietf-quic-transport.md) — RFC 9000（2021年5月標準化）への注記を追加し再検証 (`antigravity/gemini`)
- **Update**: [_posts/protocol/2019-11-08-draft-ietf-quic-invariants.md](./_posts/protocol/2019-11-08-draft-ietf-quic-invariants.md) — RFC 8999（2021年5月標準化）への注記を追加し再検証 (`antigravity/gemini`)
- **Verification**: [_posts/misc/2026-01-25-ai-conference.md](./_posts/misc/2026-01-25-ai-conference.md) — 60日以内に期限到来する記事（ai-conference, regex-lookahead-lookbehind, personal-info-protection-law-2021, personal-identification-code）を再検証しstale_afterを更新 (`antigravity/gemini`)
- **Update**: [_posts/linux/2021-05-22-useradd-usermod.md](./_posts/linux/2021-05-22-useradd-usermod.md) — グループ所属変更の再ログイン/newgrp反映注記を追記し再検証 (`antigravity/gemini`)
- **Update**: [_posts/powershell/2022-04-12-Select-String.md](./_posts/powershell/2022-04-12-Select-String.md) — 誤記修正、PowerShell 7+/5.1の既定文字コード注記、Microsoft Learn URL更新を実施 (`antigravity/gemini`)
- **Update**: [_posts/python/2025-11-22-msdoc-cmd-parser.md](./_posts/python/2025-11-22-msdoc-cmd-parser.md) — 冒頭の誤記「方法を概要を」を修正し再検証 (`antigravity/gemini`)
- **Update**: [_posts/shell/2023-08-20-find-not-path.md](./_posts/shell/2023-08-20-find-not-path.md) — GNU find固有の-regextypeとmacOS/BSDのfind -E注記を追記し再検証 (`antigravity/gemini`)
- **Update**: [_posts/security/2022-02-13-isc2-associate.md](./_posts/security/2022-02-13-isc2-associate.md) — 画像付き記事5件（isc2-associate, router-rtx1000, broaden-and-build-theory, multi-cursor-editing, nuget-cache-clear）でphotoswipeを有効化 (`antigravity/gemini`)
- **Update**: [_posts/selinux/selinux-book/2022-02-27-1-access-control.md](./_posts/selinux/selinux-book/2022-02-27-1-access-control.md) — selinux-book全3章のdescriptionを充実化（45〜140文字目安に調整） (`antigravity/gemini`)
- **Update**: [_posts/protocol/2019-11-13-draft-ietf-quic-transport.md](./_posts/protocol/2019-11-13-draft-ietf-quic-transport.md) — 7.3.1節のTODOをRFC 9000 Section 7.4.1の0-RTTトランスポートパラメータ要約で解消 (`antigravity/gemini`)
- **Update**: [_posts/crypto/2024-02-02-hashed-password.md](./_posts/crypto/2024-02-02-hashed-password.md) — タイトル「ハッシュ化」および本文の誤記3箇所を修正し再検証 (`antigravity/gemini`)
- **Update**: [_posts/linux/2024-01-29-rocky-nmcli-change-ipaddr.md](./_posts/linux/2024-01-29-rocky-nmcli-change-ipaddr.md) — タイトルと本文のnmcil誤記をnmcliに修正し再検証 (`antigravity/gemini`)
- **Update**: [_posts/security/2022-03-18-cpe-credit-blog.md](./_posts/security/2022-03-18-cpe-credit-blog.md) — 2026年12月時点のCPE上限（単著10／共著5／編集2）・ISC2 CPE Portal URL・監査向け控え保管の注記を追記 (`antigravity/gemini`)
- **Update**: [_posts/security/2022-02-13-isc2-associate.md](./_posts/security/2022-02-13-isc2-associate.md) — 手順リストの連番（1〜7）を修正し、2026年12月時点の維持要件（AMF $50／年、15 Group A CPE）と画面注記を追記 (`antigravity/gemini`)
- **Update**: [_posts/crypto/2020-02-14-graph-of-point-addition-on-EC.md](./_posts/crypto/2020-02-14-graph-of-point-addition-on-EC.md) — SageNB（notebook()）廃止に伴うsage -n jupyterlab起動手順の注記を追記 (`antigravity/gemini`)
- **Deprecation**: [_posts/crypto/2020-09-13-install-sage-on-ubuntu20.04.md](./_posts/crypto/2020-09-13-install-sage-on-ubuntu20.04.md) — Ubuntu 20.04サポート終了および24.04でのapt除外に伴いdeprecated化し、Miniforge/conda-forge推奨手順を追記 (`antigravity/gemini`)
- **Deprecation**: [_posts/crypto/2019-08-11-install-sage-on-ubuntu.md](./_posts/crypto/2019-08-11-install-sage-on-ubuntu.md) — Ubuntu 16.04とPPA廃止に伴いdeprecated化し、Miniforge/conda-forge推奨手順を追記 (`antigravity/gemini`)
- **Update**: [_posts/crypto/2019-09-06-wifi-wpa3.md](./_posts/crypto/2019-09-06-wifi-wpa3.md) — 誤記（Drangonfly/box）を修正し、SAE H2E・SAE-PK・Wi-Fi 6E/7必須化・CNSA 2.0の追記セクションを追加 (`antigravity/gemini`)
- **Update**: [_posts/crypto/2019-07-15-my-number-card.md](./_posts/crypto/2019-07-15-my-number-card.md) — 2024〜2026年の制度動向（マイナ保険証移行・マイナ免許証・iPhoneのマイナンバーカード提供開始・次期カード検討）とデジタル庁公式出典を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2023-12-09-gitattributes.md](./_posts/git/2023-12-09-gitattributes.md) — タイトルを「リポジトリ」に統一し、core.attributesFile設定の補足を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2023-10-14-github-ssh-443-port.md](./_posts/git/2023-10-14-github-ssh-443-port.md) — ~/.ssh/confgのタイポを修正し、chmod 600のパーミッション設定を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2023-06-24-create-diff-zip.md](./_posts/git/2023-06-24-create-diff-zip.md) — 削除ファイル除外（--diff-filter=ACMR）、日本語ファイル名（core.quotepath=false）、スペース対策（-zとxargs -0）の注意点を追記 (`antigravity/gemini`)
- **Verification**: [_posts/git/2023-04-01-ssh-known-hosts.md](./_posts/git/2023-04-01-ssh-known-hosts.md) — 2026年12月時点のGitHub公式SSHホスト鍵フィンガープリント（Ed25519/RSA/ECDSA）を再確認・追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2020-12-04-git-bare-repo-on-win-file-server.md](./_posts/git/2020-12-04-git-bare-repo-on-win-file-server.md) — タイトルを「ベアリポジトリ」に統一し、Git 2.35.2+のsafe.directory設定とmainブランチ補足を追記 (`antigravity/gemini`)
- **Deprecation**: [_posts/git/2017-12-29-git-server-and-gitweb-on-centos7.md](./_posts/git/2017-12-29-git-server-and-gitweb-on-centos7.md) — CentOS 7 EOLに伴いdeprecated化し、AlmaLinux/Rocky LinuxやForgejo/Gitea/GitLab等の代替案・権限設定の注意を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2020-07-19-github-dmca-takedown-notice.md](./_posts/git/2020-07-19-github-dmca-takedown-notice.md) — GitHub公式Docs URLを更新し、git filter-repo推奨とタグ強制pushの注記を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2019-06-22-rewrite-author.md](./_posts/git/2019-06-22-rewrite-author.md) — 推奨ツールgit filter-repo --mailmapによるAuthor/Committer一括変更手順を追記し、旧filter-branch手順を非推奨表記に整理 (`antigravity/gemini`)
- **Update**: [_posts/git/2019-06-10-filter-branch.md](./_posts/git/2019-06-10-filter-branch.md) — 推奨ツールgit filter-repo（--invert-paths）による履歴削除手順を追記し、旧filter-branch手順を非推奨表記に整理 (`antigravity/gemini`)
- **Deprecation**: [_posts/java/2022-01-23-tomcat-security-manager.md](./_posts/java/2022-01-23-tomcat-security-manager.md) — JDK 24（JEP 486）でのSecurity Manager恒久的無効化およびTomcat 10.1/11でのサポート削除に伴いdeprecated化し、OS/コンテナ分離への誘導を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2016-05-21-check-if-inside-git-repo.md](./_posts/git/2016-05-21-check-if-inside-git-repo.md) — タイトル表記を「レポジトリ」から「リポジトリ」に統一 (`antigravity/gemini`)
- **Update**: [_posts/keyboard/2021-04-05-xmodmap-err.md](./_posts/keyboard/2021-04-05-xmodmap-err.md) — タイトル内のHTML改行タグ（<br>）を削除 (`antigravity/gemini`)
- **Update**: [_posts/selinux/2021-10-20-selinux-and-php-backdoor.md](./_posts/selinux/2021-10-20-selinux-and-php-backdoor.md) — タイトル内のHTML改行タグ（<br>）を削除 (`antigravity/gemini`)
- **Update**: [_posts/shell/2023-04-09-remove-utf8-bom.md](./_posts/shell/2023-04-09-remove-utf8-bom.md) — タイトル・本文・ファイル名のDOM誤記をBOMに修正（旧URLのredirect_fromを追加）、GNU sed前提とmacOS向け注記を追記 (`antigravity/gemini`)
- **Update**: [_posts/selinux/2021-11-19-selinux-cis-benchmark.md](./_posts/selinux/2021-11-19-selinux-cis-benchmark.md) — ローカルプレビュー用URL（localhost:4000）を相対リンクに修正 (`antigravity/gemini`)
- **Update**: [_posts/protocol/2021-10-10-quic-handshake-packet-decrypt.md](./_posts/protocol/2021-10-10-quic-handshake-packet-decrypt.md) — ローカルプレビュー用URL（localhost:4000）を相対リンクに修正 (`antigravity/gemini`)
- **Update**: [_posts/java/2022-01-23-tomcat-security-manager.md](./_posts/java/2022-01-23-tomcat-security-manager.md) — ローカルプレビュー用URL（localhost:4000）を相対リンクに修正 (`antigravity/gemini`)
- **Update**: [_posts/git/2016-09-23-git-command.md](./_posts/git/2016-09-23-git-command.md) — 目次の並び順・見出し階層・誤記を修正し、強調太字を解消したほか、revertのマージコミット注意点とcheckoutからの誘導を追記 (`antigravity/gemini`)
- **Update**: [_posts/git/2016-05-21-check-if-inside-git-repo.md](./_posts/git/2016-05-21-check-if-inside-git-repo.md) — .git・ベアリポジトリを含むリポジトリ判定オプション（--is-inside-git-dir, --git-dir）の補足を追記 (`antigravity/gemini`)

## 2026-12-28
- **Update**: [_posts/git/2016-09-23-git-command.md](./_posts/git/2016-09-23-git-command.md) — 目的別早見表とswitch・restore・revertの例を追加し、resetの比較とreflogからの復旧手順を修正 (`codex/gpt-6`)
- **Update**: [_posts/git/2016-05-21-check-if-inside-git-repo.md](./_posts/git/2016-05-21-check-if-inside-git-repo.md) — 作業ツリー判定を標準出力の比較に修正し、.git・ベアリポジトリでの挙動と速度の実測を追加 (`codex/gpt-6`)
- **Update**: [_posts/crypto/2024-03-04-secure-password-storage.md](./_posts/crypto/2024-03-04-secure-password-storage.md) — ソルト・パスワードハッシュの効果を明確化し、独自HMAC認証をOPAQUEの説明に置換 (`chatgpt/dot`)

## 2026-12-26
- **Creation**: [_posts/misc/2026-12-26-looking-back-2026.md](./_posts/misc/2026-12-26-looking-back-2026.md) — 2026年の仕事（次期プロダクト開発の学びと暗号分野への転職決定）・プライベート（連載「暗号のひみつ」・Mac mini M6購入・AI活用）を振り返る記事を追加 (`antigravity/gemini`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md](./_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md) — LunaのCU権限と比較表のYubiHSM 2の保管上限を訂正 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md](./_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md) — 比較表にYubiHSM 2の保管個数と合計サイズの上限を明記 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md](./_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md) — PO・CO・CUの初期化手順とCUの公開オブジェクト作成権限、YubiHSM 2の保管上限を訂正 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md](./_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md) — 監査ログの例外と保管上限を明記し、ECDH・RSA-PSS・RSA-OAEPの各例に鍵生成・削除を追加 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md](./_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md) — FIPSの物理保護要件とCloud KMSの保護方式を修正し、YubiHSM 2の個数・容量制限を明記 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md](./_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md) — 永続鍵・セッション鍵・ユーザの同期範囲、mTLSの認証主体と二重TLS図の前提を修正 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md](./_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md) — OCSの1-of-Nと複数枚認証の違い、負荷分散時のpreload要件を追記 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md](./_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md) — COとCUのログイン方法を区別し、TLSのAADとSTC図の前提を追記 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md](./_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md) — 別機器への復旧手順と同一機器のWrap例を分離し、テスト鍵の削除・監査ログの連続性検証・SCP03図注を修正 (`codex/gpt-6`)
- **Update**: [_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md](./_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md) — 鍵の非抽出性と前方秘匿性の条件、製品別の論理分離を明確化 (`codex/gpt-6`)

## 2026-12-23
- **Creation**: [_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md](./_posts/crypto/hsm-book/2026-12-23-5-aws-cloudhsm.md) — HSM入門第5章（AWS CloudHSMの内部モデルと通信プロトコル・4製品総合比較）と図解を追加 (`antigravity/gemini`)
- **Creation**: [_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md](./_posts/crypto/hsm-book/2026-12-23-4-entrust-nshield.md) — HSM入門第4章（Entrust nShieldの内部モデルと通信プロトコル）と図解を追加 (`antigravity/gemini`)
- **Creation**: [_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md](./_posts/crypto/hsm-book/2026-12-23-3-thales-luna.md) — HSM入門第3章（Thales Luna HSMの内部モデルと通信プロトコル）と図解を追加 (`antigravity/gemini`)
- **Creation**: [_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md](./_posts/crypto/hsm-book/2026-12-23-2-yubihsm.md) — HSM入門第2章（YubiHSM 2の内部モデルと実装・運用を統合）と図解を追加 (`antigravity/gemini`)
- **Creation**: [_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md](./_posts/crypto/hsm-book/2026-12-23-1-hsm-architecture.md) — HSM入門第1章（HSMの基礎理論と共通アーキテクチャ）と図解を追加 (`antigravity/gemini`)

## 2026-12-19
- **Creation**: [_posts/latex/2026-12-19-lualatex-resume-git-ai.md](./_posts/latex/2026-12-19-lualatex-resume-git-ai.md) — 履歴書・職務経歴書をLuaLaTeXとGitで管理する記事を追加 (`human:tex2e`)

## 2026-11-14
- **Update**: [_posts/misc/2026-11-14-open-knowledge-format.md](./_posts/misc/2026-11-14-open-knowledge-format.md) — LayerXのLLM Wiki組織運用に関する知見と出典を追記 (`antigravity/gemini`)
- **Creation**: [_posts/misc/2026-11-14-open-knowledge-format.md](./_posts/misc/2026-11-14-open-knowledge-format.md) — OKF v0.2 の仕組みと本ブログへの適用経緯・設計の解説記事を追加 (`antigravity/gemini`)
- **Initialization**: 全664記事へ OKF v0.2 メタデータ（`type`, `description`, `tags`, `status`, `stale_after`, `generated`, `sources`）を整備し、階層型 `index.md`・`log.md`・`AGENTS.md`・共有スキル（`.agents/skills/`）・検証スクリプト（`scripts/okf.rb`）・GitHub Actions 定期鮮度チェックを構築。
