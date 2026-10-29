# Wiki の編集方針

この Wiki は、利用者が導入、操作、自動化、問題解決の手順を選べるように整理します。
開発者向けの仕様と設計はリポジトリに残し、必要なページから参照します。

## 文書の置き場

| 置き場 | 管理する内容 |
|---|---|
| README | アプリの概要、導入の案内、バージョンごとの変更点 |
| Wiki | 目的別の操作手順、確認する結果、問題解決への案内 |
| `docs/` とコード | API、CLI、ファイル形式、プロトコル、設計根拠、検査の仕様 |
| `docs/archive/` | 完了した計画とレビューの記録 |

手順を実装の順番で並べず、利用者が行う作業の順番で書きます。
チュートリアル、目的別の手順、参照情報、設計の解説を混ぜて一ページに詰め込まないようにします。
ただし、分類名を増やすためだけに短い説明を分割しません。

## 日本語で書く

- 冒頭で対象読者、対象機能、前提を示します。
- 操作は番号付きリストにし、必要な条件と確認結果を近くに置きます。
- 本文は「です・ます」で統一し、画面ラベルと識別子は実物の表記を保ちます。
- 一段落を一つの話題にします。ソースは一文ごとに改行し、段落は空行で区切ります。
- 同じ対象は同じ名前で呼び、異なる対象は呼び分けます。
- 短く直すために、条件、例外、対象バージョン、不確実性を削りません。
- 「簡単」「必ず成功する」といった評価ではなく、実行する操作と観察できる結果を書きます。
- 未実施の検査、GUI 確認、実機確認を実施済みとして書きません。

コマンド、ファイル配置、コードはコードブロックにします。
比較や参照先は表、単純な作業順は番号付きリストを使い、同じ内容を図と文章で重ねません。

## ページとリンク

ページ名には Windows のファイル名に使えない `\ / : * ? " < > |` を含めません。
Markdown のファイル名が Wiki のページ名になります。
`Home.md` を入口、`_Sidebar.md` を共通目次、`_Footer.md` を共通の参照案内に使います。

Wiki 内はページ名への相対リンクを使います。
リポジトリ内の資料には `https://github.com/Moi-poke/Poke-Controller-Re/blob/main/...` または `tree/main/...` の URL を使います。
画像はリポジトリの公開画像を絶対 URL で参照し、ローカルのパスや個人の設定を公開しません。

ページを追加・改名したら、Home、サイドバー、既存ページからのリンクを一緒に更新します。
見出しへのリンクも、GitHub が生成するアンカーを確認します。

## 更新する

Wiki はアプリ本体とは別の Git リポジトリです。
ローカルで編集する場合は次のように取得します。

```cmd
git clone https://github.com/Moi-poke/Poke-Controller-Re.wiki.git
cd Poke-Controller-Re.wiki
```

既存の作業用 clone がある場合は、それを使い、リモートの更新と競合を確認してから編集します。
初回整理時の公開ブランチは `master` です。
別のブランチへ push しただけでは公開されないため、実際の既定ブランチを確認してください。

公開前には次を確認します。

1. 手順を、対象バージョンのコード、CLI ヘルプ、画面ラベルと照合します。
2. Wiki 内リンク、リポジトリの参照先、画像を確認します。
3. ブラウザで、見出し、表、コード、サイドバーとフッターの表示を確認します。
4. 確認済みの範囲と未確認の範囲を記録します。
5. 変更対象を限定してコミットし、公開ブランチへ通常の push を行います。
6. 公開後のページでもリンクと表示を確認します。

実装の変更に関係する手順は、詳細資料と Wiki を同時に見直します。
詳細仕様を Wiki に全文複製して、更新対象を増やさないようにします。
Wiki だけを更新しても、アプリ本体やリポジトリ側の文書は変更されません。

## 構成と記述の参考資料

初回整理では次の原典と実例を確認しました。
他プロジェクトの本文を転載せず、構成と記述の判断に使っています。

- [GitHub 公式「About wikis」](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)：README と Wiki の用途。
- [GitHub 公式「Adding or editing wiki pages」](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)：ファイル名、Git での編集、公開先。
- [GitHub 公式「Creating a footer or sidebar」](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)：共通ナビゲーション。
- [Diátaxis](https://diataxis.fr/)と [How-to guides](https://diataxis.fr/how-to-guides/)：読者の目的による文書の区別。
- [Homebridge Wiki](https://github.com/homebridge/homebridge/wiki/Home)：導入、問題解決、開発資料の案内例。
- [本家 Poke-Controller Wiki](https://github.com/KawaSwitch/Poke-Controller/wiki)：必要機材、導入、自作コマンド、リファレンスの案内例。Re: の現行手順とは区別します。
- [同系統の Extension 版 Wiki](https://github.com/futo030/Poke-Controller-Modified-Extension/wiki)：利用者、コマンド作成者、開発者を分けた案内例。
- [japanese-tech-writing](https://github.com/hikimay/japanese-tech-writing)と [k16shikano の原典](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d)：段落、論証、必要な留保、不要な演出の点検。
- [japanese-technical-writing](https://github.com/libratechw/japanese-technical-writing)：手順書など実用文の目的、読者、確認結果に応じた構成。
- [yomiyasu](https://github.com/nanaism/yomiyasu)：意味や条件を保ちながら、主述関係、修飾、文のつながり、不要な装飾を見直すための推敲スキル。

スキルの利用件数や独自の採点だけで、文章の正確さや読みやすさを保証しません。
事実はリポジトリや実際の表示・動作と照合して確認します。
