# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary({'query': '3レベル'})
- STEP 2 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 3 の [tool call]：[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"バケットのバージョニングの使用" S3'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'amazon-braket', 'skill_description': 'Runs quantum workflows on AWS …
[tool call]   fetch_fetch({'url': 'https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html'})
[tool return] fetch_fetch -> Contents of https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html:
- STEP 4 の [tool call]：
- 気づき・疑問：特になし

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 対象ソフトウェアとして Claude Code を選び、公式ドキュメントで MCP サーバーの設定方法を調べた
    - 調べた日：2026-12-02
    - 参照：https://code.claude.com/docs/en/mcp
  - 演習の app/mcp_servers.json（glossary / fetch / aws の 3 サーバー）と、次の 4 点を比べた
    - 設定を書く場所
    - command で起動する書き方
    - url で接続する書き方
    - 有効になる範囲
- 結果：
  | 観点 | 演習（app/mcp_servers.json） | Claude Code |
  |---|---|---|
  | 設定を書く場所 | app/mcp_servers.json（1 ファイル） | スコープによって置き場所が変わる。project スコープはプロジェクト直下の `.mcp.json`、local と user スコープは `~/.claude.json`。`claude mcp add` コマンドでも追加できる |
  | command で起動 | `"command": "uv", "args": [...]` | 同じ形（`command` / `args`、必要なら `env`）。`type` を省くと stdio とみなされる。コマンドで書く場合は `claude mcp add glossary -- uv run python -m app.mcp_server` のように `--` の後ろに起動コマンドを書く |
  | url で接続 | `"url": "https://..."` だけ | `"type": "http"` と `"url"` を両方書く必要がある。`type` を書かずに `url` だけ書くと設定エラーになり、そのサーバーはスキップされる。コマンドでは `claude mcp add --transport http aws https://knowledge-mcp.global.api.aws`。`headers` で認証ヘッダーも付けられる |
  | 有効になる範囲 | この演習アプリを動かしたときだけ | local（初期値）：今のプロジェクトだけ、自分だけ<br>project：今のプロジェクトだけ。`.mcp.json` を git に入れてチームで共有できる<br>user：自分のすべてのプロジェクト |
  - 演習の json を Claude Code の `.mcp.json` に移すなら、glossary と fetch はそのまま使える。aws だけは `"type": "http"` を足す必要がある
- 気づき・疑問：
  - `"mcpServers": { 名前: {...} }` という骨組みは共通で、演習の形式は事実上の標準形式に近いと分かった。違いはおもに remote 接続での `type` の必須化と、スコープの考え方
  - 演習の書き方（url だけ）を Claude Code にそのまま写すと、aws サーバーがエラーにならずに静かに読み飛ばされる。動かないときは `claude mcp list` や `/mcp` で接続状態を確認するのが大事そう
  - Claude Code では `${API_KEY}` のような環境変数展開が使えるので、トークンを json に直書きせずに済む。演習の json は環境変数に対応しているのか気になった
  - `.mcp.json` のサーバーは初回利用時に承認を求められる。クローンしたリポジトリが自分でサーバーを許可することはできない。他人が書いた設定で任意のコマンドが起動されるのを防ぐためで、command で任意のプロセスを起動できる MCP ならではの安全策だと感じた
  - 名前が重複したときは local → project → user の順に優先され、フィールドは混ぜずにエントリ全体が使われる。同じ名前のサーバーをチームと自分で別設定にしたいときに使えそう
