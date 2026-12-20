# Gemini Enterprise 契約方式・課金境界・開発ツール解説（シート購入 / Pay-as-you-go）

本書は、Gemini Enterprise の **契約方式（シート購入 / Pay-as-you-go）の違い**、**固定シート契約でも定額外になる課金ポイント**、**AI デベロッパー ツール（Gemini Enterprise / Google Antigravity / Gemini Code Assist）の位置づけ** を役割別に整理した解説編です。
構築・設定の手順は [構築・GWS連携・クリーンアップ手順書](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-Setup-Guide.html) を、試験項目は [構成検証 試験仕様書](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-TestSpec.html) を参照してください。

> 本書の単価・容量・日付は記載時点の目安です。契約前に、最新の公式料金ページ・契約内容・リリースノートを確認してください。  
> 本書の画面名は実機で確認した時点の表記です。UI が変更されている場合は読み替えてください。  
> 本書はスクリーンショットを掲載しません（テキスト・コードブロック・表で構成）。

### 本書で使用するプレースホルダー（公開リポジトリ用）

| 項目 | 表記 |
|---|---|
| 管理者アカウント | `admin@example.com` |
| プロジェクト ID / ロケーション | `gemini-ent-poc-01` / `global` |

### 本書の構成

| 章 | 内容 |
|---|---|
| 第1章 | シート購入（Standard / Plus）と Pay-as-you-go の違い・選び方 |
| 第2章 | シート購入時の割り当て手順と、追加で停止・確認すべき 4 つの設定 |
| 第3章 | 固定シート契約でも定額外（従量課金）になるポイント |
| 第4章 | Gemini Enterprise / Google Antigravity / Gemini Code Assist の違い・使い方・Code Assist 終息と受け皿 |
| 第5章 | AI デベロッパー ツールの制御単位 |

---

## 第1章：シート購入（Standard / Plus）と Pay-as-you-go（従量課金制）の違い・選び方

### 1-1. 比較表

| 比較項目 | シート購入（Standard / Plus） | Pay-as-you-go（従量課金制） |
|---|---|---|
| 固定費 | 月額・年額の席単価あり | 固定費 $0（更新日が表示されても固定費は請求されない） |
| 支払い方法 | 請求書・Cloud Billing の月額 / 年額請求 | 使った分だけ従量課金。セルフサービス課金アカウントでは、初回前払いクレジット（例：約 800 円 / $5、有効期限 1 年・原則返金不可）から消化される。オートチャージ OFF なら放置しても追加請求はない。Cloud Billing 上は「Vertex AI」サービス配下に表示されるが、二重課金ではない |
| 定額プール枠 | チャット・ストレージ（Standard 30 GiB/席、Plus 75 GiB/席）・Antigravity クレジット（Standard $10/席/月、Plus $15/席/月）が **「プロジェクト × ロケーション」単位で合算共有** される | プール枠なし。**1 クエリ目から従量課金** |

### 1-2. 選び方の基準

| 状況 | 推奨 |
|---|---|
| PoC・検証段階、ライト層（利用頻度が低い層）が多い導入初期 | **Pay-as-you-go** |
| 毎日継続して利用する層が中心 | **シート購入** |
| 予算を席数で固定したい | **シート購入** |
| インデックス容量枠（Standard 30 GiB/席、Plus 75 GiB/席）を活かしたい | **シート購入** |

> Pay-as-you-go で開始し、利用が定着した層から段階的にシート購入へ切り替える進め方も可能です。切り替え時は、配布先の「プロジェクト × ロケーション」を統一してください（第3章 #5 参照）。

---

## 第2章：シート購入時の割り当て手順と、追加で停止・確認すべき 4 つの設定

### 2-1. 割り当ては 2 段階

| 段階 | 場所 | 操作 |
|---|---|---|
| ① 購入・配布 | Gemini Enterprise `プランとお支払い` | シートを購入し、**「プロジェクト × ロケーション」へ配布** する |
| ② ユーザー割り当て | Gemini Enterprise `ユーザーの管理` | **メールアドレス単位** でシートを割り当てる |

> ①だけでは利用者は使えません。②で割り当てたユーザーだけがシートを消費します。

### 2-2. 入口ガード以外に確認・停止すべき 4 つの設定

「ライセンスの自動割り当て OFF」「許可グループ限定」といった入口ガード（[手順書](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-Setup-Guide.html) の Phase 1・Phase 2 参照）に加えて、次の 4 設定を確認します。

| # | 設定 | 場所 | 推奨 | 補足 |
|---|---|---|---|---|
| 1 | 割り当て超過時の従量課金（Overage） | `使用状況と費用 ＞ 使用` | **初期は OFF 推奨** | アプリ側でサードパーティモデル（Claude 等）が有効のままだと OFF にできない仕様。**先にアプリの機能管理で無効化** が必要 |
| 2 | ライセンスの自動割り当て | `ユーザーの管理` | 限定配布・検証なら **OFF** | ON のままだと、意図しないユーザーへシートが自動消費される |
| 3 | サブスクリプションの自動更新 | `プランとお支払い ＞ 対象サブスクリプション ＞ 編集` | 期間限定・検証なら **OFF** | `ユーザーの管理` 側の編集は仕様上グレーアウトされる。必ず `プランとお支払い` 側で設定する |
| 4 | 1 ユーザーあたりのクォータ上限 | `使用状況と費用 ＞ 使用` | 特定ユーザーによるプール枯渇の防止用に設定 | **Overage ON 時は、プール枯渇後に個人上限が解除される** 点に注意 |

### 2-3. 設定の順序（推奨）

1. アプリの機能管理で、サードパーティモデル（Claude 等）を無効化する。
2. `使用状況と費用 ＞ 使用` で Overage を OFF にする。
3. `ユーザーの管理` で、ライセンスの自動割り当てを OFF にする。
4. `プランとお支払い ＞ 対象サブスクリプション ＞ 編集` で、自動更新を（期間限定・検証なら）OFF にする。
5. `使用状況と費用 ＞ 使用` で、1 ユーザーあたりのクォータ上限を設定する。
6. `ユーザーの管理` で、対象ユーザーへメールアドレス単位に割り当てる。

---

## 第3章：固定シート契約でも定額外（従量課金）になるポイント

Pay-as-you-go にはプール枠がなく、全量が従量課金されます（第1章）。一方、固定シート契約（Standard / Plus 等）でも、次の 5 点は定額枠の外で従量課金されます。

| # | 勘違いポイント | 内容 | 対策の目安 |
|---|---|---|---|
| 1 | **取り込み型データストアの容量超過（最大の罠）** | シート付帯のインデックス容量（Standard 30 GiB/席、Plus 75 GiB/席等）を超えると、**超過課金設定（Overage）の ON/OFF に関係なく自動で $5 / GiB / 月が課金** される | 取り込み型の利用を最小限にし、容量を定期的に確認する。標準はフェデレーテッド検索型とする |
| 2 | **機能クォータ超過（Overage）を ON にした場合** | シート付帯の月間プール枠を使い切った後の超過分が従量課金される。特に Deep Research、画像/動画生成、Antigravity のヘビー利用、サードパーティモデル（Claude 等はプール対象外で全量従量）に注意 | 初期は超過設定 OFF を推奨。ON にする場合は Spend Cap を併用する |
| 3 | **「Gemini Enterprise アプリ」と「Agent Platform（旧 Vertex AI）」の混同** | 独自エージェントのホスティングや Gemini API の直接呼び出しは、シート枠外の別課金 | 独自開発の利用を別途見積もり、予算管理する |
| 4 | **コネクタ周辺の GCP オプション機能** | Cloud KMS（CMEK）、Sensitive Data Protection（DLP）、Cloud Storage、固定 IP 出力等は別途 GCP 課金 | 採用するオプションごとに GCP 課金を見積もる |
| 5 | **別プロジェクト／別ロケーションでの作成** | シート枠は「配布先プロジェクト × ロケーション」単位で閉じるため、別プロジェクトや別リージョンに作成すると枠が共有されない | 配布先プロジェクトとロケーションを統一する（本書の例では `gemini-ent-poc-01` / `global`） |

> 上記の単価・容量・契約条件は記載時点の想定です。実際の契約前に、最新の公式料金ページ・契約内容を確認してください。

---

## 第4章：Gemini Enterprise / Google Antigravity / Gemini Code Assist の違い・使い方・Code Assist 終息と受け皿

### 4-1. 3 製品の位置づけ比較

| 製品 | 位置づけ | 主な用途 |
|---|---|---|
| **Gemini Enterprise** | 企業向けの親基盤・社内 AI ポータル | チャット、社内データ検索、エージェント。Antigravity の利用権（ライセンス）もここで管理する |
| **Google Antigravity** | 現行の自律型 AI 開発エージェント群 | IDE 拡張・CLI・専用 App / Web による開発支援 |
| **Gemini Code Assist** | 旧世代・**終息フェーズ** | 従来の IDE 補完・チャット（新規採用は非推奨） |

### 4-2. それぞれの簡単な使い方

| 製品 | 使い方 |
|---|---|
| Gemini Enterprise | Web アプリ / モバイルアプリにサインインして利用する |
| Google Antigravity | ① Gemini Enterprise でライセンスを割り当て、② `設定 ＞ AI デベロッパー ツール` を ON にしたうえで、次のいずれかに **会社アカウントでサインイン** する：VS Code・JetBrains 拡張 / CLI `agy` / 専用 App・Web |

### 4-3. Gemini Code Assist の終息スケジュール

| 時期 | 内容 |
|---|---|
| 2026/6 | 個人無料版の終了 |
| 2026/10 | 法人の新規販売、および Gemini Enterprise への付帯が終了 |
| 2027/1 | 年額契約の更新終了 |
| 2027/3 | Gemini Enterprise バンドル権利の終了 |
| 2027/12 | 月額契約の更新終了 |

- 残存期間中も、利用できるモデルは Gemini 3.x 系に限られ、Gemini 4 系は提供されません。
- GCP コンソールの左メニューに `Code Assist` が残っているのは、**既存契約向けの経過措置** です。新規採用の入口ではありません。

### 4-4. 終息後の受け皿

| 従来の用途 | 移行先 | 備考 |
|---|---|---|
| IDE 補完・チャット | Google Antigravity | VS Code・JetBrains 拡張を利用する |
| 旧 Gemini CLI | Antigravity CLI（`agy`） | 一部のスキル・MCP 設定は **手動移行** が必要 |
| 個人利用 | Antigravity 無料プラン | 業務データの利用は、会社アカウント＋有償ライセンスに限定する |

> 日付・提供範囲は記載時点の情報です。最新の案内（公式のリリースノート・移行ガイド）を確認してください。

---

## 第5章：AI デベロッパー ツール（Code Assist / Antigravity / Gemini CLI）の有償・無償制御単位

### 5-1. 制御単位の一覧

| 区分 | 設定場所 | 制御単位 | ツール別 ON/OFF |
|---|---|---|---|
| 無償版 | GWS `AI デベロッパー ツールの設定` | `Gemini Code Assist for individuals` のチェックボックス **1 つ**。無償版の Google Antigravity・Gemini CLI・VS Code / JetBrains IDE プラグインを一括 ON/OFF する（OU・グループ単位のみ） | 不可 |
| 有償版（GWS 側） | GWS 管理コンソール | ツール別の個別 ON/OFF スイッチは存在しない。GWS 側にあるのは `Google Cloud Platform` サービス本体の ON/OFF のみ | 不可 |
| 有償版（GCP 側） | `Gemini Enterprise ＞ 設定 ＞ AI デベロッパー ツール` | 有償の AI デベロッパー ツール群（Antigravity App / Antigravity CLI / Antigravity for IDEs）を **一括 ON/OFF するトグルが 1 つだけ** | 不可 |

### 5-2. 有償版のユーザー単位除外（例外手法）

「Web アプリは許可するが、有償の AI デベロッパー ツール群だけ禁止」にする場合は、次のカスタム IAM ロールを付与します。

- ベース：`roles/discoveryengine.agentspaceUser`
- 除外：`businessaicode.*` 権限をすべて除外する

これも AI デベロッパー ツール全体単位の制御であり、ツール別の制御ではありません。

### 5-3. 旧 Gemini Code Assist との補足

- 新規契約の Gemini Enterprise では、旧 Gemini Code Assist の付帯が終了し、Antigravity 製品群へ一本化されています（終息スケジュールは第4章 4-3 参照）。
- 既存契約でレガシーな有償 Code Assist を併用する場合のみ、API / IAM 系統（`cloudaicompanion.googleapis.com`）が別になります。ただし、この場合も GWS 側にツール別スイッチは存在しません。

---

## 関連リンク
- [Gemini Enterprise 構築・GWS連携・クリーンアップ手順書](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-Setup-Guide.html)
- [Gemini Enterprise 構成検証 試験仕様書](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-TestSpec.html)
