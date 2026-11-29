# hiroを日本語表示で使うための改修・Windowsビルド手順

対象は学マス自動プレイツール **hiro-gakumas-hero（初星助手）**。日本語化するのは初星助手のメニューやボタン。ゲームは日本語のDMM版をそのまま使う。以下は本家 `8e3f312` のソースとビルド設定を確認した手順。Windows実機での翻訳ビルドと起動試験は未実施。

## この手順で使う3か所

| 呼び方 | 場所 | ここでやること |
|---|---|---|
| **本家** | [matto49/hiro-gakumas-hero](https://github.com/matto49/hiro-gakumas-hero) | 元のソースとビルド設定を確認する。最初に個人へコピーするときに開く |
| **個人** | [yuri-regulus-25/hiro-gakumas-hero](https://github.com/yuri-regulus-25/hiro-gakumas-hero) | 自分の変更を送る。GitHubでビルドする場合は、このリポジトリのActionsを使う |
| **ローカルPC** | Windowsの `hiro-gakumas-hero` フォルダー | VS Codeで編集する。ローカルでビルドする場合は、このフォルダーの `app` でコマンドを実行する |

`Personal_Workspace` は、この手順書の置き場所。hiroのソースを送る先とActionsを開く先は `yuri-regulus-25/hiro-gakumas-hero`。

先に手順1〜4を進める。インストーラーの作成は、**手順5A（ローカルPC）** か **手順5B（個人GitHub）** のどちらかを選ぶ。両方試す場合も、手順1〜4の編集は1回でよい。

## 1. 道具を確認する

- **Visual Studio Code** はソース編集とPowerShellの操作に使う。インストール済みならそのままでよい。
- **Visual Studio Community** に追加ワークロードを入れる手順は不要。本家のWindowsパッケージはGoでビルドし、NSISでインストーラーを作る。
- **Git・Go・uv** を用意する。Gitは取得と差分管理、Goはデスクトップ画面のビルド、uvはPythonのゲーム操作環境のセットアップに使う。

VS Codeの「ターミナル」→「新しいターミナル」でPowerShellを開き、以下を1行ずつ実行する。

```powershell
git --version
go version
uv --version
```

表示されないものだけ導入する。Gitは [Git for Windows](https://git-scm.com/download/win)、Goは [Go公式のWindowsインストーラー](https://go.dev/doc/install)、uvは `winget install --id=astral-sh.uv -e`。インストール後はVS Codeを開き直して再確認。必要なGoバージョンは作業対象の `app/go.mod` の `go` 行を見る。確認した `8e3f312` は `1.27.4` を指定している。

## 2. ソースをローカルPCに置く

### 個人GitHubでビルドする場合の準備

1. ブラウザーで **本家** [matto49/hiro-gakumas-hero](https://github.com/matto49/hiro-gakumas-hero) を開く。ページ上部の所有者が `matto49` であることを確認する。
2. 右上の **Fork** → Owner に **`yuri-regulus-25`** → Repository name に **`hiro-gakumas-hero`** → **Create fork**。この操作でGitHub上に **個人** のコピーができる。すでに個人に同じリポジトリがある場合は、個人のページを開くところから続ける。
3. ブラウザーのURLが **`https://github.com/yuri-regulus-25/hiro-gakumas-hero`** になったことを確認する。以降、個人へのpushとActions操作はこのリポジトリで行う。

### Windowsにコピーを置く

Windowsでソースを置きたい**親フォルダー**を開き、そこでPowerShellを起動する。下の `git clone` はどちらか**1行だけ**実行する。両方を試す予定なら個人のURLを選ぶ。

```powershell
# 個人GitHubでビルドする、または両方試す
git clone https://github.com/yuri-regulus-25/hiro-gakumas-hero.git
```

```powershell
# ローカルPCだけでビルドする。個人へのコピー作成は省略できる
git clone https://github.com/matto49/hiro-gakumas-hero.git
```

コピーが完了したら、次は共通。`ja-ui` は日本語化の作業ブランチ名。

```powershell
Set-Location .\hiro-gakumas-hero
git remote -v
git switch -c ja-ui 8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c
git log -1 --oneline
code .
```

- 個人からコピーした場合、`git remote -v` の `origin` は **`yuri-regulus-25/hiro-gakumas-hero`**。本家からコピーした場合は **`matto49/hiro-gakumas-hero`**。`origin` は「このPCのGitが接続するURL」の名前。
- `git log` に `8e3f312` が出れば、手順書と同じ版。`code` が見つからなければ、VS Codeの「ファイル」→「フォルダーを開く」で `hiro-gakumas-hero` を選ぶ。

## 3. まず使う画面を日本語にする

自分用の初回版は、元の中国語カタログの**表示値だけ**を日本語に置き換えると作業が少ない。これで中国語・日本語を切り替える機能が付くわけではない。切り替え対応を本家に提案する場合は、別途 `ja` カタログを追加し、Goに直接書かれた文言をカタログ参照へ移す。

| 画面 | 開くファイル | 最初に訳す項目 |
|---|---|---|
| モデル設定 | `app/locales/zh-Hans.json` | `modelTitle` → AIモデル、`providerCustom` → カスタム（OpenAI互換）、`modelBaseUrl` → 接続先URL、`modelSave` → 保存、`modelTest` → 接続テスト |
| 育成開始 | `app/plugins/start/start.go` | シナリオ・難度選択、編成、開始ボタンの表示文言 |
| 実行状況 | `app/plugins/cockpit/cockpit.go`、`app/plugins/cockpit/status.go` | `运行状态` → 実行状況、`暂停` → 一時停止、`手动接管` → 手動引き継ぎ、`继续` → 再開、`停止` → 停止 |
| 状態表示・通知 | `app/labels/labels.go`、`app/shell/job.go` | 実行中、一時停止、引き継ぎ待ち、完了など |

1. VS Codeで `Ctrl+P` を押し、表のパスを入力してファイルを開く。`Ctrl+F` で対象文言を探す。保存時はUTF-8を使う。
2. JSONは `modelTest` などのキー、`@@locale` の値、`{name}` や `{reason}` などの置換変数を保持する。変更するのは表示する文章。`catalog_gen.go` は自動生成ファイルなので直接編集しない。既存キーの値だけを変える場合は、そのまま埋め込みJSONがビルドに入る。
3. Go側のボタンも、たとえば `btn{"takeover", "手动接管", nil}` なら **2番目だけ**を `手動引き継ぎ` にする。`takeover` などの操作ID、ゲームの画面認識文字列、ログ解析に使う文字列は保持する。プロジェクト全体の一括置換は避ける。
4. ラベルを文字列で検証するテストもある。たとえば `app/plugins/cockpit/cockpit_test.go` で `暂停` を探し、翻訳したラベルの期待値を更新する。

## 4. Windows上で試す

以下はリポジトリ直下で実行する。初回はPythonランタイムとゲーム認識用データを取得するので、セットアップが終わるまで待つ。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
Test-Path .\.venv\Scripts\python.exe
```

`True` を確認後、同じPowerShellで次を実行する。`HIRO_HOME` は日本語化の確認専用フォルダー。`HIRO_CLI` は手元でセットアップしたPython側をGUIに指定する設定。

```powershell
$hiroPython = (Resolve-Path .\.venv\Scripts\python.exe).Path
$env:HIRO_HOME = Join-Path $env:LOCALAPPDATA 'hiro-ja-ui-test'
$env:HIRO_CLI = ConvertTo-Json -InputObject @($hiroPython, '-m', 'hiro.cli.main') -Compress
Set-Location .\app

go vet ./...
go test ./...
go run .
```

アプリが開いたら、起動画面・モデル設定・実行状況の日本語表示を確認する。Ollamaを使う場合は [Windows導入手順](gakumas-windows.md#ollamaでローカルllmを使う) の値を入力し、接続テストを実行する。次に日本語DMM版を起動し、短い1周で「開始 → 手動引き継ぎ → 再開 → 停止／完了」を確認する。DMMとの接続時は必要に応じて管理者PowerShellで起動し直す。

画面確認に使った端末の設定を片付ける場合は、アプリを閉じてから `Remove-Item Env:HIRO_CLI, Env:HIRO_HOME` を実行する。確認用フォルダーのデータは残る。

## 5A. ローカルPCでWindowsインストーラーを作る

このルートの操作はすべて **WindowsのPowerShell** で行う。個人GitHubへのpushは不要。

1. [NSIS公式のダウンロードページ](https://nsis.sourceforge.io/Download) でWindows用インストーラーを取得し、NSISを入れる。NSISはhiroをインストールするための `.exe` を作る道具。Visual Studio Communityの追加設定は不要。
2. 手順4の `go run .` で起動した初星助手を閉じる。PowerShellが `hiro-gakumas-hero\app` にいることを確認する。新しくターミナルを開いてリポジトリ直下にいる場合だけ `Set-Location .\app` を実行する。

```powershell
Get-Location
Test-Path .\mygo.json
```

`Get-Location` の末尾が `hiro-gakumas-hero\app`、`Test-Path` が `True` なら続ける。

3. `makensis.exe` が見つかることを確認する。見つからない場合は、NSISの実際のインストール先を確認して、下の例のパスを置き換える。この設定は今のPowerShellだけに有効。

```powershell
Get-Command makensis.exe
# 見つからなかった場合の例
$env:Path = "C:\Program Files (x86)\NSIS;$env:Path"
Get-Command makensis.exe
```

4. 同じPowerShellで以下を順に実行する。1行目はインストーラーに同梱するuvの取得。2行目でWindows x64向けをビルドする。エラーが出た行で止めて、表示された内容を確認する。

```powershell
go run ./scripts/fetchuv windows-amd64
go tool mygo build -platform windows/amd64
Get-ChildItem .\build\windows-amd64 -Filter '*-setup-*.exe'
```

最後のコマンドで、今回作成した `*-setup-*.exe` のファイル名と更新日時が出れば完成。既存の成果物がある場合は更新日時を確認する。インストーラーはローカルPCの `hiro-gakumas-hero\app\build\windows-amd64\` にある。実行する前に手順6を読む。

## 5B. 個人GitHubのActionsでWindowsインストーラーを作る

### ローカルPCから個人へ変更を送る

1. VS CodeのPowerShellで `git branch --show-current` が `ja-ui` になっていることを確認する。`git remote get-url origin` で **`yuri-regulus-25/hiro-gakumas-hero`** が入ったURLであることも確認する。
2. `origin` が **本家の `matto49/hiro-gakumas-hero`** を指していたら、先に手順2で個人のコピーを作り、次のコマンドで送信先を個人に切り替える。すでに個人を指していれば、この変更は不要。

```powershell
git remote set-url origin https://github.com/yuri-regulus-25/hiro-gakumas-hero.git
git remote get-url origin
```

3. ローカルPCのVS Codeで左の **ソース管理** を開く。翻訳したファイルと期待値を変更したテストをクリックして差分を確認し、対象ファイルの横の **＋** でステージする。メッセージ欄に `hiroの画面を日本語化` と入れ、**コミット** を押す。続けてPowerShellで個人へ送る。

```powershell
git status --short
git push -u origin ja-ui
```

### 個人のページでビルドを実行する

1. ブラウザーで **個人** [yuri-regulus-25/hiro-gakumas-hero の Actions](https://github.com/yuri-regulus-25/hiro-gakumas-hero/actions) を開く。URLの所有者が `yuri-regulus-25` であることを確認する。Actionsが無効なら、ページの案内に沿って個人で有効にする。
2. 左の一覧で **desktop** をクリック。右の **Run workflow** を開き、**Branch** で **`ja-ui`** を選んで、メニュー内の **Run workflow** を押す。最初のボタンは設定を開き、次のボタンで実行が始まる。
3. 一覧に現れた `ja-ui` の実行を開き、**Windows用ジョブ** `build (windows-amd64)` 相当の行が成功するまで待つ。実行したコミットが自分の変更と合っていることも確認する。
4. 実行の **Summary** → **Artifacts** → **`desktop-windows-amd64`** をクリックしてZIPをダウンロードする。WindowsのエクスプローラーでZIPを展開し、中の `*-setup-*.exe` を確認する。

**Run workflowが見当たらない場合**は、個人の既定ブランチで `.github/workflows/desktop.yml` が存在し、ファイル冒頭に `workflow_dispatch` があるか確認する。**Artifactsが出ない場合**は、個人の実行結果で `test` とWindowsの `build` の失敗ログを開く。テストの文言が翻訳前のままなら、手順3のテスト期待値を確認する。

[GitHub公式の手動実行手順](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

## 6. 作ったインストーラーを試す

5A・5Bとも、手動ビルド用の手順。リリース用タグや本家の更新署名キーは不要。同じアプリ識別子のままなので、本家版をすでにインストールしているPCでは、インストーラーが既存の初星助手を上書きする場合がある。既存版を普段使いしているなら、まず手順4の `go run .` で表示を確認する。

インストーラーの生成と、起動時に使うPython側の準備は別工程。自分のソースを確実に使うには、手順4で `HIRO_HOME` と `HIRO_CLI` を設定したPowerShellを使う。アプリをいったん閉じ、インストール先で確認した `初星助手.exe` のフルパスを次の例のパスと置き換えて起動する。

```powershell
& 'C:\実際のインストール先\初星助手.exe'
```

モデル設定や実行状況で変更した日本語が見えれば、作ったGUIを起動できている。検証中はアプリ内の更新操作を控えると、試験対象のビルドを固定できる。

## 確認先

- [本家のGoバージョンと依存関係](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/go.mod)
- [本家の翻訳カタログ](https://github.com/matto49/hiro-gakumas-hero/tree/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/locales)
- [Windowsインストーラーを作るワークフロー](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/.github/workflows/desktop.yml)
- [開発時のGUI起動とテスト](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/DESIGN.md)
