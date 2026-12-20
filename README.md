# 脱！AI臭スライドコンペ

配布原稿の内容を保ち、AIとの対話5回以内で本番に使える発表スライドに仕上げます。個人参加、1人1部門・1作品。登壇はありません。

**提出期間　2026年12月24日 00:00 ～ 2027年1月7日 00:00（日本時間）**

[参加・提出ガイド（全12ページ・PDF）](guide.pdf) ・ [connpassで参加登録](https://connpass.com/event/416011/) ・ [競技ルール](https://www.serendicode.com/special/rules/) ・ [提出例](https://www.serendicode.com/special/pdf-slide-demo/)

## 提出先の選択

connpassの「参加者への情報」で課題資料を取得し、次のどちらか一方で提出してください。

| 方法 | 提出完了の目印 | 公開時期 |
| --- | --- | --- |
| Googleフォーム | 必要事項とファイルを送信し、完了画面を表示 | 締切後に特設サイトで公開 |
| GitHub | このリポジトリ宛ての通常のPull Request（PR）を作成し、番号を取得 | 公開Forkにファイルを置いた時点から閲覧可能。締切後に特設サイトにも掲載 |

**GitHubへの提出はGoogleフォームの送信不要です。** 提出前に公開範囲を選んでください。GitHubではコミット履歴、対話履歴、PRの記載事項も公開されます。公開前に個人情報、APIキー、非公開資料、ファイルの作成者情報を確認してください。連絡先の入力はGoogleフォームのみです。

## 原稿の変更範囲

原稿の意味を保てば、見出しや本文は自由に書き換えられます。説明全体の流れを保つ範囲で、ページの順番も多少前後して構いません。ページ数、各ページの情報、数値、単位、出典は維持してください。

## 提出ファイル

論文発表はクジラの鳴き声の検出（12枚）、プロダクト発表は「かいものリレー」（10枚）です。日本語、横16:9。以下のテンプレートをダウンロードしたら部門名を付けて保存してください。

| 論文発表 | プロダクト発表 | 内容 |
| --- | --- | --- |
| Ronbun_slide.pptx | Product_slide.pptx | 編集可能な完成版 |
| Ronbun_slide.pdf | Product_slide.pdf | 同じ内容のPDF |
| Ronbun_prompts.md | Product_prompts.md | [Skill、指示、スクリプト、参照先](templates/prompts.md) |
| Ronbun_conversation.md | Product_conversation.md | [制作中の対話履歴](templates/conversation.md) |
| Ronbun_reproduce.md | Product_reproduce.md | [環境、入力、再実行手順](templates/reproduce.md) |

1ファイル50 MB以内、任意の公開アイコンを含め合計100 MB以内。アイコン例は `Product_avatar.png`。追加の素材やコードは関連するMarkdownと一緒に同名のZIPにまとめられます。Googleフォームでは提出ファイル欄に最大5点、アイコンは別欄です。

## ブラウザでのGitHub提出

1. GitHubにログインし、右上の **Fork → Create fork** で自分のアカウントに複製します。
2. 自分のForkで **Add file → Create new file** を選び、ファイル名に `entries/自分のGitHub名/Product_prompts.md` と入力します。論文発表は `Ronbun_prompts.md` です。内容を貼り、**Commit changes** で自分のForkのmainに保存します。フォルダも同時にできます。promptsをZIPにする場合は別の提出用Markdownから始めてください。
3. 作成したフォルダを開き、**Add file → Upload files** から残りを追加してコミットします。[ブラウザの上限25 MiB](https://docs.github.com/ja/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)を超えるファイルはGitHub DesktopやGitで同じフォルダに保存し、Forkにpushします。
4. Forkのトップで **Contribute → Open pull request** を選びます。提出先は `shimaf4979/ai-slide-entries` の `main`、送信元は自分のForkの作業ブランチです。
5. タイトルは `[Product] 公開名` または `[Ronbun] 公開名`。本文のテンプレートに沿って記入し、差分が自分のフォルダだけであることを確認して **Create pull request** を押します。
6. [PR一覧](https://github.com/shimaf4979/ai-slide-entries/pulls)に自分のPRがOpenで表示されたら提出完了です。マージは不要です。締切前の修正は同じブランチに追加コミットしてください。運営からの連絡はPRのコメントを確認してください。

## Googleフォームでの提出

connpassの「参加者への情報」からフォームを開き、Googleアカウントでログインします。connpassユーザー名、公開名、部門、XまたはDiscordの連絡先を入力し、提出ファイルを添付して送信します。1アカウント1回です。

## 審査

脱AI臭、デザイン品質、内容の忠実性、修正力、再利用性の各10点、合計50点で主催者が審査します。結果はconnpassで案内します。参加規約と素材の利用条件はイベントページと課題資料をご覧ください。
