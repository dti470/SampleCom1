# Microsoft Entra Connect カスタム同期ルール追加・構成差分確認手順

オンプレミス AD の `postOfficeBox` 属性の値を Microsoft Entra ID の `extensionAttribute1` へ同期するカスタムルール（優先順位：`50`）を追加し、作業前後で追加ルール以外の Entra Connect 設定に変更がないことを **Azure AD Connect Sync Configuration Documenter** で確認する手順です。

本手順では、構成のエクスポートを **Entra Connect サーバー** で行い、ツールの解凍および差分比較は **手元の PC** で実施します。

> **公開リポジトリ運用時の注意**
> 本手順で出力される `AADC_Before` / `AADC_After` 内の XML や `Report` フォルダ内の HTML には、ドメイン名やテナント名などの環境固有情報が含まれます。これらを Git 等で扱う場合は `.gitignore` に追加し、外部へ公開しないでください。

---

## 事前準備：Configuration Documenter の配置【手元の PC】

1. 以下のリリースページから最新版の `AzureADConnectSyncDocumenter.zip` をダウンロードします。
   * https://github.com/microsoft/AADConnectConfigDocumenter/releases
2. ダウンロードした ZIP ファイルを右クリック ＞ **プロパティ** ＞ **「許可する（ブロックの解除）」** にチェックを入れて **OK** をクリックします。
3. 手元の PC の作業フォルダ（例：`C:\work\AzureADConnectSyncDocumenter`）へ ZIP ファイルを解凍します。
   * **確認:** 解凍先に `AzureADConnectSyncDocumenterCmd.exe`、`Data` フォルダ、`Report` フォルダが存在すること。

---

## 1. 定期同期の停止と作業前構成のエクスポート【Entra Connect サーバー】

Entra Connect サーバーで Windows PowerShell（管理者）を開き、順に実行します。

### 1-1. 現在の同期状態を確認する

```powershell
Get-ADSyncScheduler
```

* **確認:** `SyncCycleEnabled` が `True`、`SyncCycleInProgress` が `False` であること（`True` の場合は実行中の同期が終わるまで待機します）。

### 1-2. 定期同期を停止する

```powershell
Set-ADSyncScheduler -SyncCycleEnabled $false
Get-ADSyncScheduler
```

* **確認:** `SyncCycleEnabled` が `False` に変わっていること。

### 1-3. 作業前の構成をエクスポートする

```powershell
Get-ADSyncServerConfiguration -Path "C:\work\AADC_Before"
```

* **確認:** `C:\work\AADC_Before` 配下に `Connectors`、`GlobalSettings`、`SynchronizationRules` の 3 フォルダが作成されていること。

---

## 2. カスタム同期ルールの追加【Entra Connect サーバー】

1. Entra Connect サーバーで **Synchronization Rules Editor** を起動します。
2. 左上の **Direction** が `Inbound` になっていることを確認し、右上の **Add new rule** をクリックします。
3. **Description** を以下のように設定し、**Next** をクリックします。
   * **Name:** `In from AD - postOfficeBox to extensionAttribute1`（任意）
   * **Connected System:** オンプレミス AD のコネクタを選択
   * **Connected System Object Type:** `user`
   * **Metaverse Object Type:** `person`
   * **Link Type:** `Join`
   * **Precedence:** `50`（既定ルール `100` 以降より優先させるため 100 未満を指定）
   * **確認:** 既存のカスタムルールと Precedence の数値が重複していないこと。
4. **Scoping filter** / **Join rules** を設定します。
   * **Scoping filter:** 全ユーザー対象なら空欄のまま **Next**（特定ユーザーのみで先行検証する場合は `sAMAccountName` 等で絞り込みます）。
   * **Join rules:** 空欄のまま **Next** をクリックします。
5. **Transformations** で **Add transformation** をクリックし、以下のように設定します。
   * **FlowType:** `Expression`
   * **Target Attribute:** `extensionAttribute1`
   * **Source:** 要件に応じて以下のいずれかを設定します。

```text
# AD 側で postOfficeBox を空にした場合、Entra ID 側の値も消去する（推奨）
IIF(IsPresent([postOfficeBox]), Item([postOfficeBox], 1), AuthoritativeNull)

# AD 側が空の場合は何もしない（既存値を維持）
IIF(IsPresent([postOfficeBox]), Item([postOfficeBox], 1), NULL)
```

   * **Apply Once:** チェックなし
   * **Merge Type:** `Update`
6. **Add** をクリックしてルールを保存します。
   * **確認:** ルール一覧に Precedence `50` の新規ルールが表示されていること。

---

## 3. 作業後構成のエクスポートと差分チェック

完全同期を実行する前に、追加したルール以外の Entra Connect 設定に変更が入っていないことを確認します。

### 3-1. 作業後の構成をエクスポートする【Entra Connect サーバー】

```powershell
Get-ADSyncServerConfiguration -Path "C:\work\AADC_After"
```

* **確認:** `C:\work\AADC_After` 配下に `Connectors`、`GlobalSettings`、`SynchronizationRules` の 3 フォルダが出力されていること。

### 3-2. エクスポートしたフォルダを手元の PC へコピーする【サーバー → 手元の PC】

Entra Connect サーバー上の以下 2 フォルダを、手元の PC の `Data` フォルダ配下へコピーします。

* `C:\work\AADC_Before` → `C:\work\AzureADConnectSyncDocumenter\Data\AADC_Before`
* `C:\work\AADC_After` → `C:\work\AzureADConnectSyncDocumenter\Data\AADC_After`

* **確認:** 手元の PC の `Data\AADC_Before` および `Data\AADC_After` の直下に、それぞれ `Connectors`、`GlobalSettings`、`SynchronizationRules` の 3 フォルダが配置されていること。

### 3-3. 差分レポートを生成する【手元の PC】

手元の PC で PowerShell またはコマンドプロンプトを開き、以下を実行します。

```powershell
cd C:\work\AzureADConnectSyncDocumenter
.\AzureADConnectSyncDocumenterCmd.exe "AADC_After" "AADC_Before"
```

* **確認:** `C:\work\AzureADConnectSyncDocumenter\Report` フォルダ内に差分 HTML レポートと `.ps1.txt` ファイルが生成されていること。

### 3-4. レポートで差分を確認する【手元の PC】

1. `Report` フォルダ内の HTML ファイルをブラウザで開きます。
2. 画面上部の **「Only Show Changes」** にチェックを入れます。
3. **確認ポイント:**
   * 今回追加したカスタムルール（Precedence `50`）と、レポート生成日時・次回同期時刻などの日付系項目以外に差分がないこと。
   * *(参考：ルールを追加せずに事前テスト比較した場合は日付系以外の差分は検出されず、生成される `.ps1.txt` にも `There are no changes detected in the sync rule configuration of the servers.` と出力されます)*

---

## 4. 完全同期（Initial Sync）の実行と反映確認【Entra Connect サーバー / Entra 管理センター】

差分に問題がなければ、Entra Connect サーバーの PowerShell（管理者）で完全同期を実行し、ルール変更を反映させます。

```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```

1. **Synchronization Service Manager (`miisclient`)** の **Operations** タブで、一連の同期プロファイル（Full Import / Full Synchronization / Export）がすべて `success` で完了したことを確認します。
2. **Microsoft Entra 管理センター**を開き、対象ユーザーの **プロパティ ＞ オンプレミス ＞ 拡張属性（表示）** に `postOfficeBox` の値が `拡張属性 1` として反映されていることを確認します。

---

## 5. 定期同期スケジューラの再開【Entra Connect サーバー】

作業完了後、Entra Connect サーバーで停止していた定期同期を必ず再開します。

```powershell
Set-ADSyncScheduler -SyncCycleEnabled $true
Get-ADSyncScheduler
```

* **確認:** `SyncCycleEnabled` が `True` に戻っていること。