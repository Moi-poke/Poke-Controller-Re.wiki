# Python コマンドを作る

ボタン操作だけを行う場合は `PythonCommand`、映像も使う場合は `ImageProcPythonCommand`、音声も使う場合は `AudioPythonCommand` を継承します。このページは手書きの Python コマンドを作る利用者、および `Poke-Controller-Modified-Extension`（ext 版）向け Switch スクリプトを動かす利用者向けです。Blockly で保存した作品を直す場合は、生成済み `.py` ではなく [Blockly の編集データ](Blockly) を編集してください。

## 最初の一本を書く

リポジトリ内の `SerialController/Commands/PythonCommands/` に自作の `.py` ファイルを置きます。既存ファイルを上書きしない例として、次の `MyThreeA.py` を示します。

```python
from Commands.Keys import Button
from Commands.PythonCommandBase import PythonCommand


class MyThreeA(PythonCommand):
    NAME = "Aを3回押す"

    def do(self) -> None:
        for _ in range(3):
            self.press(Button.A, duration=0.1, wait=0.5)
```

`NAME` は本体に表示するコマンド名、`do` は実行する処理です。この例は A ボタンを 0.1 秒間押して離したあと 0.5 秒待つ操作を 3 回行います。保存後に本体でコマンドを再読み込み（`F5` または **`ツール ▾ → コマンド → 再読み込み`**）し、**`▶ コマンド`** タブの一覧に名前が出るか確認してください。なお、一覧に表示できたことと実際の入力が Switch へ届くことは別の確認になるため、実行前に接続先と Switch の画面を確認してください。

## 操作と待ちを書く

| 操作 | 書き方 |
|---|---|
| 押して離す | `self.press(Button.A, duration=0.1, wait=0.5)` |
| 同時に押す | `self.press([Button.A, Button.B])` |
| 十字キー | `self.press(Hat.LEFT)`（`Commands.Keys` から `Hat` も import します） |
| 押しっぱなし切替 | `self.holdChange([Button.B, Direction.UP], wait=0.1)` |
| 待つ | `self.wait(1.0)` |
| 残したい結果をログへ出す | `self.print2("検出しました")`（または `self.print_t2(...)`） |

停止や一時停止に対応するため、待ち処理には `time.sleep` ではなく `self.wait` など本体の API を使ってください。また、コマンドの再読み込み時にはモジュールの import が再実行されるため、ファイルの最上位（クラスやメソッドの外）で通信、長時間の処理、画面操作などを始めないようにしてください。

## 実行前入力（`POKECON_INPUTS`）

コマンドクラスに `POKECON_INPUTS` を宣言すると、**`▶ コマンド`** タブの下部（および「詳細...」ダイアログ）に開始前のパラメータ入力欄が表示され、セッション中の前回値も記憶されます。`int` / `float` / `bool` / `str` / 選択リストなどに対応しており、コマンド実行中に `self.inputs`（または実行時解決値）として受け取れます。

## 画像や音声を使う

- **映像を使う**: `ImageProcPythonCommand` と同梱の `BlocklySampleVision.py` を参照してください。
- **音声を使う**: `AudioPythonCommand` と `listen_shiny2.py` を参照してください。
- **環境ごとの調整**: 入力の時間や検知条件は対象環境で確認します。作例の数値は一例であり、ゲーム全般の成功条件としては扱いません。

画像や音声の検知には上限時間（タイムアウト）を設け、対象が出なかった場合の終了や分岐を決めてください。条件が成立したときのログだけでなく、成立しない画像や音でも安全に停止できるかを確認してください。

## Modified Extension（ext 版）向けスクリプトを動かす

Re: には、`Poke-Controller-Modified-Extension`（ext 版）向けの Switch 自動化スクリプトをそのまま実行するための互換 API がクリーンルーム実装で組み込まれています。

- **対応している主な領域**: 画像認識拡張（`crop_fmt`、`BGR_range`、`threshold_binary`、`ndarray` 直接渡し、`isContainedImage`）、画像 I/O・パス（`getCameraImage` / `setTemplateDir` / `get_filespec` / `openImage` / `saveCapture` / `popupImage`）、3 面プレビュー描画（`displayRectangle` / `displayText` / `delete*`）、`holdChange`、`Commands.SwitchKeyboard`、2 画面ログ（`print_t1*` / `print_t2*` / `print_t*` / `print_s`）、`dialogue` / `dialogue6widget` の `desc`・`["Next"]` 複数列、切り抜き付き Discord 通知、Socket / MQTT 通信。
- **移行時の主な注意点**:
  - **LINE Notify（`LINE_text` / `LINE_image`）**: サービス終了済みのため実送信は行わず、警告ログを出して `False` を返す非破壊スタブです。実通知には `discord_text()` / `discord_image()` を使ってください。
  - **Discord の `keys` 引数**: Re: は `SerialController/discord.yml` で Webhook を管理します。`name` 未指定時に `keys` が `discord.yml` 内の Webhook 名と一致すればその Webhook へ送信します。
  - **Switch キーボード（`Commands.SwitchKeyboard` / `TypeString*`）**: 有線 `switch-bcon` 接続（USB HID キーボード対応ファームウェア）が必要です。非対応方式では警告ログを出して `False` を返します（`TypeString*` は US 配列 ASCII 対象）。
  - **MQTT 通信（`mqtt_*`）**: `paho-mqtt` は既定の依存に含めず遅延 import しています。利用する場合は `uv pip install paho-mqtt` で導入してください（未導入時は回復ダイアログで案内されます）。
  - **GPU 照合（`use_gpu=True`）**: CUDA 対応 OpenCV が無い環境では警告ログを出して CPU 照合へ自動フォールバックします。
  - **対象外**: ext 版独自の GUI 構成および Switch 以外の機種（3DS / DS / GC 向け `Touch` 等）向け API は対象外です。

手元の ext 版スクリプトを配置する前に、付属の AST 診断ツールで未対応の import・メソッド・引数がないか事前確認できます。

```cmd
uv run --frozen python tools/probes/ext_compat_audit.py scan "<スクリプトまたはフォルダのパス>"
```

対応 API の一覧は [README.md](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/README.md)、設計仕様は [設計書一覧](https://github.com/Moi-poke/Poke-Controller-Re/tree/main/docs/superpowers/specs) を参照してください。

## 公開 API の範囲

利用者スクリプト向けに維持している凍結 import 経路は、`Commands.CommandBase`、`Commands.Keys`、`Commands.McuCommandBase`、`Commands.PythonCommandBase`、`Commands.Sender`、`Commands.StickCommand`、`Commands.SwitchKeyboard`、`Commands.UnitCommand` の 8 モジュールです（旧暫定サブモジュールは `Commands.PythonCommandBase` へ統合済みです）。アプリ内部の `pokecon`（や旧 `core` / `ui`）の実装を直接使う方法とは混同しないでください。

新しく使うメソッドの引数は、手元のバージョンの作例と公開 API の定義で確認してください。一つの壊れたコマンドがあっても他のモジュールの読み込みを継続する設計になっていますが、読み込みエラーが出た場合はログを確認して修正してください。

## 詳細資料

- [README.md（スクリプト作成と ext 互換 API 一覧）](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/README.md)
- [入力だけの既存作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/MashA.py)
- [画像認識の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/BlocklySampleVision.py)
- [音声検知の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/listen_shiny2.py)
- [ログ出力の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/LoggingSample.py)
- [公開 API の定義](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/pokecon/domain/user_api_allowlist.py)
- [スクリプト配布](スクリプト配布)
