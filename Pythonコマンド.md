# Python コマンドを作る

ボタン操作だけを行う場合は `PythonCommand`、映像も使う場合は `ImageProcPythonCommand`、音声も使う場合は `AudioPythonCommand` を継承します。このページは手書きの Python コマンドを作る利用者向けです。Blockly で保存した作品を直す場合は、生成済み `.py` ではなく [Blockly の編集データ](Blockly) を編集してください。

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

`NAME` は本体に表示するコマンド名、`do` は実行する処理です。この例は A ボタンを 0.1 秒間押して離したあと 0.5 秒待つ操作を 3 回行います。保存後に本体でコマンドを再読み込み（`F5` または「再読み込み」ボタン）し、一覧に名前が出るか確認してください。なお、一覧に表示できたことと実際の入力が Switch へ届くことは別の確認になるため、実行前に接続先と Switch の画面を確認してください。

## 操作と待ちを書く

| 操作 | 書き方 |
|---|---|
| 押して離す | `self.press(Button.A, duration=0.1, wait=0.5)` |
| 同時に押す | `self.press([Button.A, Button.B])` |
| 十字キー | `self.press(Hat.LEFT)`（`Commands.Keys` から `Hat` も import します） |
| 待つ | `self.wait(1.0)` |
| 残したい結果をログへ出す | `self.print2("検出しました")` |

停止や一時停止に対応するため、待ち処理には `time.sleep` ではなく `self.wait` など本体の API を使ってください。また、コマンドの再読み込み時にはモジュールの import が再実行されるため、ファイルの最上位（クラスやメソッドの外）で通信、長時間の処理、画面操作などを始めないようにしてください。

## 画像や音声を使う

- **映像を使う**: `ImageProcPythonCommand` と同梱の `BlocklySampleVision.py` を参照してください。
- **音声を使う**: `AudioPythonCommand` と `listen_shiny2.py` を参照してください。
- **環境ごとの調整**: 入力の時間や検知条件は対象環境で確認します。作例の数値は一例であり、ゲーム全般の成功条件としては扱いません。

画像や音声の検知には上限時間（タイムアウト）を設け、対象が出なかった場合の終了や分岐を決めてください。条件が成立したときのログだけでなく、成立しない画像や音でも安全に停止できるかを確認してください。

## 公開 API の範囲

利用者スクリプト向けに維持している import 経路は、`Commands.Keys`、`Commands.PythonCommandBase`、`Commands.McuCommandBase`、`Commands.CommandBase`、`Commands.Sender`、`Commands.StickCommand`、`Commands.UnitCommand`、`Commands.WakeLink`、`Commands.CommandVision`、`Commands.CommandAudio`、`Commands.CommandColor` です。アプリ内部の `pokecon`（や旧 `core` / `ui`）の実装を直接使う方法とは混同しないでください。

新しく使うメソッドの引数は、手元のバージョンの作例と公開 API の定義で確認してください。一つの壊れたコマンドがあっても他のモジュールの読み込みを継続する設計になっていますが、読み込みエラーが出た場合はログを確認して修正してください。

## 詳細資料

- [入力だけの既存作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/MashA.py)
- [画像認識の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/BlocklySampleVision.py)
- [音声検知の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/listen_shiny2.py)
- [ログ出力の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/LoggingSample.py)
- [公開 API の定義](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/pokecon/domain/user_api_allowlist.py)
- [スクリプト配布](スクリプト配布)
