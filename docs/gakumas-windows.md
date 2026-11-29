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

### Ollamaのみで起動

1. [OllamaのWindows版](https://ollama.com/download/windows)を導入して起動し、ローカルモデルを取得する。モデル取得時にはネット接続が必要。まず `qwen3.5:9b`、GPUメモリや速度が厳しければ `qwen3.5:4b`、比較用に `gemma4:12b`。いずれも画像入力対応。クラウド版のタグは使わない。
2. PowerShellで以下を実行する。`ollama` はローカル接続用のダミー文字列。外部サービスのキーは不要。`/v1/models` にモデル名が表示されることを確認する。

```powershell
ollama pull qwen3.5:9b
$env:OPENAI_BASE_URL = 'http://127.0.0.1:11434/v1'
$env:OPENAI_API_KEY = 'ollama'
$env:NO_PROXY = 'localhost,127.0.0.1'
$env:HIRO_LLM = 'openai:qwen3.5:9b'
Invoke-RestMethod -Uri "$env:OPENAI_BASE_URL/models" |
    Select-Object -ExpandProperty data | Select-Object -ExpandProperty id
```

3. 上と同じ条件でN.I.A PROを実行する。初PRO／MASTERも同じモデルで試せる。未知画面の画像判断を切りたい回だけ、起動前に `$env:HIRO_RESCUE_LLM = '0'` を設定する。GUIの場合はモデル設定をカスタムにして、同じURLとモデル名（`qwen3.5:9b`）、キー欄に `ollama` を入れる。

```powershell
& $hiroPython -m hiro.runtime.nia_sample new --idol $idol --difficulty pro --support-set $supportSet --memory-set $memorySet --llm $env:HIRO_LLM --trace nia-pro-local-01
```

H.I.Fをローカルモデルで試すときは `play.ps1` に `-Llm $env:HIRO_LLM` を明示し、`--no-llm` を外す。スクリプトの既定モデルはCodex。ローカルモデルの応答が60秒を超える場合は、停止位置、タイムアウト、GPU負荷を控えて小さいモデルと比較する。

[hiroの導入と実機結果](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/README.md) · [OllamaのローカルAPI](https://docs.ollama.com/api/openai-compatibility) · [モデル一覧](https://ollama.com/library/qwen3.5)

## 耐久試験の進め方

| 段階 | 対象 | 判定 |
|---|---|---|
| 起動確認 | 各ツールで初 PRO・初 MASTER・N.I.A PROを各1周目視 | 接続、編成選択、試験、育成結果、ホーム復帰を確認 |
| 比較 | 同じPアイドル・編成でN.I.A PROを各3周。Maa、hiroのLLMなし、hiroのローカルLLMあり | 各条件で無人3周連続の結果を記録。手動介入と再起動はそれぞれ別に数える |
| 長時間 | 3周通った構成から、必要に応じて20周または予定時間まで延長 | 完走数と開始数、所要時間、停止やタイムアウト、終了後の状態を記録 |

各周でツールの版、難度、Pアイドル、編成、モデル、開始・終了時刻、評価、N.I.Aのファン投票数、介入回数、止まった画面、ログの場所を控える。hiroは `--trace` の名前も記録する。スコアと無人完走率は別々に判定する。

参考として、hiroの公開実績はN.I.A PROでS+（途中停止あり、macOS）、初 PROでB+、初 MASTERでA+、N.I.A MASTERでSS。日本語DMM版での初・N.I.Aの連続無人周回、およびローカルモデルでの完走は今回の試験対象。

[hiroの難度別結果](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/docs/hajime-nia-mechanics.md) · [N.I.A PROの途中停止記録](https://github.com/matto49/hiro-gakumas-hero/blob/8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c/docs/nia-playbook.md)
