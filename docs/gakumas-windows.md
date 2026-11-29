# 学マス自動プレイ導入・耐久試験（Windows／DMM GAMES）

2026年12月1日の試験用。日本語版のDMMクライアントで、MaaGakumasuとhiro-gakumas-heroを同じ条件で確認する。hiroはLLMなしとOllamaのローカルLLMありを比較する。この手順書の確認範囲は公開資料とソースコード。Windows実機での操作結果は試験時に記録する。

## 共通の準備

1. DMM版を日本語のまま起動し、縦画面でホームを表示する。画面・テキストの差し替えを使っている場合は無効にする。
2. 試す難度を解放し、同じPアイドル・サポカ・メモリーの編成を用意する。N.I.Aの簡易モード設定も揃える。初回は開始から結果画面とホーム復帰まで目視する。
3. 試験中は双方を同時に起動せず、既存のMaaGakumasu起動・停止タスクが試験時間と重なる場合は開始前に確認する。ウィンドウは最小化せず、hiro実行中はマウスを操作しない。hiroのDMM操作はクリック位置に合わせてゲームウィンドウを移動するため。
4. AP回復やショップ等の消費設定を確認する。初回の比較は消費を伴う自動操作を切り、必要なAPを事前に用意する。

## 1. MaaGakumasu

1. [v1.5.4の配布ページ](https://github.com/SuperWaterGod/MaaGakumasu/releases/tag/v1.5.4)から、通常の64ビットWindowsなら `MaaGakumasu-win-x86_64-v1.5.4.zip`、Windows ARM64なら `win-aarch64` のZIPを取得する。既存環境がある場合は別フォルダーに展開し、現在の設定を控える。
2. 展開先の `MFAAvalonia.exe` を管理者として起動する。接続先に起動済みのDMM版を指定し、日本語の画面に合うリソースを選ぶ。プロデュース中のカード認識にはYOLOが使われるため、GPU推論の設定も確認する。
3. 自動プロデュース（`自动培育`）で難度・Pアイドル・周回数を設定する。初回は1周。ホームから開始するときは「準備段階をスキップ」（`跳过准备阶段`）をオフにする。N.I.Aで無人試験をするときは試験の手動引き継ぎもオフにする。
4. 初 PRO、初 MASTER、N.I.A PRO、N.I.A MASTERを試験する。初 REGULARにも対応。H.I.Fと初 LEGENDは対応表の範囲外。希望機能を試す場合は、お仕事・コンテスト・報酬回収を個別に有効化する。「アイドルへの道」は対象ステージのボタン手前まで手動で進めてから起動する。
5. 停止したら、停止画面・バージョン・難度を記録し、調査用に `debug/maa.log` とスクショを保存する。必要に応じてアプリから `vision` を含むログをエクスポートする。開始直後の誤クリックや途中の停止も試験結果に残す。

[v1.5.4の更新内容](https://github.com/SuperWaterGod/MaaGakumasu/releases/tag/v1.5.4) · [機能説明と不具合報告手順](https://github.com/SuperWaterGod/MaaGakumasu/tree/main/docs/zh_cn) · [連続育成の停止報告](https://github.com/SuperWaterGod/MaaGakumasu/issues/45)

## 2. hiro-gakumas-hero（初星助手）

### 導入

GUIで試すなら [Releases](https://github.com/matto49/hiro-gakumas-hero/releases) の `desktop-v*` からWindows用インストーラーを選び、初回の環境準備を完了する。配布元のREADMEにはインストーラーのコード署名がないと記載されている。下の試験コマンドを使う場合は、CLIを次の手順で用意する。

1. Git for Windowsと [uv](https://docs.astral.sh/uv/getting-started/installation/) を導入する。PowerShellを開き直し、`git --version` と `uv --version` が通ることを確認する。
2. 以下を実行する。調査で確認したコミットに固定することで、試験中に上流の変更が混ざらないようにする。セットアップには依存関係、認識モデル、公開ゲームデータの取得にネット接続が必要。

```powershell
git clone https://github.com/matto49/hiro-gakumas-hero.git
Set-Location .\hiro-gakumas-hero
git checkout 8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
```

3. 試験時は管理者として開いたPowerShellでhiroのフォルダーに移動する。以下の `$idol` はゲーム内カードに対応する skin ID、編成番号は実際に使う番号に置き換える。例のIDは篠澤広で、すみかを試す場合は置き換える。

```powershell
$env:HIRO_DEVICE = 'dmm'
$env:PYTHONPATH = 'src'
$hiroPython = '.\.venv\Scripts\python.exe'
$idol = 'i_card-skin-shro-3-007'
$supportSet = 4
$memorySet = 5
```

### LLMなしで起動確認

各コマンドは個別に、ゲームがホームに戻ったことを確認して実行する。`--trace` は試行ごとに連番にする。

```powershell
& $hiroPython -m hiro.runtime.hajime new --idol $idol --difficulty pro --support-set $supportSet --memory-set $memorySet --no-llm --trace hajime-pro-rules-01
& $hiroPython -m hiro.runtime.nia_sample new --idol $idol --difficulty pro --support-set $supportSet --memory-set $memorySet --no-llm --trace nia-pro-rules-01
```

- MASTERは同じ入口で `--difficulty master` を指定する。初は `regular` と `legend` も指定できる。途中停止した場合は止まった画面を記録し、手動で処理して同シナリオの `new` を `resume` に変更する。手動で続けられた周は「介入あり」と記録する。
- H.I.Fの選抜から本戦を追加で試す場合は以下を使用する。メイン属性は対象カードに合わせる。選抜・本戦R1・R2の成否を個別に記録する。

```powershell
.\scripts\play.ps1 -Device dmm -Idol $idol -MainAttr Da -SupportSet $supportSet -MemorySet $memorySet -Tag hif-rules-01 -RunHifArgs '--no-llm'
```

### OllamaでローカルLLMを使う

ゲームの操作はhiro、モデルの実行はOllamaが担当する。下の構成では、hiroは同じPCの `127.0.0.1` に問い合わせる。外部LLMのアカウントやAPIキーは不要。Ollama本体とモデルを取得する間はネット接続が必要。

#### 1. Ollamaを入れてモデルを取得する

1. [OllamaのWindows版](https://ollama.com/download/windows)を開き、Windows向けインストーラーをダウンロードして実行する。インストール後に起動していなければ、スタートメニューから「Ollama」を開く。起動後はバックグラウンドで動く。
2. スタートメニューから新しくPowerShellを開く。下のコマンドを上から1行ずつ実行する。`pull` は数GBのダウンロードなので完了まで待つ。

```powershell
ollama --version
ollama pull qwen3.5:9b
ollama list
```

`ollama list` に `qwen3.5:9b` が出れば取得完了。重い場合は `ollama pull qwen3.5:4b` で軽いモデルを取得し、以降のモデル名もすべて `qwen3.5:4b` に置き換える。どちらも画像入力対応。ここではローカルモデルのタグを使う。

#### 2. hiroの画面に接続先を入れる

1. hiroが未導入なら、[Releases](https://github.com/matto49/hiro-gakumas-hero/releases) の `desktop-v*` からWindows用インストーラーを取得する。インストールして「初星助手」を開き、初回の環境準備が終わるまで待つ。
2. 初星助手でモデル設定を開き、プロバイダーにカスタム（`custom`）を選ぶ。次の3項目を入力して保存する。

| 項目 | 入れる値 |
|---|---|
| Base URL（接続先） | `http://127.0.0.1:11434/v1` |
| モデル名 | `qwen3.5:9b` |
| APIキー | `ollama` |

キー欄の `ollama` はhiroの必須入力欄を埋めるためのダミー文字列。Base URLは `/v1` まで入れる。設定画面でモデルの接続テストを実行し、モデルから応答が出れば接続成功。初回はモデルの読み込みで時間がかかることがある。

#### 3. 日本語DMM版で1周だけ試す

1. MaaGakumasuの実行中タスクを停止し、DMM版を起動してホーム画面を表示する。
2. hiroの起動画面でDMM版を指定する。N.I.A PRO、Pアイドル、サポカ・メモリー編成を選び、まず1周実行する。N.I.Aの画面で止まった場合は、どの場面か控えてから手動で進める。ローカルLLMがつながっていても、認識や処理が未対応の画面では途中停止することがある。
3. 接続テストはモデル応答の確認。1周の成功は、ホームから開始して育成結果まで進み、手動介入の有無を記録して判断する。

| 困ったとき | 確認すること |
|---|---|
| `ollama` が見つからない | インストール完了後にPowerShellを閉じて開き直す |
| 接続できない | スタートメニューからOllamaを開き、URLと `/v1` を確認する |
| モデルが見つからない | `ollama list` の名前と設定欄の名前を照合する |
| 推論が遅い、タイムアウトする | `qwen3.5:4b` に切り替えて接続テストをやり直す。hiroのOpenAI互換接続は既定60秒 |

#### PowerShellで起動する場合

上の「導入」で用意した、管理者PowerShellと `$hiroPython`・編成変数を使う。次の設定を入れた同じウィンドウで起動する。

```powershell
$env:OPENAI_BASE_URL = 'http://127.0.0.1:11434/v1'
$env:OPENAI_API_KEY = 'ollama'
$env:NO_PROXY = 'localhost,127.0.0.1'
$env:HIRO_LLM = 'openai:qwen3.5:9b'
Invoke-RestMethod -Uri "$env:OPENAI_BASE_URL/models" |
    Select-Object -ExpandProperty data | Select-Object -ExpandProperty id

& $hiroPython -m hiro.runtime.nia_sample new --idol $idol --difficulty pro --support-set $supportSet --memory-set $memorySet --llm $env:HIRO_LLM --trace nia-pro-local-01
```

初 PRO／MASTERなら `hiro.runtime.hajime` に変更し、`--difficulty pro` または `--difficulty master` を指定する。H.I.Fで `play.ps1` を使う場合は `-Llm $env:HIRO_LLM` を明示し、`--no-llm` を外す。スクリプトの既定プロバイダーはCodex。

[OllamaのWindows手順](https://docs.ollama.com/windows) · [ローカルAPI](https://docs.ollama.com/api/openai-compatibility) · [モデル一覧](https://ollama.com/library/qwen3.5) · [hiroのLLM接続実装](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/src/hiro/brain/llm.py#L341)

## 耐久試験の進め方

| 段階 | 対象 | 判定 |
|---|---|---|
| 起動確認 | 各ツールで初 PRO・初 MASTER・N.I.A PROを各1周目視 | 接続、編成選択、試験、育成結果、ホーム復帰を確認 |
| 比較 | 同じPアイドル・編成でN.I.A PROを各3周。Maa、hiroのLLMなし、hiroのローカルLLMあり | 各条件で無人3周連続の結果を記録。手動介入と再起動はそれぞれ別に数える |
| 長時間 | 3周通った構成から、必要に応じて20周または予定時間まで延長 | 完走数と開始数、所要時間、停止やタイムアウト、終了後の状態を記録 |

各周でツールの版、難度、Pアイドル、編成、モデル、開始・終了時刻、評価、N.I.Aのファン投票数、介入回数、止まった画面、ログの場所を控える。hiroは `--trace` の名前も記録する。スコアと無人完走率は別々に判定する。

参考として、hiroの公開実績はN.I.A PROでS+（途中停止あり、macOS）、初 PROでB+、初 MASTERでA+、N.I.A MASTERでSS。日本語DMM版での初・N.I.Aの連続無人周回、およびローカルモデルでの完走は今回の試験対象。

[hiroの難度別結果](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/docs/hajime-nia-mechanics.md) · [N.I.A PROの途中停止記録](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/docs/nia-playbook.md)
