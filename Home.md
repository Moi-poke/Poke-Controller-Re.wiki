# Poke-Controller Re: の使い方

Poke-Controller Re: は PC から Nintendo Switch へ操作を送り、映像や音声を使って操作を自動化するデスクトップアプリです。
この Wiki には導入、操作、自作コマンドの作成、困ったときの確認手順をまとめています。

![Poke-Controller Re: のメイン画面](https://raw.githubusercontent.com/Moi-poke/Poke-Controller-Re/main/docs/images/main-window.png)

## 初めて使う

1. [導入と起動](導入と起動)で、必要な機材とソフトウェアを準備します。
2. [接続方式](接続方式)で、使用するマイコンに合う通信方式を選びます。
3. Switch-bcon を使う場合は、[BCON接続](BCON接続)で接続を開始します。
4. [設定とプロファイル](設定とプロファイル)で、設定の保存先や複数台の起動方法を確認します。

## 操作を自動化する

| 目的 | 読むページ |
|---|---|
| ブロックを組み合わせて操作を作る | [Blockly](Blockly) |
| 画面の画像や色で判断する | [画像認識](画像認識) |
| ゲーム音を聞く、音を検知する | [音声](音声) |
| PC のコントローラやジャイロを使う | [コントローラ入力](コントローラ入力) |
| Python でコマンドを書く | [Pythonコマンド](Pythonコマンド) |
| 自作コマンドを zip で配る、取り込む | [スクリプト配布](スクリプト配布) |
| Codex や Claude Code に Blockly の作成を依頼する | [外部AI](外部AI) |

## 困ったとき

[トラブルシューティング](トラブルシューティング)から、接続、映像、音声、ログの確認手順を選んでください。
不具合の報告先は [このリポジトリの Issues](https://github.com/Moi-poke/Poke-Controller-Re/issues) です。

## 開発に参加する

- [開発ガイド](開発ガイド)：開発環境、検査、構成を変更するときの参照先。
- [文書一覧](文書一覧)：機能仕様、CLI 契約、設計書の所在。
- [Wikiの編集方針](Wikiの編集方針)：ページの役割、更新方法、文章とリンクの確認方法。

## 対象バージョン

この Wiki は [Poke-Controller Re: の main](https://github.com/Moi-poke/Poke-Controller-Re) を対象にしています。
初回整理では [da68d43](https://github.com/Moi-poke/Poke-Controller-Re/commit/da68d4309df9253149052466035f4bb19833b1f4) の文書と通信方式の登録を照合しました。
各ページの「詳細資料」は更新される `main` を参照するため、過去のバージョンを使う場合は手元のリポジトリに含まれる文書も確認してください。

旧 Modified 版から開発履歴を引き継いだ経緯は、[README の「プロジェクトの系譜」](https://github.com/Moi-poke/Poke-Controller-Re/blob/main/README.md#プロジェクトの系譜)にあります。
本家や別派生版の Wiki は参考資料であり、Re: の導入方法や画面と同じとは限りません。
