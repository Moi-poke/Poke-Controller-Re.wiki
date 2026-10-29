# Python コマンドを作る

ボタン操作だけなら `PythonCommand`、映像も使う場合は `ImageProcPythonCommand`、音声も使う場合は `AudioPythonCommand` を継承します。
このページは手書きの Python コマンドを作る利用者向けです。
Blockly で保存した作品を直す場合は、生成済み `.py` ではなく [Blockly の編集データ](Blockly)を編集してください。

## 最初の一本を書く

リポジトリ内の `SerialController/Commands/PythonCommands/` に自作の `.py` を置きます。
既存ファイルを上書きしない名前として、次の例では `MyThreeA.py` を使います。

```python
from Commands.Keys import Button
from Commands.PythonCommandBase import PythonCommand


class MyThreeA(PythonCommand):
    NAME = "Aを3回押す"

    def do(self) -> None:
        for _ in range(3):
            self.press(Button.A, duration=0.1, wait=0.5)
```

`NAME` は本体に表示する名前、`do` は実行する処理です。
この例は A ボタンを 0.1 秒押し、0.5 秒待つ操作を 3 回行います。

本体でコマンドを再読込し、一覧に名前が出るか確認します。
実行前に接続先と Switch の画面を確認してください。
一覧に表示できたことと、実際の入力が届くことは別の確認です。

## 操作と待ちを書く

| 操作 | 書き方 |
|---|---|
| 押して離す | `self.press(Button.A, duration=0.1, wait=0.5)` |
| 同時に押す | `self.press([Button.A, Button.B])` |
| 十字キー | `self.press(Hat.LEFT)`。`Commands.Keys` から `Hat` も import します |
| 待つ | `self.wait(1.0)` |
| 残したい結果をログへ出す | `self.print2("検出しました")` |

停止や一時停止に対応するため、待ちは `self.wait` など本体の API を使います。
モジュールの読込みは再読込時にも行うので、ファイルの最上位で通信、長時間の処理、画面操作を始めないでください。

## 画像や音声を使う

- 映像を使う：`ImageProcPythonCommand` と同梱の `BlocklySampleVision.py` を参照します。
- 音声を使う：`AudioPythonCommand` と `listen_shiny2.py` を参照します。
- 入力の時間や検知条件は対象環境で確認します。作例の値をゲーム全般の成功条件とは扱いません。

画像や音声の検知には上限時間を設け、対象が出なかった場合の終了や分岐を決めます。
条件が成立したときのログと、成立しない画像や音でも止まれるかを確認してください。

## 公開 API の範囲

利用者スクリプト向けに維持している import 経路は `Commands.Keys`、`Commands.PythonCommandBase`、`Commands.McuCommandBase`、`Commands.WakeLink`、`Commands.CommandVision`、`Commands.CommandAudio` です。
アプリ内部の `core` や `ui` の実装を直接使う方法と混同しないでください。

新しく使うメソッドの引数は手元のバージョンの作例と公開 API の定義で確認します。
一つの壊れたコマンドがあっても、他のモジュールの読込みを継続する設計ですが、読込エラーはログで修正してください。

## 詳細資料

- [入力だけの既存作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/MashA.py)
- [画像認識の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/BlocklySampleVision.py)
- [音声検知の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/listen_shiny2.py)
- [ログ出力の作例](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/Commands/PythonCommands/LoggingSample.py)
- [公開 API の定義](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/SerialController/core/user_api_allowlist.py)
- [スクリプト配布](スクリプト配布)
