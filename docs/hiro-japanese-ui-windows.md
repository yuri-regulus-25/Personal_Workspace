# hiroを日本語表示で使うための改修・Windowsビルド手順

対象は学マス自動プレイツール **hiro-gakumas-hero（初星助手）**。日本語化するのは初星助手のメニューやボタン。ゲームは日本語のDMM版をそのまま使う。以下は上流 `8e3f312` のソースとビルド設定を確認した手順。Windows実機での翻訳ビルドと起動試験は未実施。

## 1. 道具を確認する

- **Visual Studio Code** はソース編集とPowerShellの操作に使う。インストール済みならそのままでよい。
- **Visual Studio Community** に追加ワークロードを入れる手順は不要。上流のWindowsパッケージはGoでビルドし、NSISでインストーラーを作る。
- **Git・Go・uv** を用意する。Gitは取得と差分管理、Goはデスクトップ画面のビルド、uvはPythonのゲーム操作環境のセットアップに使う。

VS Codeの「ターミナル」→「新しいターミナル」でPowerShellを開き、以下を1行ずつ実行する。

```powershell
git --version
go version
uv --version
```

表示されないものだけ導入する。Gitは [Git for Windows](https://git-scm.com/download/win)、Goは [Go公式のWindowsインストーラー](https://go.dev/doc/install)、uvは `winget install --id=astral-sh.uv -e`。インストール後はVS Codeを開き直して再確認。必要なGoバージョンは作業対象の `app/go.mod` の `go` 行を見る。確認した `8e3f312` は `1.27.4` を指定している。

## 2. ソースを手元に置く

1. [上流リポジトリ](https://github.com/matto49/hiro-gakumas-hero) を開く。変更をGitHubに保存する場合は右上の **Fork** → **Create fork**。以下は `yuri-regulus-25` に同名でforkした例。
2. 検証用のフォルダーに移動して、PowerShellで以下を実行する。ローカルで試すだけなら `git clone` のURLを上流のURLに替えてよい。

```powershell
git clone https://github.com/yuri-regulus-25/hiro-gakumas-hero.git
Set-Location .\hiro-gakumas-hero
git switch -c ja-ui 8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c
git log -1 --oneline
code .
```

`git log` に `8e3f312` が出たら準備完了。`code` が見つからなければVS Codeの「ファイル」→「フォルダーを開く」で `hiro-gakumas-hero` を選ぶ。

## 3. まず使う画面を日本語にする

自分用の初回版は、元の中国語カタログの**表示値だけ**を日本語に置き換えると作業が少ない。これで中国語・日本語を切り替える機能が付くわけではない。切り替え対応を上流に提案する場合は、別途 `ja` カタログを追加し、Goに直接書かれた文言をカタログ参照へ移す。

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

## 5. GitHub ActionsでWindowsインストーラーを作る

1. 変更を `git diff` で確認し、翻訳したファイルと関連テストをコミットする。`git push -u origin ja-ui` で **hiroのfork** に送る。
2. forkの **Actions** タブを開き、Actionsが無効なら有効にする。左の **desktop** → **Run workflow** → ブランチ **ja-ui** → **Run workflow** の順に押す。ボタンが見えない場合はforkの既定ブランチに `.github/workflows/desktop.yml` があるか確認する。
3. 実行が成功したら、その実行の **Artifacts** にある `desktop-windows-amd64` をダウンロードする。展開するとWindows x64向けの `*-setup-*.exe` が入っている。手動実行の成果物を使う。上流のリリースタグや更新署名キーを用意する必要はない。
4. インストーラーの生成と、初回起動時に使うPython側の準備は別工程。上流のブートストラップはビルドに埋め込まれた版の配布データを参照する。手元の改修版と一致する配布データがないときは、手順4の `HIRO_HOME` と `HIRO_CLI` を設定したPowerShellから、インストールした実行ファイルを起動する。検証中はアプリの更新操作を控えると、試験対象のビルドを固定できる。

## 確認先

- [上流のGoバージョンと依存関係](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/go.mod)
- [上流の翻訳カタログ](https://github.com/matto49/hiro-gakumas-hero/tree/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/locales)
- [Windowsインストーラーを作るワークフロー](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/.github/workflows/desktop.yml)
- [開発時のGUI起動とテスト](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/app/DESIGN.md)
