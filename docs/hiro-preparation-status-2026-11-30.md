# hiro 日本語UI作業の準備状況（2026年11月30日）

| 作業 | 状況 |
|---|---|
| 本家のソース取得 | Linux作業環境で `matto49/hiro-gakumas-hero` の `8e3f312` を取得し、作業ブランチ `ja-ui` を作成した |
| 個人のFork | 未作成。個人の予定URLをGitHub APIで照会すると404。本家のFork画面はGitHubへのサインインを要求し、利用可能なGitHub連携にはFork操作がなかった |
| Windowsのツール確認・インストール | 未実施。このセッションから操作できた環境はLinuxで、ゆりさんのWindows PC上でPowerShellを実行できなかった |
| Windowsでのクローン・`setup.ps1` | 未実施。Linux上のクローンはWindows PCには保存されていない |

## Windows側で再開するとき

1. WindowsのPowerShellで `git --version`、`go version`、`uv --version` を確認し、入っていないものだけ導入する。Visual Studio CommunityとVS Codeは導入済み。ローカルでインストーラーを作る場合はNSISも確認する。
2. GitHubに `yuri-regulus-25` でサインインし、本家のFork画面で **Owner が `yuri-regulus-25`** であることを確認して作成する。個人のリポジトリ名は `hiro-gakumas-hero`。[本家のFork画面](https://github.com/matto49/hiro-gakumas-hero/fork)
3. Windowsでソースを置きたい親フォルダーのPowerShellを開き、以下を実行する。個人のForkが作成されてから実行する手順。

```powershell
git clone https://github.com/yuri-regulus-25/hiro-gakumas-hero.git
Set-Location .\hiro-gakumas-hero
git remote get-url origin
git switch -c ja-ui 8e3f31273638c1e1f324558ffa5f1b3c47ec7b1c
git log -1 --oneline
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
Test-Path .\.venv\Scripts\python.exe
```

`origin` が `yuri-regulus-25/hiro-gakumas-hero`、ログが `8e3f312`、かつセットアップが成功して最後の確認が `True` なら、Windowsの作業準備が完了。

個人のForkより先にWindowsで手元の準備だけ進める場合は、クローンのURLを本家の `https://github.com/matto49/hiro-gakumas-hero.git` に替える。後で個人にpushする際には、手順書の5Bに沿って `origin` を個人へ切り替える。

[日本語化・Windowsビルド手順](hiro-japanese-ui-windows.md)
