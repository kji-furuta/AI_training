# Starter — 受講開始テンプレート

このフォルダは講師から配布される **第3章「開発環境セットアップ」の出発点** です。
配布された `starter` フォルダを `my-todo` にリネームし、Cursor で開いて、その中のターミナルで以下のコマンドを実行します。

> ℹ️ **フォルダ名は任意です。** 本ドキュメントでは説明上 `my-todo` を例に使っていますが、`todo-app` / `task-manager` / お好みの名前で構いません。
> ただし以下は避けてください:
> - **半角スペースを含む名前** (例: `my todo`) — PowerShell でパスを毎回クォートする必要がある
> - **記号・絵文字を含む名前**
> - **OneDrive 配下** — 同期遅延で `npm install` 中にファイルロックが起きやすい
>
> 推奨: 半角英小文字 + ハイフン、デスクトップ直下。以降の本文で `my-todo` と書かれている箇所は、ご自身で付けた名前に読み替えてください。

## 前提

事前に以下がインストール済みであること:

- Node.js 20 LTS 以上
- Git
- Cursor (https://cursor.com)

## 手順 (3ステップ)

### ステップ 1: フォルダ名を変更 (任意の名前でOK)

配布された `starter` フォルダをデスクトップ等に配置し、エクスプローラーで **任意の名前にリネーム** します。本書では例として `my-todo` を使います。

```
C:\Users\<あなた>\Desktop\my-todo\
├── .cursorrules
├── .gitignore
├── package.json
└── README.md   ← 今読んでいるファイル
```

> 💡 隠しファイル `.cursorrules` と `.gitignore` が見えない場合は、エクスプローラーで「表示 > 隠しファイル」をオンにしてください。

### ステップ 2: Cursor で `my-todo` を開く

Cursor を起動し、**`File > Open Folder`** から `Desktop\my-todo` を選択して開きます。

### ステップ 3: Cursor のターミナルで初期化コマンドを実行

Cursor 内で `` Ctrl+` `` (Ctrl + バッククォート) を押してターミナルを開きます。プロンプトが以下になっていることを確認:

```
PS C:\Users\<あなた>\Desktop\my-todo>
```

その状態で以下を順に実行:

```powershell
npm install
git init
git add .
git commit -m "chore: initial scaffold with cursorrules and workspaces"
```

> ⚠️ `npm install` 時に `workspaces` 関連の警告 (frontend/backend が見つからない) が出ますが、これは想定内です。第4章で `frontend/` を、第5章で `backend/` を Cursor に生成させると消えます。

> ⚠️ Windows では `git add .` 時に `LF will be replaced by CRLF` の警告が出ることがあります。改行コード変換の通知で、エラーではありません。

## 動作確認

Cursor のターミナルで以下を実行し、すべて正常に応答することを確認します:

```powershell
node -v             # v20.x.x など
npm -v              # 10.x.x など
git log --oneline   # 直前のコミットが1行表示される
```

さらに Cursor Chat (`Ctrl+L`) で次を試して、AI がプロジェクト規約を読み込めているか確認:

```text
@.cursorrules を要約してください。
```

技術スタック (React + Express + Prisma) やレイヤ責務などの要点が返れば成功です。

## 続けて第3章本文で行うこと

第3章ではこの後、**フロントエンドとバックエンドのフレームワーク類の足場づくり** まで進めます。詳しい手順は `docs/02-environment-setup.md` を参照してください。

- §4 フロント足場: `npm create vite@latest frontend` → React/TS/Tailwind/Router/Query/axios のインストールと設定
- §5 バック足場: `npm init` → Express/TS/Prisma/SQLite/Zod/JWT のインストールと最小エントリ
- §6 同時起動: フロント (5173) で Hello World, バック (3001) で `/health` が `{ok:true}` を返す

第4章・第5章では、ここで作った足場の上に **Cursor のプロンプトで画面と機能を生成** していきます。

## ここまでの (ルート初期化) チェックリスト

- [ ] `my-todo/` 直下に `.cursorrules`, `package.json`, `.gitignore`, `README.md` がある
- [ ] `npm install` がエラー無く完了 (`node_modules/` 生成)
- [ ] `git log --oneline` に初回コミットが表示される
- [ ] `node -v` / `npm -v` が動く
- [ ] Cursor Chat で `@.cursorrules` を要約させたら妥当な内容が返る

満たせたら、`docs/02-environment-setup.md` の §4 (フロント足場) に進みます。

## このスターターに含まれているもの

| ファイル | 役割 |
|---|---|
| `.cursorrules` | プロジェクト共通の AI 指示書 (技術スタック・規約) |
| `package.json` | npm workspaces のルート設定 |
| `.gitignore` | Node / Prisma / OS 系の除外設定 |

## このスターターに含まれていないもの (理由)

| 含まれないもの | いつ作るか |
|---|---|
| `frontend/` | 第4章で Cursor の Composer で生成 |
| `backend/` | 第5章で Cursor の Composer で生成 |
| `docs/` | 第2章で設計書として作成 |

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| `npm install` で `ENOENT package.json` | カレントディレクトリが間違っている。`pwd` で `my-todo` 直下にいることを確認 |
| `my-todo` 直下に `starter` フォルダがある | リネームでなくコピーされている。`starter` の中身を `my-todo` 直下に移動して `starter` フォルダを削除 |
| `.cursorrules` が見えない | エクスプローラーの「隠しファイル表示」をオンに |
| `npm WARN workspaces` の警告 | 想定内。第4章で消える |
| `LF will be replaced by CRLF` の警告 | Windows での改行変換通知。エラーではない |
