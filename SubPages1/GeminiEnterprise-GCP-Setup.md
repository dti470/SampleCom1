# Gemini Enterprise（従量課金制）構成検証（PoC）環境構築手順書
## Phase 1：GCP基盤構築編

本書は、GCP側で購入する **Gemini Enterprise（従量課金制 / Pay-as-you-go）** の構成検証（PoC）環境を構築する手順書です。  
Phase 1 では GCP 基盤（プロジェクト・API・ライセンス購入と配布・上限設定）までを対象とします。

> 本書の画面名・ボタン名は実機で確認した時点の表記です。Google Cloud コンソールは頻繁にUIが変更されるため、差異がある場合は読み替えてください。

### 本書で使用するプレースホルダー（公開リポジトリ用）
実際の値は一切記載せず、以下の表記に統一しています。

| 項目 | 表記 | 備考 |
|---|---|---|
| ドメイン | `example.com` | |
| 管理者アカウント | `admin@example.com` | GWS特権管理者 + GCP組織管理者（GWSライセンスなし） |
| 検証・開発者アカウント | `dev-user@example.com` | GCPプロジェクトオーナー + GWS Enterprise Standard |
| プロジェクトID | `gemini-ent-poc-01`（または `<PROJECT_ID>`） | |
| 組織ID | `<ORG_ID>` | |
| 請求先アカウントID | `<BILLING_ACCOUNT_ID>` | |

> 【スクリーンショット運用ルール】  
> 画像は `./GeminiEnterprise_Pic/` 配下に配置します。現時点の画像リンクはプレースホルダー（未配置）です。  
> 撮影した画像は **第4章のマスキングチェックリスト** を満たしてから配置・公開してください。

---

# 第1章：概要・構成方針

## 1-1) 目的
- 構成検証（PoC）を **月額固定のシート費ゼロ・最安** で構築すること。
- 利用した分だけ課金される従量課金制を使い、検証していない期間のコストを発生させないこと。

## 1-2) なぜ「GCP側購入」＋「従量課金制」を選定したか
Gemini Enterprise は、Google Workspace（GWS）側で購入する方法と、GCP側で購入する方法があります。  
PoC では **GCP側購入（従量課金制 / Pay-as-you-go）** を選定しました。

| 観点 | GWS側購入（Business 等・固定シート費） | GCP側購入（従量課金制）★採用 |
|---|---|---|
| シート費 | ユーザー数 × 月額固定費が発生 | **$0**（使った分だけ課金） |
| 予算上限 | 固定費のため上限管理の概念が薄い | **プリペイド残高・オートチャージOFF・利用額上限（Spend Cap）で多重に制御可能** |
| 拡張性 | GWS管理コンソール中心 | AI デベロッパー ツール（Antigravity 等）や ADK など、GCP側の機能と同一基盤で拡張可能 |
| PoC向き | 検証期間が短くても固定費が発生 | 検証後に放置しても固定費が発生しない |

## 1-3) 役割分担

| No | 役割 | アカウント | 担当範囲 |
|---|---|---|---|
| ① | 管理者 | `admin@example.com` | GWSライセンスがなくても、GCP側の基盤構築・API有効化・ライセンス購入と配布を実施できる（第2章） |
| ② | PJオーナー / 開発者 | `dev-user@example.com` | PJオーナー付与後のアプリ作成・動作検証を担当（第3章） |

## 1-4) ライセンス管理の3階層と権限設計（本番想定の重要ポイント）
Gemini Enterprise のライセンスは、次の3階層で管理されます。

| 階層 | 操作 | 単位 | 操作できる人 |
|---|---|---|---|
| ① 購入 | サブスクリプション購入、プリペイドクレジット購入 | 請求先アカウント | 請求先アカウントの管理者 |
| ② 配布 | 請求先アカウントから各PJへライセンス枠を配布 | 各PJ × ロケーション | **請求管理者のみ** |
| ③ ユーザー割り当て・解除 | PJ内でユーザーへライセンスを割り当て・解除 | 各PJ内 | PJオーナー、Gemini Enterprise 管理者 |

### 補足（設計上の注意）
- PJオーナーがPJ内でユーザーのライセンスを剥奪しても、**枠はそのPJの配布枠内に留まる** ため、他PJへ横取りされることはありません。
- 一方、**同一PJ内でライセンス操作を制限したい本番運用** では、PJメンバーに `roles/owner` を付与せず、最小権限ロール（`Gemini Enterprise ユーザー` 等）を付与してください。
- あわせて、**「ライセンスを自動的に割り当てる」をOFF** にする設計を推奨します（意図しないユーザーへ枠が消費されることを防ぐため）。

---

# 第2章：Phase 1 GCP基盤構築手順（実行：管理者 `admin@example.com`）

> 全ステップを `admin@example.com` でログインして実施します。  
> `gcloud` コマンドは Cloud Shell、またはローカルの Google Cloud CLI（`gcloud auth login` 済み）で実行できます。

## Step 1-1：GCPプロジェクト作成と請求先アカウント紐づけ

### 1) プロジェクトを作成する（GUI）
1. Google Cloud コンソールに `admin@example.com` でログインします。
2. 画面上部のプロジェクト選択 → 「新しいプロジェクト」をクリックします。
3. 以下を入力して「作成」をクリックします。
   - プロジェクト名：`gemini-ent-poc-01`
   - 組織 / 場所：自組織（`example.com`）配下のフォルダまたは組織直下

![プロジェクト作成画面](./GeminiEnterprise_Pic/01_project-create.png)

> 【マスキング対象】  
> ・URL内の組織ID（`organizationId=...`）、プロジェクト番号  
> ・組織名・フォルダ名（実在の社名がわかるもの）  
> ・右上のアカウントアイコン、氏名、メールアドレス  
> ・ブラウザのブックマークバー、タブ名

### 2) 請求先アカウントをリンクする（GUI）
1. 「お支払い」→ 対象の請求先アカウントを開きます。
2. 「アカウント管理」→「プロジェクトをリンク」で `gemini-ent-poc-01` を選択します。
   - または、プロジェクト作成時の「請求先アカウント」欄で選択します。

![請求先アカウントのリンク画面](./GeminiEnterprise_Pic/02_billing-link.png)

> 【マスキング対象】  
> ・請求先アカウントID（`XXXXXX-XXXXXX-XXXXXX` 形式）、URL内の請求先ID  
> ・請求先アカウント名（社名が入っている場合）  
> ・クレジットカード下4桁、支払いプロファイルの住所・名義

### 3) gcloud で実施する場合（参考）
```
# プロジェクト作成（組織配下）
gcloud projects create gemini-ent-poc-01 --name="gemini-ent-poc-01" --organization=<ORG_ID>

# 請求先アカウントのリンク
gcloud billing projects link gemini-ent-poc-01 --billing-account=<BILLING_ACCOUNT_ID>

# 以降のコマンドでプロジェクト指定を省略できるようにする
gcloud config set project gemini-ent-poc-01
```

### 4) 確認ポイント
- 次のコマンドで `billingEnabled: true` になっていること。
```
gcloud billing projects describe gemini-ent-poc-01
```

---

## Step 1-2：検証ユーザーへのプロジェクト権限付与

### 1) GUI
1. 「IAMと管理」→「IAM」を開き、「アクセスを許可」をクリックします。
2. 「新しいプリンシパル」に `dev-user@example.com` を入力します。
3. 「ロールを選択」から次の順に選択します。
   - **`基本` > `その他のロール` > `オーナー（レガシー）`**
4. 「保存」をクリックします。

> 【実機UIの注意点】  
> 最新のコンソールでは、オーナーは **`基本 > その他のロール > オーナー（レガシー）`** という表記になっています。  
> ロール一覧の上部にある、新しい基本ロールの **「管理者」とは別物** のため、選び間違えないようにしてください。

![IAMでオーナー（レガシー）を付与する画面](./GeminiEnterprise_Pic/03_iam-add-owner.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・IAM一覧に表示される他ユーザーのメールアドレス・氏名・サービスアカウント名  
> ・右上のアカウント情報

### 2) gcloud で実施する場合（参考）
```
gcloud projects add-iam-policy-binding gemini-ent-poc-01 \
  --member="user:dev-user@example.com" \
  --role="roles/owner"
```
PowerShell で実行する場合は、行末の `\` を `` ` ``（バッククォート）に置き換えるか、1行で記述してください。

### 3) 本番環境での推奨
> 本手順でオーナーを付与するのは **PoCで作業を簡略化するため** です。  
> 本番環境では、`Discovery Engine ユーザー` や `Gemini Enterprise ユーザー` 等の **事前定義ロール** を、必要な権限に絞って付与してください。  
> 詳細は第1章「1-4) ライセンス管理の3階層と権限設計」を参照してください。

### 4) 確認ポイント
```
gcloud projects get-iam-policy gemini-ent-poc-01 \
  --flatten="bindings[].members" \
  --filter="bindings.members:user:dev-user@example.com" \
  --format="table(bindings.role)"
```
`roles/owner` が表示されること。

---

## Step 1-3：必要なGCP APIの有効化と確認

### 1) 有効化するAPI

| API | 用途 |
|---|---|
| `discoveryengine.googleapis.com` | Gemini Enterprise（Discovery Engine）本体 |
| `aiplatform.googleapis.com` | Gemini Platform（旧Vertex AI）。従量課金の計測に使用 |
| `businessaicode.googleapis.com` | Antigravity 用（Business AI Code API） |
| `cloudresourcemanager.googleapis.com` | プロジェクト／リソース管理 |
| `serviceusage.googleapis.com` | API有効化の管理 |
| `iam.googleapis.com` | IAM 管理 |

### 2) gcloud で有効化
```
gcloud services enable \
  discoveryengine.googleapis.com \
  aiplatform.googleapis.com \
  businessaicode.googleapis.com \
  cloudresourcemanager.googleapis.com \
  serviceusage.googleapis.com \
  iam.googleapis.com \
  --project=gemini-ent-poc-01
```
GUI で行う場合は、「APIとサービス」→「ライブラリ」で各APIを検索し、「有効にする」をクリックします。

### 3) 有効化の確認
```
gcloud services list --enabled --project=gemini-ent-poc-01 \
  --filter="config.name:(discoveryengine.googleapis.com OR aiplatform.googleapis.com OR businessaicode.googleapis.com OR cloudresourcemanager.googleapis.com OR serviceusage.googleapis.com OR iam.googleapis.com)" \
  --format="value(config.name)"
```
6件すべてが表示されること。

![有効化されたAPI一覧](./GeminiEnterprise_Pic/04_api-enabled-list.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・本検証と無関係なAPI名（社内の利用状況が推測できるもの）  
> ・右上のアカウント情報

### 補足：`aiplatform.googleapis.com` の有効化は必須
Gemini Platform（旧Vertex AI）と Gemini Enterprise は **コンソール上の画面は別** です。  
ただし、従量課金の計測は裏側で `aiplatform.googleapis.com` を通るため、Gemini Enterprise だけを使う場合でも **有効化が必須** です。

---

## Step 1-4：Gemini Enterprise（従量課金制）の有効化とプリペイド購入

### 1) サブスクリプションを作成する（GUI）
1. コンソール上部の検索バーに「Gemini Enterprise」と入力して移動します（対象プロジェクト：`gemini-ent-poc-01`）。
2. 左メニュー最下部の「プランとお支払い」をクリックします。
3. 「サブスクリプションを作成」→「**Gemini Enterprise 従量課金制**」を選択します。
4. 配信先の **プロジェクト** と **場所** を選択します。
   - 場所は、機能制約の少ない **`global (グローバル)`** を推奨します。
5. `Business AI Code API` が未有効の場合は、画面上の「有効にする」から有効化できます（Step 1-3 で有効化済みなら不要）。

![サブスクリプション作成（従量課金制）画面](./GeminiEnterprise_Pic/05_subscription-create.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・請求先アカウント名・ID  
> ・右上のアカウント情報、ブックマークバー

### 2) プリペイドクレジットを購入する（セルフサービス請求アカウントの場合）
セルフサービス請求アカウントの場合は、**前払いのプリペイドクレジット購入が必須** です。

| 項目 | 内容 |
|---|---|
| 最低購入額 | **$5 / ¥800** |
| 有効期限 | 1年 |
| 払い戻し | 不可 |
| オートチャージ | **検証時はOFF**（残高そのものを物理的な上限ストッパーにする） |

![プリペイドクレジット購入画面](./GeminiEnterprise_Pic/06_prepaid-credit.png)

> 【マスキング対象】  
> ・クレジットカード番号（**下4桁も含めて**）、カード名義、有効期限  
> ・請求先住所、支払いプロファイルID  
> ・3Dセキュア認証画面（カード発行会社名、ワンタイムコード等）は **撮影しない**

### 3) 【実機ハマりポイント】3Dセキュア認証後の `The service is currently unavailable.`
3Dセキュア認証後の画面遷移で、一時的に次のエラーが表示されることがあります。
```
The service is currently unavailable.
```
**裏側では処理が完了している場合があります。** 慌てて再作成・再購入（二重課金）をせず、次を確認してください。
- 「プランとお支払い」タブ：サブスクリプションの **ステータスが有効** になっている。
- 「クレジット残高」タブ：購入額が **残高に反映** されている。

![エラー表示後の確認（プランとお支払い / クレジット残高）](./GeminiEnterprise_Pic/07_plan-and-credit-check.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・サブスクリプションID、請求先アカウントID  
> ・購入履歴の注文番号・カード情報

---

## Step 1-5：月間の利用額上限（Spend Cap）の設定

### 1) 設定手順（GUI）
1. Gemini Enterprise 左メニュー「使用状況と費用」を開きます。
2. 「プロジェクトにおける 1 か月の費用の上限」の「**上限を設定**」をクリックします（Cloud Billing の画面へ遷移）。
3. Cloud Billing「予算と上限」で、**「利用額上限の適用」** を選択して新規作成します。
4. 範囲（スコープ）を以下のとおり指定します。
   - 対象プロジェクト：`gemini-ent-poc-01`
   - 対象サービス：**`Vertex AI (aiplatform.googleapis.com)`**
5. 上限額を入力して保存します。

> 【重要】  
> ・範囲は **「1プロジェクト × 1サービス」のみ** 指定可能です。  
> ・対象は `Gemini API` **ではなく** `Vertex AI` を選択します。画面の案内上も、Vertex AI に Gemini Enterprise app / Agent Platform / Antigravity が含まれると説明されています。

![使用状況と費用 → 上限を設定](./GeminiEnterprise_Pic/08_spend-cap-entry.png)
![Cloud Billing 予算と上限（利用額上限の適用）](./GeminiEnterprise_Pic/09_spend-cap-create.png)

> 【マスキング対象】  
> ・URL内の請求先ID・プロジェクト番号  
> ・請求先アカウント名、他プロジェクト名（一覧に出る場合）  
> ・上限額そのもの（組織の予算感が推測できる場合は伏せる、またはサンプル値に差し替える）

### 2) 「プロジェクト全体予算」との違い

| 項目 | 予算（アラート） | 利用額上限（Spend Cap） |
|---|---|---|
| 動作 | しきい値到達時に **通知のみ** | 上限到達でサービスが **一時停止** |
| 利用継続 | 通知後も利用・課金は継続 | 停止するため追加課金を抑止 |
| 用途 | 費用の異常検知 | **費用の物理的な上限管理（PoC向き）** |

### 3) 仕様と注意点
- 上限に到達すると対象サービスは **一時停止** し、**翌月1日に自動リセット** されます。
- 利用額の集計から上限の反映までには **わずかなタイムラグ** があります。上限ぴったりで止まらない可能性があるため、**余裕を持った額** に設定してください。

### 4) 本番（固定シート契約）での使い分け
固定シート契約でも従量課金が発生する場合があります。止めたい水準に合わせて次のように使い分けます。

| 運用方針 | 「割り当て超過時の従量課金制利用」 | Vertex AI 利用額上限 |
|---|---|---|
| 超過課金を **ゼロ** にしたい | **OFF** | 不要 |
| 一定額までは超過課金を **許容** する | **ON** | **併用**（許容額を上限として設定） |

---

## Step 1-6：認証（IDプロバイダ）の設定

### 1) 手順（GUI）
1. Gemini Enterprise 左メニュー「設定」→「認証」タブを開きます。
2. サブスクリプションと同じ **`global`** の行を編集します。
3. IDプロバイダとして **`Google Identity`** を選択し、保存します。

![認証タブ（global行を編集し Google Identity を選択）](./GeminiEnterprise_Pic/10_auth-google-identity.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・Workforce プール名・プロバイダ名（実在の組織名が入っている場合）  
> ・右上のアカウント情報

### 2) 【実機ハマりポイント】「Workforce プールを取得する権限がありません」
画面上部に赤枠で **「Workforce プールを取得する権限がありません」** と表示されることがあります。  
Google Workspace を利用する構成では、Workforce Identity 連携（WIF）は **不要** のため、**無視して問題ありません**。

### 3) 確認ポイント
- `global` 行のIDプロバイダが `Google Identity` になっていること。

---

## Step 1-7：検証ユーザーへの従量課金ライセンス割り当て

### 1) 手順（GUI）
1. Gemini Enterprise 左メニュー「ユーザーの管理」を開き、ロケーションを **`global`** にします。
2. 「ユーザーの追加」をクリックし、`dev-user@example.com` を追加します。
3. 従量課金ライセンス（**シート費 $0**）を割り当てて保存します。

![ユーザーの管理 → ユーザーの追加](./GeminiEnterprise_Pic/11_user-add-license.png)

> 【マスキング対象】  
> ・ユーザー一覧のメールアドレス・氏名（`dev-user@example.com` 以外の実在ユーザーを含む）  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・ライセンス枠の数など、契約規模が推測できる値（必要に応じて）

### 2) 誤登録した場合
対象ユーザーを選択し、**「割り当てを解除して削除します」** を実行します。  
**ライセンス枠の解放** と **一覧からの削除** を同時に行えます。

### 3) 確認ポイント
- ユーザー一覧に `dev-user@example.com` が表示され、ライセンスが割り当て済みであること。

> 【本番運用の注意】  
> 第1章「1-4)」のとおり、PJ内の操作権限を絞る場合は `roles/owner` を付与せず最小権限ロールを使い、「ライセンスを自動的に割り当てる」をOFFにする設計を推奨します。

---

## Step 1-8：AI デベロッパー ツールの有効化確認

### 1) 手順（GUI）
1. Gemini Enterprise 左メニュー「設定」→「AI デベロッパー ツール」タブを開きます。
2. ロケーションを **`global`** に切り替えます。
3. 次の項目を確認します。

| 確認項目 | 期待値 |
|---|---|
| AI デベロッパー ツールのトグル | **ON** |
| ファイルアクセス（セキュリティ既定値） | **確認が必要** |
| ターミナル実行（セキュリティ既定値） | **確認が必要** |
| サードパーティ（Anthropic / Claude）モデル | **デフォルトOFF** |

![AI デベロッパー ツール設定（global）](./GeminiEnterprise_Pic/12_ai-dev-tools-setting.png)

> 【マスキング対象】  
> ・URL内のプロジェクトID / プロジェクト番号（実値の場合）  
> ・右上のアカウント情報、ブックマークバー

> 【補足】  
> サードパーティモデルを有効化する場合は、利用条件・データの取り扱い・単価を確認のうえ、組織のポリシーに従って判断してください。

---

# 第3章：【参考】PJ管理者・開発者向け 動作確認手順（実行：`dev-user@example.com`）

> 本番運用ではPJ管理者／開発者側で実施する想定の手順のため、参考セクションとして記載します。  
> 以降は `dev-user@example.com` でログインして実施します。

## 参考1：最小テストアプリ作成とチャット疎通確認

### 1) 最小アプリを作成する（GUI）
1. Gemini Enterprise 左メニュー「アプリ」を開きます。
2. ロケーションを **`global`** にし、**データストアは接続せず** 最小構成でアプリを作成します。
3. 作成時に Claude の案内ポップアップが表示された場合、不要であれば閉じます。

![最小アプリ作成画面](./GeminiEnterprise_Pic/13_app-create-minimal.png)

### 2) WebアプリURLへアクセスする
1. 作成後に発行された **WebアプリURL** へ、`dev-user@example.com` でアクセスします。

> 【マスキング対象（アプリURLは特に注意）】  
> ・WebアプリURL全体（アプリID・プロジェクト番号・ロケーションを含むため **ブラウザのアドレスバーを必ず隠す**）  
> ・左下・右上のアカウント名、メールアドレス、アイコン  
> ・アプリ名（組織名が入っている場合）

![Webアプリのチャット画面](./GeminiEnterprise_Pic/14_webapp-chat.png)

### 3) トラブルシュート：`400 エラー（使用可能なライセンスがない）`
ライセンス未割当、または残枠ゼロのアカウントで開くと、次のエラーが表示されます。
- `400 エラー（使用可能なライセンスがない）`

**対処**：ログイン中のメールアドレスが、Step 1-7 でライセンスを割り当てたアカウント（`dev-user@example.com`）と一致しているか確認します。複数のGoogleアカウントでログインしている場合は、アカウントの切り替えにも注意してください。

![400エラー画面（参考）](./GeminiEnterprise_Pic/15_error-400-no-license.png)

### 4) 最安の疎通テスト
トークン消費を抑えるため、次の短いプロンプトを送信し、応答を確認します。
```
テストです。「OK」と2文字だけ返してください。
```

> 【注意】  
> Deep Research や動画・画像生成は **単価が高い** ため、疎通テストでは使用しないでください。

---

## 参考2：Antigravity（Windows GUI / Antigravity App）の接続・疎通確認

### 1) クライアントの導入
- 企業ライセンスに対応したクライアントとして、**Antigravity App**（または VS Code 拡張機能）を導入します。

### 2) ログイン
1. `Continue with Google` をクリックします。
2. `dev-user@example.com` でログインします。

![Antigravity ログイン画面](./GeminiEnterprise_Pic/16_antigravity-login.png)

### 3) 有料プランが適用されていることの確認
1. `Settings > Models & Usage` を開きます。
2. 無料枠（`Starter Quota`）ではなく、次の表示になっていることを確認します。
```
Your plan: Gemini Enterprise Pay-as-you-go (Managed by your organization.)
```

![Settings > Models & Usage（Your plan の表示）](./GeminiEnterprise_Pic/17_antigravity-plan.png)

> 【本番運用の推奨】  
> 本番では、GWS管理コンソール側で **個人向け無料枠へのアクセスをOFF** にしておくことを推奨します（意図せず無料枠・個人アカウント経由で利用されることを防ぐため）。

### 4) 最安の疎通テスト
1. **既存リポジトリを開かず**、空の状態（`No Project`）のままにします。
2. チャットモデルを軽量モデル（`Gemini Helium` 等）に切り替えます。
3. 次の短文プロンプトを送信し、応答を確認します。
```
テストです。「OK」と2文字だけ返してください。ファイルの作成やコマンド実行は不要です。
```

![Antigravity チャット疎通確認](./GeminiEnterprise_Pic/18_antigravity-chat-test.png)

> 【マスキング対象】  
> ・左側のフォルダ名・ワークスペースのパス（ユーザー名・社内プロジェクト名を含むもの）  
> ・Windows のユーザー名（タイトルバー・パス表示）、タスクバー  
> ・アカウント名・メールアドレス、プラン表示内の組織名

### 5) 補足：利用状況の反映ラグ
GCPコンソールの **「使用状況と費用」** や **「デベロッパー ツールの指標」** への反映には、**数時間〜最大24時間程度のラグ** があります。テスト直後に反映されなくても、再実行せず時間をおいて確認してください。

---

# 第4章：GitHub公開前マスキングチェックリスト

スクリーンショットを `./GeminiEnterprise_Pic/` に配置して `git push` する前に、**すべての画像** について確認してください。  
GitHub Pages は公開されるため、一度公開した画像は Git 履歴にも残ります。

## 4-1) 識別子・ID類
- [ ] URL内の **組織ID**（`organizationId=...`）が隠れている
- [ ] URL内・画面内の **プロジェクト番号**（数字のID）が隠れている
- [ ] 実際の **プロジェクトID** が隠れている、または `gemini-ent-poc-01` に統一されている
- [ ] **請求先アカウントID**（`XXXXXX-XXXXXX-XXXXXX` 形式）が隠れている
- [ ] **サブスクリプションID** が隠れている
- [ ] **WebアプリURL**（アプリID・ロケーション等を含む）が隠れている
- [ ] Workforce プール名・ロケーション付きのリソース名が隠れている

## 4-2) 個人情報・アカウント情報
- [ ] **氏名**（右上のアカウントアイコン、ユーザー一覧、IAM一覧）が隠れている
- [ ] **メールアドレス** が `admin@example.com` / `dev-user@example.com` 以外、実値が残っていない
- [ ] 実際の **ドメイン名**（社名が推測できる文字列を含む）が隠れている
- [ ] 組織名・フォルダ名・請求先アカウント名など、**社名が推測できる名称** が隠れている

## 4-3) 決済情報
- [ ] **クレジットカード番号**（下4桁を含む）が隠れている
- [ ] カード名義、有効期限、請求先住所、支払いプロファイルIDが隠れている
- [ ] 3Dセキュア認証画面（カード発行会社名・ワンタイムコード）を掲載していない
- [ ] 購入履歴の注文番号・領収書番号が隠れている
- [ ] 上限額・クレジット残高など、予算規模が推測できる値を掲載しない、またはサンプル値に差し替えている

## 4-4) ブラウザ・OS・ツール周辺情報
- [ ] **ブックマークバー**、拡張機能アイコン、タブ名が写っていない
- [ ] **アドレスバー** の URL に識別子が含まれていない（必要ならトリミング）
- [ ] Windows の **ユーザー名**（パス表示・タイトルバー）、タスクバー、通知が写っていない
- [ ] Antigravity のワークスペースパス・フォルダ名に社内情報が含まれていない
- [ ] 他プロジェクト名・他API名など、本検証と無関係な社内情報が写っていない

## 4-5) ファイル自体の確認
- [ ] 画像の **EXIF / メタデータ** に個人情報が含まれていない（スクリーンショットは通常含まないが念のため確認）
- [ ] マスキングは **塗りつぶし**（ぼかしは復元される可能性があるため不可）で行っている
- [ ] ファイル名に実名・社名・IDを含めていない（例：`01_project-create.png`）
- [ ] 本文中の `gcloud` コマンド例に実値（ORG_ID、請求先ID、実ドメイン）が含まれていない

## 4-6) 公開前の最終確認
- [ ] `git diff` / `git status` で、意図しないファイル（ローカルメモ、元画像のマスキング前データ）が含まれていない
- [ ] GitHub Pages 上で、すべての画像が表示される（リンク切れがない）


---

## 関連リンク
- [Phase 2：GWS側アクセス制御設定・CAA確認・実機遮断検証編](https://dti470.github.io/SampleCom1/SubPages1/GeminiEnterprise-GWS-Setup.html)

