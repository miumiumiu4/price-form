# 料金表の入力ページ（price-form）

各社の事務員さんが「会社 × 媒体 × 作業内容」の料金を入れるページです。送った料金は、料金表の受け口（Apps Script。コードは非公開リポジトリ arigatou の `apps/price/`）のシート「料金表」に1行ずつ入ります。

## ファイル
| ファイル | 中身 |
|---|---|
| `index.html` `form.css` `form.js` | 入力ページ |
| `config.js` | 送り先（受け口の URL）と、媒体の選択肢 |
| `prices.json` | 本部の標準の料金（入力欄の横に「本部の標準：○円」と目安で出すだけ。ここで送る料金ではない） |

## `prices.json` の出どころ
- 料金の「正」は、非公開リポジトリ arigatou の `apps/company/src/PurePublic.gs` の `PRICE_TABLE`（と同じファイルのオプション・3点セット・決まりの文）です。
- `prices.json` は、arigatou の `sites/honbu/tools/sync-prices.mjs` が `PurePublic.gs` から作ったものを、そのまま写しています（本部サイトの `sites/honbu/data/prices.json` と同じ作り方）。
- ファイルの中の `_note` にある `gas/company/PurePublic.gs` は、Mac の古い置き場所の書き方です。今は arigatou の `apps/company/src/PurePublic.gs` を指します。
- 2026-11-29 の点検時点で、料金の数字（`items`・`options`・`set3` など）は今の `PurePublic.gs` と一致。違うのは決まりの文（`policy`）だけで、このリポジトリの方に古い「（仮）」の印が残っています（本部サイトの `prices.json` は今の文）。決まりの文は別の場で決めている途中のため、ここでは作り直していません。

## 料金を変える時の手順
1. arigatou で `apps/company/src/PurePublic.gs` の `PRICE_TABLE`（と `PRICE_UPDATED` の日付）を直す PR を出す。同じファイルのコメントにあるとおり、本部サイトの `ai/ai-info.md`・`ai/schema.jsonld` の数字もそろえる。
2. arigatou で `sites/honbu/tools/sync-prices.mjs` を動かして `sites/honbu/data/prices.json` を作り直す（このスクリプトは `../gas/company/PurePublic.gs` を読む作りなので、arigatou の中で動かす時は読む場所を `apps/company/src/PurePublic.gs` に向ける）。
3. できた `prices.json` を、このリポジトリの `prices.json` に上書きして PR を出す（手で数字を書きかえない）。
4. 公開ページ（GitHub Pages）で、入力欄の横の「本部の標準」が新しい金額になったことを見る。

## 入力リンクと合言葉
- リンクは `?c=会社番号&t=合言葉` の形です。開くと合言葉はアドレス欄から消え、このタブの中だけで覚えます。
- 合言葉に期限を付ける仕組み（受け口の `FORM_TOKENS`・メニュー「会社の入力リンクを発行する（期限つき）」）を arigatou の PR で足しています。期限切れのリンクで開くと、入力欄は出ずに「期限が切れています」と出ます。
- 合言葉の値は、このリポジトリ・チャット・シートに書きません。
