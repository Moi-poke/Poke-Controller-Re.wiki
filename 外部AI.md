# 外部 AI に Blockly の作成を依頼する

利用者が取得したリポジトリの clone を Codex や Claude Code などの外部エージェントのワークスペースとして開き、既存の Blockly CLI（`tools/blockly_agent.py`）を使って作品を作成・編集します。Blockly CLI のみを使う場合、Poke-Controller Re: 本体への LLM 組込み、MCP、専用スキルの別途インストールは不要です。より深い自動化・画面確認には、オプトインの Local Control API / CLI / stdio MCP も利用できます（末尾「Local Control API / MCP 連携」参照）。生成した作品は、通常の Blockly エディタで開いて編集できます。

## 準備する

[導入と起動](導入と起動) の環境に加えて、PATH 上の `node` が必要です（仮想環境の activate は不要です）。リポジトリのルートで以下を順に実行し、CLI が動作することを確認します。

```cmd
uv sync --frozen
node --version
uv run --frozen python tools/blockly_agent.py --help
```

製品の版や設定によって `AGENTS.md` などの自動読込み条件は異なります。自動読込みを使わないクライアントや確実に手順を指定したい場合は、依頼文の先頭に以下の指示を入れてください。なお、エージェントに権限設定を勝手に変更させず、必要な権限がなければ不足を報告させます。

```text
まず AGENTS.md と docs/AI_AUTOMATION.md を読み、Blockly 作業は docs/blockly-agent/README.md に従ってください。
```

全ファイルを一括で読む必要はなく、共通入口から作業に必要な構文・作例・実装だけを参照させます。リポジトリを読めたこと自体は、生成や実行の検証成功を意味しません。

## 依頼の範囲を指定する

目的に応じて、作成・部分編集・ライブ編集のどれを求めるかを明示して依頼します。

| 目的 | 依頼例 |
|---|---|
| 新規作成 | 「A を 3 回押す作品を新規作成してください。実機への入力はせず、検査して保存してください。」 |
| 保存済み作品の一部変更 | 「既存の `MyBlock.blockly.json` の指定した待ちだけを 2.5 秒にしてください。ID と配置を保持し、dry-run と版検査を通して保存してください。」 |
| 開いた画面と共同編集 | 「開いたエディタの指定位置へ待ちブロックを追加してください。対象 URL はこれです。ライブ編集を使い、保存は私が行います。」 |

画像認識を含む作品を依頼する場合は、開始画面、成功と失敗の見分け方、使用する実画像、打切り条件もあわせて伝えます。ゲーム仕様や画像の意味をファイル名だけで推測させず、意図が不明な点は利用者に確認させてください。

## 作成と保存の確認

保存済み作品の正本は `.blockly.json` であり、生成される `.py` は派生物です。`.py` を直接書かず、目的に応じて以下の手順で進めます。

- **新規作成**: 対象 clone の `catalog` で最新ブロックとテンプレートを確認したうえで、コンパクト仕様の作成 → `check` → `build --write` の順に進めます。
- **保存済み作品の部分編集**: `.blockly.json` を読み込み、既存のブロック ID・配置・コメント・変数を保持したまま、必要なフィールドや接続だけを `patch` で変更します。古い仕様から作り直して、GUI 上の変更やコメントを消す方法は使いません。
- **版ガードと手編集の扱い**: ディスク上の版ガード（`--expect-current-sha256`）はブラウザ上の未保存編集を検出せず、ディスクの変更も開いたエディタ画面には自動反映されません。また、`.py` だけが手編集された `externalEdit` 状態では通常保存が拒否されるため、取り込み方を確認して明示許可を得た場合だけ `--overwrite-external` を使います。
- **結果の報告**: エージェントには保存した二つのファイル（`.blockly.json` と `.py`）、検査結果、GUI や実機で確認していない範囲を区別して報告させます。

正確な引数、操作 JSON の書式、版と要約値の扱いは [Blockly 共通手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/README.md) と [CLI 契約](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/references/cli.md) を参照してください。

## ライブ編集の対象を指定する

開いたままのエディタ画面と共同編集するには、その clone の本体と対象プロファイルの Blockly エディタを開きます。起動ダイアログの「URLをコピー」で URL を取得し、パスを除いた origin（`http://127.0.0.1:<port>` など）を `--server` に渡してください。ポート番号を固定と決めつけず、別プロファイルを探索したり LAN へ公開したりしないでください。

- **版の照合と競合防止**: ライブ編集は `live status` で取得した `revision` を `--base-revision` に指定し、画面上の現在の版と一致する場合だけ適用されます。先にブラウザ上で編集されていて版が一致しない場合は `status:"conflict"` が返り、何も変更されません。競合時は強制上書きせず、再取得して再計画します。
- **適用後の保存**: ライブ適用してもディスクへは保存されず、画面は未保存のまま（`dirty:true`、「AIが編集しました（保存で確定）」表示）になります。人が内容を確認してから保存してください。ディスクへの保存と、開いた画面への適用を混同しないよう注意が必要です。
- **Undo 履歴と対象タブ**: フィールド変更は差分適用されますが、構造変更は検証済み workspace の読込みになるため Undo 履歴がクリアされます。また、同じアプリの別タブには適用されません（1 タブのみ貸与）。

## 実機に入力する前

**作品の生成や検査への依頼は、Switch へ入力する許可ではありません。** `trial` の既定動作である `preview` は本体へ接続せず、実機への入力も行いません。

- **明示許可の条件**: 実機へ入力を送る（`trial --allow-input`）場合は、生成コード、対象 URL、上限秒数（`--max-seconds`）を確認し、その版の `codeSha256`（`--expected-sha256`）に対して明示的な許可を与えます。コードを変更した場合や失敗後に再試行する場合は、前の許可に含めず改めて確認してください。
- **停止の仕組みと安全確認**: `--allow-input` は同意の記録でありサンドボックスではありません。時間制限は GUI の見回りと協調停止によるものであるため、GUI や OS が固まった場合の厳密な期限保証はありません。本体の `Esc` キーや停止ボタンも使える状態で確認し、許可なく HOME 画面や本体設定などへ操作を進めないようにします。
- **実行時引数の指定**: コマンドが `POKECON_INPUTS` を宣言している場合は、`trial --allow-input --answers <file>` で開始前の引数を渡せます。引数が不足している場合は開始せず `status:"input_required"` で戻るため、`inputRequired` を確認して補ってから再実行します。

## 公開しない情報

設定ファイル（`settings*.ini`）、ロックファイル（`pokecon*.lock`）、Discord の Webhook 設定、私有の撮影画像を一括で共有する必要はありません。同梱の `SerialController/Template/` と利用者が追加した私有画像を区別し、必要な画像だけを選んで確認のうえ共有します。なお、アプリ起動中に設定ファイルを手編集すると終了時に上書きされるため避けてください。

## Local Control API / MCP 連携（v0.2.0 以降）

Blockly の編集・保存だけでなく、実行中の本体から画面取得・OCR・シーン判定・ジョブ制御を行いたい場合は、オプトインの Local Control API（3 段階権限）と `tools/pokecon_ctl.py` / `tools/pokecon_mcp.py` を利用できます。

- **既定 OFF**: ランチャー（`SerialController/launcher.py`）または `Window.py` の `--control-api`（読取）/ `--control-api-write`（書込・実行）/ `--control-api-direct-input`（直接入力）で明示的に有効化します。
- **セットアップ手順**: [AI_MCP_SETUP.md](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_MCP_SETUP.md)
- **運用プレイブック**: [AI_AGENT_PLAYBOOK.md](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_AGENT_PLAYBOOK.md)

## 詳細資料

- [外部 AI の利用手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_AUTOMATION.md)
- [Local Control API / MCP セットアップ](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_MCP_SETUP.md)
- [AI エージェント運用プレイブック](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_AGENT_PLAYBOOK.md)
- [Blockly 共通手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/README.md)
- [CLI 契約](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/references/cli.md)
- [実画像を使う認識準備](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/references/vision.md)
- [検証範囲と実機が必要な確認](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/BLOCKLY_AGENT_VERIFICATION.md)
