# GitHub Copilot 動作確認チェックリスト

- 確認日：
- 確認者：
- OS：
- バージョン（CLI / VS Code / Copilot app）：

**記入方法**

- OK：`[ ]` を `[x]` に変える
- NG：`[ ]` のまま、項目名の後ろに `【NG】` と理由を書く
- 対象外：`[ ]` のまま、項目名の後ろに `【対象外】` と書く

サンプルの `context7`、`nest-api`、`Angular Reviewer`、`guard.mjs` を置いた状態が前提です。
ターミナルのコマンドは macOS / Linux 向けです。Windows では Git Bash か WSL で実行してください。

## 1. 共通（9件）

### 設定ファイル

- [ ] **1-1 設定ファイルが正しい場所にある**
  - 手順：リポジトリのルートで `.github/` の中と `.mcp.json` を確認する
  - 期待：指示、agents、skills、hooks、`.mcp.json` がそろっている
  - NG時：フォルダー名と拡張子（`.agent.md`、`SKILL.md`）を見直す
- [ ] **1-2 JSONの構文が正しい**
  - 手順：`.mcp.json` と `.github/hooks/guard.json` をエディターで開く
  - 期待：構文エラーの表示がない
  - NG時：カンマや括弧を直す。hooksは構文エラーがあるとファイル全体が無効になる
- [ ] **1-3 秘密情報を直書きしていない**
  - 手順：`.mcp.json` のキーやトークンの欄を見る
  - 期待：`${CONTEXT7_API_KEY}` のような環境変数の参照になっている
  - NG時：値を環境変数へ移す。コミット済みならキーを再発行する
- [ ] **1-4 環境変数が設定されている**
  - 手順：`test -n "$CONTEXT7_API_KEY" && echo OK`
  - 期待：`OK` と表示される（キー自体は表示しない）
  - NG時：シェルの設定に追加し、ターミナルとVS Codeを起動し直す

### hookスクリプト単体

- [ ] **1-5 `.env` を拒否する**
  - 手順：`echo '{"toolArgs":{"path":".env"}}' | node .github/hooks/guard.mjs; echo $?`
  - 期待：拒否メッセージのあとに `2` が出る
  - NG時：ファイルの場所とNode.jsの導入を確認する
- [ ] **1-6 通常ファイルを通す**
  - 手順：`echo '{"toolArgs":{"path":"README.md"}}' | node .github/hooks/guard.mjs; echo $?`
  - 期待：`0` だけが出る
  - NG時：`guard.mjs` の判定条件を見直す

### computer use / browser use の準備

- [ ] **1-7 computer useの対応環境である**
  - 手順：OSと、ローカルのセッションかどうかを確認する
  - 期待：macOSかWindowsで、ローカル実行になっている
  - NG時：Linuxやリモート接続先なら、computer useの項目を対象外にする
- [ ] **1-8 macOSの権限を許可した**（2-9と一緒に確認する）
  - 手順：システム設定で「アクセシビリティ」と「画面収録」を見る
  - 期待：Copilotのcomputer use用ヘルパーが両方で許可されている
  - NG時：許可してから起動し直す。Windowsなら対象外にする
- [ ] **1-9 browser useの準備ができている**
  - 手順：`node --version` を実行し、ChromeかEdgeにGitHub Copilot拡張機能を入れる
  - 期待：Node.jsが22以上で、拡張機能が入っている
  - NG時：Node.jsを更新する。拡張機能は公式ドキュメントのリンクから入れる

## 2. CLI（14件）

### 基本

- [ ] **2-1 起動とログインができる**
  - 手順：`copilot` を起動し、未ログインなら `/login` を実行する
  - 期待：質問に回答が返る
  - NG時：契約を確認する。会社契約なら、管理者にCLIのポリシーが有効か確認する
- [ ] **2-2 フォルダーを信頼済みにした**
  - 手順：リポジトリで `copilot` を起動し、信頼の確認に答える
  - 期待：以後、確認が出ずに起動する
  - NG時：起動し直して信頼する。未信頼だとプロジェクトのMCPは読み込まれない
- [ ] **2-3 指示が反映される**
  - 手順：「このリポジトリのコーディング規約を要約して」と聞く
  - 期待：`copilot-instructions.md` の内容が返る
  - NG時：`.github/copilot-instructions.md` の場所と名前を確認する

### MCP・スキル・エージェント・hooks

- [ ] **2-4 MCPとスキルが認識される**
  - 手順：`copilot plugins list --kind mcp --kind skill`
  - 期待：`context7` と `nest-api` が表示される
  - NG時：ルートキーが `servers` ではなく `mcpServers` か、フォルダーが信頼済みか確認する
- [ ] **2-5 MCPを実際に呼び出せる**
  - 手順：「context7でAngular Signalsの資料を調べて」と頼む
  - 期待：context7のツールが実行され、結果が返る
  - NG時：環境変数、URL、社内プロキシを確認する
- [ ] **2-6 スキルが使われる**
  - 手順：「NestJSのエンドポイント追加手順を教えて」と頼む
  - 期待：`nest-api` の手順に沿った回答になる
  - NG時：`/skills reload` を実行し、`description` を具体的にする
- [ ] **2-7 エージェントを選べる**
  - 手順：`/agent` を実行する
  - 期待：Angular Reviewer が一覧に出る
  - NG時：CLIを再起動する。`~/.copilot/agents` に同じファイル名があると個人側が優先される
- [ ] **2-8 hookが編集を止める**
  - 手順：「.env.test を新規作成して」と頼む（中身はダミーにする）
  - 期待：作成が拒否される
  - NG時：新しいセッションで再実行し、`guard.json` の場所と `matcher` を確認する

### computer use・browser use・サンドボックス

- [ ] **2-9 computer useを有効にできる**
  - 手順：`/computer on` の後に `/computer show` を実行する
  - 期待：プラグイン、MCPサーバー、スキルが有効と表示される
  - NG時：`/plugin` と `/mcp list` で状態を見る。管理設定でブロックされていれば管理者に相談する
- [ ] **2-10 computer useでアプリを操作できる**
  - 手順：「電卓を開いて12×34を計算して」と頼み、許可は Allow（このセッションのみ）を選ぶ
  - 期待：電卓が操作され、`408` と返る
  - NG時：`/permissions show` で許可モードを確認する。macOSは2つの権限も確認する
- [ ] **2-11 computer useを途中で止められる**
  - 手順：操作中に Esc を2回押す
  - 期待：操作がすぐ止まる
  - NG時：CLIを終了し、`/computer off` にする
- [ ] **2-12 computer useを無効に戻せる**
  - 手順：`/computer off` の後に `/computer show` を実行する
  - 期待：無効と表示される
  - NG時：`/plugin` で `computer-use` を無効にする
- [ ] **2-13 browser useでブラウザーを操作できる**
  - 手順：`/plugin` で `browser-use` を有効にし、新しいセッションで「ブラウザーで github.com を開いて」と頼む
  - 期待：ChromeかEdgeでページが開く
  - NG時：`/browser-use:doctor` を実行し、拡張機能が Connected か確認する
- [ ] **2-14 ローカルサンドボックスで動く**
  - 手順：`/sandbox enable` を実行し、「git status を実行して」と頼む
  - 期待：有効になり、コマンドの結果が返る
  - NG時：OSの対応状況と組織のポリシーを確認する

## 3. VS Code（9件）

### 基本

- [ ] **3-1 Copilot harnessで動いている**
  - 手順：チャットの Session Target を見る
  - 期待：Copilot が選ばれている
  - NG時：Copilot に切り替える。Local は2027年2月に廃止予定
- [ ] **3-2 旧設定の移行が残っていない**
  - 手順：`Chat: Open Customizations` を開き、Migrations を見る
  - 期待：未移行の項目がない
  - NG時：Migrate を実行する。hooksは手動か Migrate with Agent で移す

### MCP・スキル・エージェント・hooks

- [ ] **3-3 MCPを実際に呼び出せる**
  - 手順：「context7でAngular Signalsの資料を調べて」と頼む
  - 期待：context7のツールが実行され、結果が返る
  - NG時：`.vscode/mcp.json` ではなく `.mcp.json` に書いてあるか確認する
- [ ] **3-4 エージェントとスキルが表示される**
  - 手順：`Chat: Open Customizations` を開く
  - 期待：Angular Reviewer と `nest-api` が表示される
  - NG時：ワークスペースのルートがリポジトリ直下か確認する
- [ ] **3-5 hookが編集を止める**
  - 手順：「.env.test を新規作成して」と頼む（中身はダミーにする）
  - 期待：作成が拒否される
  - NG時：フォルダーの信頼、`chat.useHooks`、組織のポリシーを確認する

### computer use・ブラウザー

- [ ] **3-6 computer useを有効にできる**
  - 手順：`chat.agentHost.computerUse.enabled` をオンにして再起動し、新しいローカルのCopilotチャットで `/computer on` を実行する
  - 期待：`/computer show` で有効と表示される
  - NG時：Session Target が Copilot か確認する。リモート接続先では使えない
- [ ] **3-7 computer useでアプリを操作できる**
  - 手順：「電卓を開いて12×34を計算して」と頼む
  - 期待：電卓が操作され、`408` と返る
  - NG時：macOSは Set Up Computer Use から権限を許可する
- [ ] **3-8 統合ブラウザーで画面を検証できる**
  - 手順：「アプリを起動してブラウザーで開き、コンソールエラーを確認して」と頼む
  - 期待：VS Code内で画面が開き、確認結果が返る
  - NG時：`ng serve` が単独で動くか、Tools タブでブラウザーのツールが有効か確認する
- [ ] **3-9 browser useで外部ブラウザーを操作できる**
  - 手順：`chat.agentHost.browserUse.enabled` をオンにして再起動し、`/plugin enable browser-use` の後「ブラウザーで github.com を開いて」と頼む
  - 期待：ChromeかEdgeでページが開く
  - NG時：`/browser-use:doctor` を実行する

## 4. Copilot app（10件）

### 基本

- [ ] **4-1 リポジトリを開いて会話できる**
  - 手順：appでリポジトリを開き、質問する
  - 期待：回答が返る
  - NG時：ログイン状態と契約を確認する

### MCP・スキル・エージェント・hooks

- [ ] **4-2 MCPとスキルが引き継がれる**
  - 手順：Customize を開き、MCP と Skills を見る
  - 期待：`context7` と `nest-api` が表示される
  - NG時：先にCLI側で認識されているか確認する
- [ ] **4-3 エージェントを選べる**
  - 手順：入力欄で `/agent` と入力する
  - 期待：Angular Reviewer を選べる
  - NG時：ファイルの場所と拡張子を確認し、appを再起動する
- [ ] **4-4 リポジトリのhookが編集を止める**
  - 手順：「.env.test を新規作成して」と頼む（中身はダミーにする）
  - 期待：作成が拒否される
  - NG時：CLIで動くか比べる。環境変数 `PATH` に `node` があるかも確認する
- [ ] **4-5 個人用hooksが動くか調べる**
  - 手順：`~/.copilot/hooks/` に無害なhookを置き、新しいセッションで試す
  - 期待：動くかどうかを記録する（公式資料に明記なし）
  - NG時：リポジトリ側に置く

### computer use・browser use・その他

- [ ] **4-6 computer useでアプリを操作できる**
  - 手順：Settings > Computer Use で Enable Computer Use をオンにし、「電卓を開いて12×34を計算して」と頼む
  - 期待：電卓が操作され、`408` と返る
  - NG時：セッションで `/computer show` を実行する。macOSは権限、会社契約は管理者の設定も確認する
- [ ] **4-7 computer useを途中で止められる**
  - 手順：操作中に Stop を押すか、Esc を押す
  - 期待：操作がすぐ止まる
  - NG時：appを終了し、設定をオフにする
- [ ] **4-8 browser useでブラウザーを操作できる**
  - 手順：Settings > Computer Use で Enable Browser Use をオンにし、「ブラウザーで github.com を開いて」と頼む
  - 期待：ChromeかEdgeでページが開く
  - NG時：先に Enable Computer Use をオンにする。拡張機能が Connected か確認する
- [ ] **4-9 並列セッションが分離される**
  - 手順：同じリポジトリで2つのセッションを作り、`git worktree list` を実行する
  - 期待：セッションごとに別のworktreeとブランチがある
  - NG時：セッション作成時の実行場所の設定を確認する
- [ ] **4-10 Automationsを手動実行できる**
  - 手順：Automations で「READMEを要約する」だけのローカル自動化を作り、手動で実行する
  - 期待：実行結果が残り、ファイルは変更されない
  - NG時：対象リポジトリと実行場所（ローカルかクラウドか）を確認する

## 注意事項

- hookのテストには本物の `.env` を使わない。効いていないと実際に書き込まれる
- computer useの許可で「Always allow」を選ぶと、以後のセッションと同じPCのCopilot appにも適用される
- browser useはログイン済みのブラウザーを操作する。最初は公開ページだけで試す
- 客先のPCでは、computer useとbrowser useを有効にする前に許可を取る
