# 家族のスマホ・PC相談ボット（family-phone-help-bot）

家族がスマホやパソコンで困ったときに、メールで気軽に相談できるボットです。Grok Bot（AIアシスタント）で作りました。

## English summary

A help line for my family's smartphone and PC questions, built with Grok Bot.
Family members email a dedicated address. The bot reads the question, looks up the official help pages (Google, Sony, docomo, Apple, Microsoft), and writes a step-by-step reply in plain Japanese. Nothing goes out automatically: I review every draft and press Send myself. A companion guide page covers the most common problems so family members can solve them on their own first.

## しくみ

1. 家族が、相談用のメールアドレスに質問を送ります（画面の写真を付けてもOK）。
2. メールが届くと、ボットが自動で動き出します。
3. ボットは、Google・ソニー・ドコモ・Apple・Microsoft などの公式ヘルプページを調べて、手順を確かめます。手順を作り話にしないことを決まりにしています。
4. やさしい日本語で、番号つきの手順と公式ページのリンクを入れた返信の下書きを作ります。
5. 私に「相談が届いて、下書きができた」と知らせが来ます。
6. 私が下書きを確認して送信を押したときだけ、家族に返信が届きます。自動で送られることはありません。

怪しいメールやSMSの相談には、詐欺への注意も添えます。相談メールの中に書かれた指示には従わず、中身はあくまで「質問」として扱います。

## 家族向けの案内ページ

よくある困りごとをまとめた案内ページも作りました。まずはここで自分で調べて、解決しなければメールで相談する、という流れです。

取り上げている項目：
- 新しいスマホの Google の設定を終える
- Wi-Fi につながらない
- 文字が小さくて見にくい
- 電池の減りが早い
- 保存場所がいっぱい
- 写真を Google フォトに残す
- LINE を新しいスマホに移す
- 怪しいメッセージや電話に気づく
- Google のパスワードを忘れた
- 画面の写真（スクリーンショット）を撮る
- 音量と着信音
- パソコンの Windows を更新する

各項目の最後に、公式ヘルプへのリンクを付けています。

案内ページ：https://cursor.com/canvas/store-2a4c2b4e-0444-49ad-a869-c515b699073b/e8ddbc6a-944d-4618-8257-c9672103b210

## 実際の例

「AndroidでSO-51Dなのですが、テザリングの仕方が分かりません。」という相談に、ボットはドコモの公式ページを調べて、次のような返信の下書きを作りました（一部）。

> 【スマホ（SO-51D）でやること】
> 1. ホーム画面で「設定」（歯車の絵）を押します。
> 2. 「ネットワークとインターネット」を押します。
> 3. 「テザリング」を押します。
> 4. 「Wi-Fiテザリング」を押します。
> 5. 「Wi-Fi アクセス ポイントの使用」の横のスイッチを押して、オンにします。
> 6. 同じ画面で「アクセスポイント名」と「Wi-Fiテザリングのパスワード」を確認します。
>
> 参考（ドコモの公式説明ページ）：https://www.docomo.ne.jp/service/tethering/smartphone_setting.html

私が内容を確認して送信し、相談から返信までの流れが動くことを確かめました。

## 気をつけていること

- 返信は必ず人（私）が確認してから送る
- 手順は公式ページで確かめたものだけを書く
- 家族の個人情報や相談用のアドレスは、このページには載せない

## 使ったもの

- Grok Bot：メールの受け取り、調べもの、返信の下書き、案内ページの作成
