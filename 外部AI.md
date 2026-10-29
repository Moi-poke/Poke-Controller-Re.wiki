# 外部 AI に Blockly の作成を依頼する

利用者が取得したリポジトリを Codex、Claude Code などの作業フォルダとして開き、既存の Blockly CLI で作品を作成・編集します。
Poke-Controller Re: への LLM の組込みや、利用者ごとの専用スキルの追加導入は不要です。

## 準備する

[通常の導入](導入と起動)に加えて、PATH 上の `node` が必要です。
リポジトリのルートで次を確認します。

```cmd
uv sync --frozen
node --version
uv run --frozen python tools/blockly_agent.py --help
```

依頼文の先頭には、共通の作業手順を指定できます。

```text
まず AGENTS.md と docs/AI_AUTOMATION.md を読み、Blockly 作業は docs/blockly-agent/README.md に従ってください。
```

## 依頼の範囲を指定する

| 目的 | 依頼例 |
|---|---|
| 新規作成 | 「A を 3 回押す作品を新規作成してください。実機への入力はせず、検査して保存してください。」 |
| 保存済み作品の一部変更 | 「MyBlock.blockly.json の指定した待ちだけを 2.5 秒にしてください。ID と配置を保持し、dry-run と版検査を通して保存してください。」 |
| 開いた画面と共同編集 | 「このエディタの指定位置へ待ちブロックを追加してください。ライブ編集を使い、保存は私が行います。」 |

画像認識を含む場合は、開始画面、成功と失敗の見分け方、使用する実画像、打切り条件も伝えます。
ゲーム仕様や画像の意味を、名前だけで推測させないでください。

## 作成と保存の確認

新規作成は、カタログ確認、仕様作成、`check`、`build --write` の順に進めます。
保存済み作品は `.blockly.json` を読み、必要な欄や接続だけを部分編集します。
古い仕様から作り直して、GUI で変更した配置やコメントを消す方法は使いません。

生成した `.py` は派生物です。
エージェントには、保存した二つのファイル、検査結果、GUI と実機で確認していない範囲を報告させます。
正確な引数や JSON の構造は、[Blockly 共通手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/README.md)と [CLI 契約](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/references/cli.md)を使います。

## ライブ編集の対象を指定する

本体と、対象プロファイルの Blockly エディタを開きます。
起動ダイアログの「URLをコピー」で URL を取得し、CLI にはパスを除く origin を渡します。
ポート番号は固定と決めつけず、別プロファイルを探索したり LAN へ公開したりしません。

ライブ編集は、取得した版と現在の版が一致する場合だけ適用します。
適用後は画面が未保存になるため、人が確認して保存します。
ディスクへ保存したことと、開いた画面へ適用したことを混同しないでください。

## 実機に入力する前

**作品の生成や検査への依頼は、Switch へ入力する許可ではありません。**
試行の preview は本体へ接続せず、実機へ入力しません。
実機へ送る場合は、生成コード、対象 URL、上限秒数を確認し、その版に明示的な許可を与えます。
変更後や失敗後の再試行には、別の確認が必要です。

時間制限はアプリの協調停止によるもので、GUI や OS が停止した場合の厳密な期限保証ではありません。
本体の Esc や停止ボタンも使える状態で確認します。

## 公開しない情報

設定ファイル、ロック、Discord webhook、私有の撮影画像を一括で共有する必要はありません。
必要な画像だけを選び、同梱サンプルと利用者の私有画像を区別します。

## 詳細資料

- [外部 AI の利用手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/AI_AUTOMATION.md)
- [Blockly 共通手順](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/README.md)
- [実画像を使う認識準備](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/blockly-agent/references/vision.md)
- [検証範囲と実機が必要な確認](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/docs/BLOCKLY_AGENT_VERIFICATION.md)
