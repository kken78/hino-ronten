# LINK_SCHEMA.md — 参照表とリンク台帳の規則

この文書は規範である。`tools/` の実装はこの文書に従う。キー・列・状態・正規化・照合の規則を変えるときは、この文書を先に改定し、検査 → 生成の順で実装を追従させる（CLAUDE.md 制約3）。設計判断の経緯は DESIGN.md に置く。

---

## 1. ファイルの共通形式

- TSV、UTF-8（BOMなし）、改行は LF、1行目がヘッダ
- セルの中にタブ・改行を入れない
- evidence・context は §4 の正規化を通した値を書く。名称（to_label・name など）は正規化せず、元のデータの表記のまま書く（どのデータの表記を使うかは §3 と §8 による）
- 空欄は空文字とする。推定で埋めない
- 行は、ファイルごとの行のキーの順に並べる。キーの列は文字コード順とし、記録の台帳の row と step（1からの整数）は数の順とする（リンク台帳は from → to → method、テーマの定義は theme → kind → value（§11）、記録の台帳は §15 の各台帳の行のキー、施設の参照表は key（§15.8）、役職と課の参照表は (fiscal_year, role)（§12.2）。系譜表と別名辞書は、並び順を決めていない）。並び順に意味を持たせない
- 引用（記録の台帳の quote）は原文の表記のまま書き、照合のときに §4 の正規化をかける

---

## 2. キー

| 接頭辞 | 対象 | 形式 | 例 | 元のデータ |
| --- | --- | --- | --- | --- |
| bq | 議会だよりの一般質問 | `bq:<号>/<議員名>/<問番号>` | `bq:36/中西佳子/2` | council-dashboard `docs/data/questions.json` の issue・member・q_num |
| sp | 会議録の発言 | `sp:<sid>` | `sp:0000008942_20260305_0161` | hino-council-search `public/data/index/<年>.json` の sid |
| plan | manifest にある計画 | `plan:<id>` | `plan:kodomo` | shiga-hino-plans `data/manifest.json` の id |
| lin | manifest に無い前の期の計画 | `lin:<系列>/<期>` | `lin:kodomo/2` | `ref/lineage.tsv` |
| node | 計画の事業 | `node:<id>/<key>` | `node:jisshi/e001` | `data/plans/<id>.json` の programs（`items[].key`） |
| fh | 当初予算の附表の事業 | `fh:<附表id>/<key>` | `fh:fuhyo-r8/b001` | shiga-hino-plans `data/fuhyo/<附表id>.json` の `pillars[].items[].key` |
| none | 計画に当たる事業が無いこと（記載なし） | `none:<id>` | `none:jisshi` | shiga-hino-plans `data/manifest.json` の id |
| gi | 議案 | `gi:<会議id>/<議案番号>` | `gi:0000008942/議第115号` | hino-council-search `public/data/gian.json` の会議の id と `agenda[].no` |
| iq | 一般質問の問い | `iq:<sid>` | `iq:0000008397_20250310_0285` | hino-council-search `public/data/proceedings.json` の一般質問（kind が ippan）の turns で、問い（q）の最初の発言の sid |
| sq | 議案の質疑のまとまり | `sq:<sid>` | `sq:0000008942_20260305_0013` | hino-council-search `public/data/proceedings.json` の質疑（kind が shitsugi）のまとまりの、最初の発言の sid（from） |
| rp | 委員会の審査報告（委員長の報告） | `rp:<sid>` | `rp:0000008942_20260323_0012` | hino-council-search `public/data/proceedings.json` の委員長の報告（kind が report）の区切りの、最初の発言の sid（from）（DESIGN.md ADR-34 の7） |
| hs | 補正予算の回 | `hs:<回の id>` | `hs:r6-ippan-03` | hino-town-docs `data/struct/hosei-kai.tsv` の id（DOCS_SCHEMA §13.4。DESIGN.md ADR-34 の3） |
| hj | 補正予算の概要の○の行と、特別会計・企業会計の主な内容の行 | `hj:<回の id>/<行の key>` | `hj:r6-ippan-05/m001`、`hj:r6-kokuho-01/t001` | hino-town-docs `data/struct/hosei-maru.tsv` の kai と key（DOCS_SCHEMA §13.4・§13.6） |
| hk | 補正予算の概要の款の表の行 | `hk:<回の id>/<行の key>` | `hk:r6-ippan-03/out-03` | hino-town-docs `data/struct/hosei-kan.tsv` の kai と key（DOCS_SCHEMA §13.4・§13.6） |
| hz | 補正予算の概要の繰越明許費・債務負担行為・地方債の事項 | `hz:<回の id>/<行の key>` | `hz:r6-ippan-10/z001` | hino-town-docs `data/struct/hosei-jiko.tsv` の kai と key（DOCS_SCHEMA §13.4・§13.6） |
| doc | 町の公開資料（1本、またはそのページ） | `doc:<id>` または `doc:<id>/<ページ>` | `doc:koho-no792-04`、`doc:koho-no792-04/1` | hino-town-docs `data/sources.tsv` の id と、PDF のページ（1から） |
| pt | 計画の原典の文字（1本、またはそのページ） | `pt:<id>/<名前>` または `pt:<id>/<名前>/<ページ>` | `pt:youho/honpen`、`pt:youho/honpen-202503/25` | shiga-hino-plans `data/sources_index.tsv` の id と file（拡張子を除いた名前）と、PDF のページ（1から）。原典の文字は `data/text/<id>/<名前>.txt` と `data/text_raw/<id>/<名前>.txt`（shiga-hino-plans PLAN_SCHEMA §10） |
| fa | 施設（建物・場所） | `fa:<英字>` | `fa:nishioji-yo` | `ref/shisetsu.tsv` の key（§15.8） |
| dist | 地区（公民館の単位の7地区） | `dist:<英字>` | `dist:hino` | `ref/chiku.tsv` の key（§12.1。DESIGN.md ADR-32） |
| org | 組織（町の外の組織：自治会・区長会・協議会など） | `org:<英字>` | `org:kucho-kai` | `ref/soshiki.tsv` の key（§12.1。DESIGN.md ADR-32） |
| waku | 分野の枠組み（`waku:<枠組みの id>`）と、その要素（`waku:<枠組みの id>/<要素の番号>`） | `waku:<英字>`・`waku:<英字>/<1からの整数>` | `waku:kaigo-hokenryo`、`waku:kaigo-hokenryo/6` | `ref/waku.tsv` の waku と n（§12.3。DESIGN.md ADR-37） |
| tk | 分類の体系（`tk:<体系の id>`）と、その要素（`tk:<体系の id>/<要素の番号>`） | `tk:<英字>`・`tk:<英字>/<1からの整数>` | `tk:kaigo9`、`tk:kaigo9/12` | `ref/taikei.tsv` の taikei と n（§12.5。DESIGN.md ADR-38） |
| mb | 議員 | `mb:<名前>` | `mb:松田洋子` | hino-council-search の proceedings.json の一般質問の member と index の name、council-dashboard の questions.json の member。名前のそろえ方は bq と同じ |
| bk | 予算書の款項目節（予約） | `bk:<年度>/<会計>/<款>/<項>/<目>/<節>` | | まだ無い（DESIGN.md ADR-34 の8） |
| kk | 決算書の款項目節（予約） | `kk:<年度>/<会計>/<款>/<項>/<目>/<節>` | | まだ無い（DESIGN.md ADR-34 の8） |
| kd | 決算の回（予約） | `kd:<回の id>` | | まだ無い（DESIGN.md ADR-34 の8） |
| sk | 主要な施策の成果を説明する書類の事業の行（予約） | `sk:<id>/<行の key>` | | まだ無い（DESIGN.md ADR-34 の8） |

- bq の議員名は、member を NFKC 正規化し、空白を除いたもの。この形で326問すべてが一意であることを確認済み（2026-10-10）
- sp は発言の位置に依存し、node の key は元のデータの管理に依存するため、単独では信頼しない。リンク台帳では §5 の照合を、記録の台帳では §15.1 の引用の照合を通す
- node は programs を持つ計画の事業にだけ定義する。key は shiga-hino-plans が事業に付ける番号で、一度付けたら変えず、使い回さない（shiga-hino-plans の CLAUDE.md・PLAN_SCHEMA）。key の無い事業は指さない
- node は、2026-10-19 に番号（`groups[].no`・`subgroups[].no`・`items[].no`）による形から key による形に替えた。番号の無い事業（jisshi など6計画）を指せないため（issue #1）。替えた時点で、台帳に node の行は無かった
- gi は、テーマの定義（§12）、テーマのノートのデータ（§13）、記録の台帳（§15）、議案と回の台帳（`links/gian-yosan.tsv` の from。§7 gian-yosan）で使う。議案番号は gian.json の表記のまま（例「議第115号」「決議案第2号」）。同じ会議に同じ番号の議案が2つ以上あれば、その会議の gi は作らずに止める
- fh は、附表の台帳（`links/fuhyo.tsv`・`links/fuhyo-years.tsv`。§7 fuhyo・fuhyo-years）、○の行と附表の台帳（`links/hosei-fuhyo.tsv`）の to、記録の台帳の target（§15.2・§15.7・§15.10）で使う。none は、附表の台帳（`links/fuhyo.tsv`）だけで使う（§7 fuhyo）。○の行と附表の台帳では none を使わず、附表に当たる事業の無い○の行は台帳に書かずに一覧に出す（§7 hosei-fuhyo。2026-11-09、依頼者の決定。PR #19 の問い1）（DESIGN.md ADR-34 の1・5）。fh の key は shiga-hino-plans が附表の事業に付ける番号で、一度付けたら変えず、使い回さない（shiga-hino-plans の PLAN_SCHEMA §9）。none は、附表の事業が `<id>` の計画のどの事業にも当たらないこと（記載なし）を表す決まったキーで、事業を指さない
- iq・sq・rp と doc・pt は、記録の台帳（§15）とテーマの定義（§12）とテーマのノートのデータ（§13）だけで使う。iq・sq・rp は sid と同じく位置に依存するため、記録の引用（quote）が発言の本文にあることで照合する。doc・pt は、引用がそのページの原典の文字にあることで照合する（§15.1）
- hino-town-docs の定例記者会見の掲載ページ（id が `kaiken-<日の8桁>-page`。format が html）は、記録の台帳とテーマの定義に書かない。掲載ページの本文は、会見を行ったことと資料へのリンクの字だけで、会見の中身が無いため。記者会見は、次第と資料の PDF を `doc:<id>/<ページ>` で引く（2026-11-09、依頼者の決定。§11 の書かない資料の検査で止める）。ほかの html の資料の扱いは次の項
- 本文のある html の資料（hino-town-docs の format が html で、町のページの本文の文字を data/text に取り込んだもの。定例記者会見の掲載ページを除く）は、記録の台帳に `doc:<id>/1` で、テーマの定義の資料の行（§12）にページ無しの `doc:<id>` で書いてよい。本文は1ページとして扱い、引用は data/text のその本文で照らす（html の資料には data/text_raw が無い。§15.1）。資料の日付（DESIGN.md ADR-19 の時点の取り方）は台帳の date で、これはページの更新日なので、会や催しの日とは違うことがある。会や催しの日は、本文か、同じ出来事のほかの資料で確かめる。出典の url はページの url で、道具が付ける `#page=1` は表示に影響しない。2026-11-10 に依頼者が、chiiki の2本（chiiki-jichikai-forum・chiiki-jichikai-ikenkokan）を資料として書いてよいと決めた（DESIGN.md §6 の判断事項39）。ほかの html の資料を使うかは、テーマの定義の資料の行を決めるときに依頼者が決める（§12）
- pt は計画の版ごとの原典の文字を指す。改正の前の版は、file の名前の末尾に策定か改正の年月6桁が付く（例 `honpen-202503`。shiga-hino-plans PLAN_SCHEMA §10.3）。計画の JSON の項目を指す参照（`plan:<id>/<tab>/<type>/<n>/<item>`、§13.1）とは別のもので、引用の照らし先には pt を使う（DESIGN.md ADR-22）
- fa は、施設の記録（§15.8）・テーマの定義（§12）・テーマのノートのデータ（§13）で使う。名前や所在地では施設を決められないので、参照表で決めた英字のキーとする（DESIGN.md ADR-23）
- mb も、記録の台帳・テーマの定義・テーマのノートのデータで使う。3つの入力で、この形の名前が一致することを確認した（2026-10-25。審議の記録25人・発言25人・議会だより13人）。表記の揺れが出たら、別名辞書に足す方法を決めてから使う
- rp は、審査報告の記録（§15.10）の question、記録しない文（§15.9）の question、テーマの定義の kind 報告（§12）で使う。報告の区切りの最初の発言の sid を指す（DESIGN.md ADR-34 の7）
- 段落の位置（DESIGN.md ADR-39 の1）：会議録の発言の中の段落は `sp:<sid>/<段落>` と書く（例 `sp:0000008116_20240917_0015/5`）。同じ発言の続いた段落は `sp:<sid>/<始め>-<終わり>`（始め＜終わり。例 `sp:0000008116_20240917_0015/5-7`）と書く。問いと事項の対応（§15.12）の hani（範囲）だけで使う
  - 段落の数え方：lock の版の発言の本文（hino-council-search `public/data/index/<年>.json` の text）を改行（LF）で分け、空か空白だけの部分を除いて、頭から1、2、…と数える。改行の無い本文は段落1つとする。改行は、PDF の段落の最初の行の字下げによる区切りである（hino-council-search README の index の text の注）
  - この数え方は、hino-council-search の画面の `#sid=<sid>&p=<段落>`（本文を改行で分けた塊のうち空でないものを1から数える）と、審議の記録（proceedings.json）の一般質問・議案質疑の台帳の段落の番号（`sid:段落番号`。段落は1から）と同じである。2026-11-16 に、lock 3f794e7 の発言32,272件で、画面の数え方と段落の数がすべて同じであることと、審議の記録の段落の番号5,597か所がすべてその発言の段落の数の中にあることを確かめた
  - 画面で開くときの url は `https://kken78.github.io/hino-council-search/#sid=<sid>&p=<段落>` とする
  - sid は、`/`・`,`・`:`・空白を含まない（lock 3f794e7 で確かめた。`-` を含む sid はある）。そのため、段落の位置は最後の `/` で sid と段落に分ける
- hs・hj・hk・hz は、hino-town-docs の構造化の層の行を指す（DESIGN.md ADR-34 の3）。回の id と行の key は hino-town-docs が付け、形は hino-town-docs の DOCS_SCHEMA が決める。このリポジトリが hino-town-docs に求める形は DESIGN.md ADR-34 の3 にある（このリポジトリから hino-town-docs には書かない）。hs は議案と回の台帳（`links/gian-yosan.tsv`）の to と記録の台帳の target、hj は記録の台帳の target と、○の行（key の頭が m）だけを○の行と附表の台帳（`links/hosei-fuhyo.tsv`）の from（特別会計・企業会計の主な内容の行（t）は、○の行と附表の台帳の対象にしない。2026-11-09、依頼者の決定。PR #19 の問い2）、hk・hz は記録の台帳の target で使う。提案理由の記録（§15.11）の maru は○の行の hj だけ（DESIGN.md ADR-35）
- hs・hj・hk・hz は、hino-town-docs で検収の済んだ行だけを target で指す。検収の済んでいない行を指す記録の行は、candidate のまま置く（§15.1 の、原典の文字の無いページの扱いと同じ。DESIGN.md ADR-34 の3）
- hs・hj・hk・hz の元のデータと照合のしかたは次のとおり（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）
  - 回の id と行の key の形は hino-town-docs の DOCS_SCHEMA §13.4 による。回の id は `<年度>-<会計の略>-<号2桁>`（年度は r・h の形、会計の略は DOCS_SCHEMA §13.3、号は議案の題の号）。行の key は回の中で一意で、一度付けたら変えず、使い回さない。id と key は英小文字・数字・`-` だけで、`/` と `:` を含まない
  - 回の年度・会計・号は、id の字から取らず、`hosei-kai.tsv` の fiscal_year（西暦）・kaikei・gou（整数）で比べる。号の桁と、令和元年度の書き方（r1）に依らないため
  - 会計の名前と略の対応の表は、このリポジトリに写さない。lock の版の `hosei-kai.tsv` の title から、題の頭の「令和N年度日野町」（あれば）と、題の終わりの「補正予算」（あれば）・「（専決処分）」（あれば）・「（第N号）」を除いた字（§4 の正規化のあと）と、kaikei の組を使う。lock の hino-town-docs を 60cd50b に上げたとき、令和3〜5・7年度の回の題に、「補正予算」の字の無い形（「後期高齢者医療特別会計（第１号）」など4件）と、号の前に「（専決処分）」の付く形（「令和７年度日野町一般会計補正予算（専決処分）（第６号）」1件）があり、「補正予算（第N号）」を除く決まりでは会計の名前が取れなかった。題は原典の字なので直さず、除く字を広げた（2026-11-13、依頼者の決定）
  - 行の種類は key の頭で分ける。hk は `in-`（歳入）・`out-`（歳出の目的別）・`sei-`（歳出の性質別）、hj は `m`（○の行。kind が maru）・`t`（特別会計・企業会計の主な内容の行。kind が toku）、hz は `z`（繰越明許費・債務負担行為・地方債の別は `hosei-jiko.tsv` の kind）
  - hk は `hosei-kan.tsv` のどの行も指せる（款、款の内訳、うち臨時財政対策債、合計、性質別の区分と内訳）
  - hz の回は hino-town-docs の決まりによる。会計の見出しの無い事項は、同じ資料の一般会計の回に付く（DOCS_SCHEMA §13.6。kaikei が空の行）
  - 会計の額の行（`hosei-kaikei.tsv`。key は `a<3桁>`）は指さない。特別会計・企業会計の補正は、その会計の回（hs）と主な内容の行（hj の t の行）で指す
  - 回の表は、資料のある回だけを持つ（DOCS_SCHEMA §13.6）。議案はあるが資料の無い回には hs が無い（§7 gian-yosan）
  - 名前の字（title・name）は原典の字のままで、全角の数字や字の間の空白を含む。照合のときに §4 の正規化をかける
  - 検収の済んだ行：hj・hk・hz は、検収の台帳（hino-town-docs `data/struct/audit/hosei-<年度>.tsv`。DOCS_SCHEMA §13.10）で table と row（`<回の id>/<行の key>`）が同じ行が次の3つを満たすもの。(1) 台帳の key が、lock の版の表の行から DOCS_SCHEMA §13.10 の作り方で作り直した key と同じ（値が変わると key が変わる）。(2) checked が ✓。(3) note が「要人確認:」で始まらない。hs は、その回を kai に持つ `hosei-kan.tsv`・`hosei-maru.tsv`・`hosei-jiko.tsv` の行が1行以上あり、それがすべて検収の済んだ行であるもの（回の表には検収の台帳が無いため）
- bk・kk・kd・sk は予約したキーで、元のデータはまだ無い。台帳と記録の台帳に行を書かない（§11 の予約したキーの検査で止める。DESIGN.md ADR-34 の8）。bk・kk の各段は番号とし、項・目・節は無い段まででよい。款項目節の体系は年度と会計で共通なので、当初と号の段は置かず、回は hs で表す。kd の回の id は、hino-town-docs が `<年度>-<会計の略>` の形で付けた（DOCS_SCHEMA §13.4。`data/struct/kessan-kai.tsv`）。予約は、決算の認定の議案を議案と回の台帳に足すと決めるまで解かない（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）。sk の id と行の key は hino-town-docs が付ける。款の行（hk）が款の番号を持つので、bk の款の段とは番号で当てられる

まだ無い資料（DESIGN.md ADR-34 の文脈の表と8）：いまは無いが、後で手に入るかもしれない資料。2026-11-07 に町のサイトの一覧4,118件と会議録で確かめた。

| 資料 | 作られる根拠 | いまの所在 | 中身の単位 | 手に入ったらつなぐ先 |
| --- | --- | --- | --- | --- |
| 当初予算書・補正予算書と予算に関する説明書（歳入歳出予算事項別明細書など） | 地方自治法211条・施行令144条 | 町のサイトに無い | 款項目節、説明欄の事業名、ページ | 款の行（hk）、○の行・附表の事業、質疑の字（款・頁） |
| 決算書と附属書類（事項別明細書・実質収支に関する調書・財産に関する調書） | 233条・施行令166条 | 無い。決算の概要と監査委員の意見書はある | 款項目節の決算額、不用額、翌年度への繰越 | 款の行、繰越明許費の事項（hz）、質疑の字 |
| 主要な施策の成果を説明する書類 | 233条5項 | 無い（DESIGN.md 判断事項10） | 事業ごとの決算額と成果 | 附表の事業（fh、fuhyo-years）、○の行 |
| 委員会の会議録（予算決算特別委員会・常任委員会） | 委員会条例・会議規則 | 無い。委員長の報告だけ本会議に残る | 発言 | 委員長報告の記録の行の元の発言。議案の質疑の束（sq）と同じ形 |
| 議案書・提案理由説明書 | 本会議で配付 | 無い。議案の題と結果だけ gian.json にある | 議案の全文 | 議案（gi） |
| 委員会の付託表・審査報告書 | 会議規則 | 無い | 議案と委員会の対応 | 委員長報告の記録の bill |
| 例規集（行政組織規則・事務分掌規則・委員会条例・会議規則） | 条例・規則 | 町のサイトの外の例規集 | 課の設置と分掌 | 役職と課の参照表、課のキー（DESIGN.md 判断事項27） |
| 財政事情の公表 | 243条の3 | 町のサイトにある。hino-town-docs にまだ無い | 款ごとの執行状況 | 款の行 |

まだ無い資料は、どれも次のとおり同じ扱いにする（DESIGN.md ADR-34 の8）。

- (a) キーを予約し（bk・kk・kd・sk）、元のデータの欄は「まだ無い」と書き、台帳と記録の台帳に行を書かない（§11 の検査で止める）
- (b) 質疑に出た字は target_text（§15.2）に残し、手に入ったときにその字から機械で候補を作る。データ化されたときは、この節の元のデータを書き足し、target_text の「款:」の字から機械で候補を作って target に足す。記録の行の quote・target_text は変えない
- (c) 手に入ったら、文書は hino-town-docs、会議録は hino-council-search に原典として入れ、構造化は hino-town-docs、対応はこのリポジトリに置く（DESIGN.md ADR-10 の分け方）。既存の記録の行は付け直さない。委員会の会議録は、hino-council-search に入れば本会議と同じ形（sp・sq。会議の id が違うだけ）で指せるので新しいキーは置かず、審査報告の記録の origin の列（§15.10）を予約する。議案書・付託表・例規は、hino-town-docs に入れば doc で指せるのでキーを予約しない
- (d) 資料ごとの入手の見込みと手段（情報公開請求、議会事務局、町からの提供）は DESIGN.md §6 の判断事項に1行ずつ書き、決めるのは依頼者

---

見方のキー（DESIGN.md ADR-31）：点をまとめて見る単位のキー。事業の node キー（`node:<計画の id>/<事業の key>`）、期の計画の plan キー（`plan:<計画の id>`。例 `plan:kaigo9`）、施設の fa キー（`fa:<key>`）、地区の dist キー（`dist:<key>`）、組織の org キー（`org:<key>`）、枠組みの要素の waku キー（`waku:<枠組みの id>/<要素の番号>`。要素の番号は1から。枠組みそのもの `waku:<枠組みの id>` は見方にしない）、分類の体系の要素の tk キー（`tk:<体系の id>/<要素の番号>`。要素の番号は1から。体系そのもの `tk:<体系の id>` は見方にしない）、テーマの id（`<theme>`。テーマ全体を1つの見方とする）の8つ（地区と組織は DESIGN.md ADR-32、枠組みの要素は ADR-37、分類の体系の要素は ADR-38 で足した）。会計のキーは、要る題材の形の確かめで決めて足す。

- waku は、テーマの定義（§12 の kind 枠の value と、点の行の views）とテーマのノートのデータ（§13）で使う。枠組みと要素は ref/waku.tsv（§12.3）で決める。要素の名前は出典の語のままで、要素の間の関係（図の矢印）は持たない（DESIGN.md ADR-37 の4）
- tk は、テーマの定義（§12 の kind 体系の value と、点の行の views）とテーマのノートのデータ（§13）で使う。体系と要素は ref/taikei.tsv（§12.5）で決める。要素の名前は原典の見出しの字のままで、名前を作らない。体系は町が計画の中で決めた分け方で、何が何を決めるかは示さないので、枠組み（waku）とは別の種類とする（DESIGN.md ADR-38 の2）

## 3. リンク台帳 `links/<method>.tsv`

ファイル：`links/mention.tsv`、`links/program.tsv`、`links/fuhyo.tsv`（附表と計画の事業の対応。列の使い方は下の「附表の台帳」）、`links/fuhyo-years.tsv`（附表の事業の年度をまたぐ対応。列の使い方は下の「年度の台帳」）、`links/gian-yosan.tsv`（予算の議案と補正予算の回の対応。列の使い方は下の「議案と回の台帳」）、`links/hosei-fuhyo.tsv`（補正予算の概要の○の行と附表の事業の対応。列の使い方は下の「○の行と附表の台帳」）。人が付け替えた行は `links/relink.tsv` に置く（§6 付け替え）。semantic を使う場合は `links/semantic.tsv` を加え、列の使い方をこの節に追記してから使う。crosswalk は台帳に行を持たず、`ref/crosswalk.tsv` から表示のときに求める（DESIGN.md ADR-3）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| from | 議会側のキー（bq・sp） | `sp:0000008942_20260305_0161` |
| to | 計画側のキー（plan・lin・node） | `plan:kodomo` |
| method | mention・program・semantic・relink・fuhyo。年度の台帳と○の行と附表の台帳は name・manual、議案と回の台帳は title | `mention` |
| evidence | 一致した語（正規化後） | `子ども・子育て支援事業計画` |
| where | from のどこで一致したか。bq は title・question_text・answer_title・answers、sp は text | `text` |
| context | evidence を含む前後各15文字の抜粋（正規化後）。前後が15文字に満たない場合は、ある分だけ | `す。まとめるにあたりましては、子ども・子育て支援事業計画に掲げる3つの基本目標に分類し` |
| to_label | 確定した時点の to の名称。plan は manifest の name、lin は `ref/lineage.tsv` の name、node は `data/plans/<id>.json` の事業名（items[].name）。表記は元のデータのまま | `第3期 日野町子ども・子育て支援事業計画` |
| status | candidate・confirmed・rejected | `candidate` |
| reviewer | 確定・却下した人。candidate では空 | |
| date | 確定・却下した日（YYYY-MM-DD）。candidate では空 | |
| note | 期の判別の根拠、却下の理由など | `2026-03-05 は令和7年度。第3期（2025〜2029年度）` |

- 行の同一性は (from, to, method) の組とする。同じ組の行は1行だけ置く
- 例の行は、令和8年3月定例会議の企画振興課長の発言（実在）から作った候補で、まだ人は確定していない

附表の台帳（`links/fuhyo.tsv`）は、同じ11列を次のように使う（DESIGN.md ADR-10）。

- from：附表の事業（fh）。to：計画の事業（node）か、記載なし（none）。method：fuhyo
- evidence・context：附表の事業名（§4 の正規化を通した値。evidence と context は同じ）。where：name
- to_label：node は計画の事業名（items[].name）、none は「記載なし」
- note：候補を作った決まり（§7 fuhyo）、却下の理由など

年度の台帳（`links/fuhyo-years.tsv`）は、同じ11列を次のように使う（DESIGN.md ADR-33）。

- from：前の年度の附表の事業（fh）。to：後の年度の附表の事業（fh）。method：name（事業名の一致）か manual（名前が変わった事業を人がつないだもの）。この台帳だけは、method が台帳のファイル名と違う（§11 方法の制限）
- evidence・context：from の事業名（§4 の正規化を通した値。evidence と context は同じ）。where：name
- to_label：to の事業名（items[].name）。表記は元のデータのまま
- note：候補を作った決まり（§7 fuhyo-years）、manual の行の根拠（両年度の事業概要の一致する部分）、判定の出どころ

議案と回の台帳（`links/gian-yosan.tsv`）は、同じ11列を次のように使う（DESIGN.md ADR-34 の4）。

- from：補正予算の議案（gi。専決処分の承認と報告の議案を含む）。to：補正予算の回（hs）。決算の認定の議案と決算の回（kd）は、決算の回のキーができてから足す。method：title（議案の題から取った年度・会計・号の一致）。この台帳は、method が台帳のファイル名と違う（§11 方法の制限）
- evidence・context：from の議案の題（gian.json の title。§4 の正規化を通した値。evidence と context は同じ）。where：title
- to_label：to の回の題（hino-town-docs `data/struct/hosei-kai.tsv` の title。原典の字のまま。特別会計・企業会計の回は「令和N年度日野町」の無い字。例「国民健康保険特別会計補正予算（第 1 号）」）（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）
- note：候補を作った決まり（§7 gian-yosan）、判定の出どころ
- 専決処分の承認と報告の区別は議案の題で分かるので、列を足さない

○の行と附表の台帳（`links/hosei-fuhyo.tsv`）は、同じ11列を次のように使い、補正の種類の列 kind を足す（DESIGN.md ADR-34 の5）。

- from：補正予算の概要の○の行（hj のうち key の頭が m の行。hino-town-docs `hosei-maru.tsv` の kind が maru の行）。特別会計・企業会計の主な内容の行（key の頭が t の行）は対象にしない（2026-11-09、依頼者の決定。PR #19 の問い2）。to：同じ年度の附表の事業（fh）。附表に当たる事業が無い○の行は台帳に書かず、一覧（name_unmatched.tsv。§7 hosei-fuhyo・§11）に出す（2026-11-09、依頼者の決定。PR #19 の問い1）。method：name（事業名の一致）か manual（名前の一致しない組を人がつないだもの）。この台帳は、method が台帳のファイル名と違う（§11 方法の制限）
- evidence・context：from の行の名前（§4 の正規化を通した値。evidence と context は同じ）。where：name
- to_label：to の事業名（items[].name）。表記は元のデータのまま
- kind：補正の種類。列は note の次（12列目）。増額（附表の事業の増額）・減額（附表の事業の減額）・財源更正（補正額が0で、説明に財源の字がある）・新規（附表に無く、概要の説明に「新規計上」か「新たに」の字がある）・附表に無い（附表に無く、新規の字も無い。新規か主な事業でないかは原典では決まらない）のどれか。台帳の行には増額・減額・財源更正だけを付ける。新規と附表に無いは、附表に名前の一致する事業の無い○の行の一覧（name_unmatched.tsv）にだけ出す（2026-11-09、PR #19 の問い1 の決定による）。名前が一致しても、金額が0で説明に「財源」の字が無い○の行は、kind が決まらないので台帳に行を作らず、一覧（kind_undecided.tsv。§7 hosei-fuhyo・§11）に出す。新しい kind は作らない（2026-11-13、依頼者の決定）。1行に2つ以上あるときは「,」で並べる（1行に新規と増額が混ざる行がある）
- note：候補を作った決まり（§7 hosei-fuhyo）、manual の行の根拠（○の行の説明と附表の事業概要の一致する部分）、判定の出どころ

---

## 4. 正規化

evidence・context と、照合の相手の本文に、同じ規則をかける。順に次のとおり。

1. NFKC 正規化
2. 改行に続く会議録のページ番号（`\n` の後の「数字-数字」）を除去
3. 前後をハイフンで挟んだページ番号（「-数字-」）を除去
4. 空白（全角・半角・改行・タブ）をすべて除去

- 照合のときは、台帳に記録済みの context にも現在の規則をかけ直してから比べる
- この規則は、hino-council-search の解析器の改善（ページ番号の除去など）に追従するためのもの。規則を変えたときは、全台帳の照合をやり直し、一致・移動・停止の件数を DESIGN.md ADR-4 に追記する
- 2026-10-10 の規則で、2026-08-01 と 2026-10-10 の会議録の発言索引を比べた結果は DESIGN.md ADR-4 にある

---

## 5. 位置依存キーの照合

ビルドのたびに、台帳の confirmed と candidate の全行について行う。rejected の行は、sp の移動を探すためだけに同じ手順をかける（下の「rejected の行」）。

sp（会議録の発言）：

1. sid の発言が存在し、その正規化本文に context が含まれる → 一致
2. 含まれない、または sid が存在しない → sid の最後の連番を除いた部分が同じ発言のうち、連番が前後5以内のものを探す
   - 1件だけ context を含む → 移動。移動先の sid を一覧（moved.tsv）に出す。その行は、人が from を書き換えるまで出力に使わない。ビルドは続ける
   - 0件、または2件以上 → 停止。行を一覧（stopped.tsv）に出し、終了コード1で終える

bq（議会だよりの質問）：where の欄の正規化テキストに context が含まれなければ停止する。where が answers の行は、answers のいずれかの要素の text に含まれれば一致とする。

node：現在の `data/plans/<id>.json` の programs に同じ key の事業が無いか、その事業の name が to_label と一致しなければ停止する。

fh：lock の版の `data/fuhyo/<附表id>.json` に同じ key の事業が無いか、その事業の name を §4 で正規化した値が context と一致しなければ停止する。年度の台帳の to の fh は、同じ key の事業が無いか、その事業の name が to_label と一致しなければ停止する。

hs：lock の版の hino-town-docs `data/struct/hosei-kai.tsv` に同じ id の回が無いか、その回の title が to_label と一致しなければ停止する（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）。

hj：lock の版の `data/struct/hosei-maru.tsv` に同じ kai と key の行が無いか、その行の name を §4 で正規化した値が context と一致しなければ停止する（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）。

gi（議案と回の台帳の from）：照合しない。議案番号と題は gian.json の議案のキーと字そのもので、sid のように位置で決まるキーではないため。sentinel もかけない（§11）。議案が変わったときは、台帳を lock の版で作り直して比べる検査で止まる。candidate の行は、題の字が変われば作り直した行の値が変わるので、§11 の「台帳と lock の版」で止まる。confirmed の行は、議案が無くなるか、題から取った年度・会計・号が変わると、作り直した候補に同じ (from, to, method) の行が無くなるので、§11 の「根拠の消失」で止まる。confirmed の行で、年度・会計・号の変わらない題の字の違いでは止まらない（行の根拠は年度・会計・号の一致で、evidence・context は確定した時点の題のまま残す。§6）（2026-11-09、依頼者の決定。PR #19 の問い4）。

none：to_label が「記載なし」でないか、`<id>` が manifest に無ければ停止する。

plan・lin：to_label と、manifest または `ref/lineage.tsv` の name が一致しなければ停止する。

rejected の行：sp の行に 1・2 と同じ手順をかける。移動先が1件だけ見つかれば、移動の一覧（moved.tsv）に出す（人が from を書き換える。§6 のとおり、移動先に candidate を作らない）。移動先が0件または2件以上の場合は、一覧（rejected_unmatched.tsv）に出すだけで、終了コード1にはしない（rejected は出力に使わないため）。from が sp でない rejected の行は照合しない（bq・node・fh・hs・hj と、to の plan・lin・none のどれも。2026-11-09、PR #18 の問い1）。

停止したときは、人が原本で確認し、from・to を直すか、status を rejected にして note に理由を書く。

一覧のファイルと列は §11 にある。

---

## 6. 状態の変わり方

- 生成：tools が candidate を作る。機械は status を confirmed・rejected にしない。台帳の更新（`tools/update_links.py`）は、候補の生成（`tools/gen_mentions.py`）の結果を同じ処理の中で受け取り（`build/` の候補のファイルは読まない）、次のとおり台帳に合わせる
  - 台帳に無い (from, to, method) の行：candidate として足す
  - 台帳に同じ組の candidate の行がある：11列すべてを新しい値にする（candidate の行は機械が持つ行とする）。note が変わった行は一覧（note_changed.tsv）に出す
  - 台帳に同じ組の confirmed・rejected の行がある：11列すべてを変えない（evidence・context は §5 の照合の土台であり、to_label は確定した時点の名称のため）
  - 台帳の confirmed・rejected の sp の行が §5 で移動となり、移動先の (sid, to, method) が生成の結果にある場合：移動先の組を candidate として足さない（人が from を書き換えたときに、同じ組の行が重ならないようにするため）
  - 付け替えの台帳（links/relink.tsv）の confirmed の行と同じ (from, to) の組が生成の結果にある場合：その組を mention の candidate として足さない（人がすでに付け替えで結び付けているため。§11 の付け替えの重なりにしない）。足さなかった組は件数を表示する
- 確定・却下：人が status を confirmed または rejected に変え、reviewer・date を書く。人が note を書くのはこのときとする（candidate の行の note は再生成で置き換わる）。rejected の行には、note に却下の理由を書く。confirmed と rejected の間の変更も人だけが行い、note に理由を書く
- まとめて確定：人は、同じ性質の candidate の組（例：期の明記がある、同じ to の行）から抜き取った行を1件ずつ判定し、その結果を見て、組の残りをまとめて confirmed にしてよい。抜き取りの数・選び方・まとめて確定する条件は、判定の前に DESIGN.md に書く。まとめて確定した行は、note に「抜き取りでまとめて確定（<組>、抜き取り<N>件・誤り0）」の形で書き、1件ずつ判定した行と区別する
- 計画期間の前の行（§7）：発言がその計画の策定（策定の予定・審議会・パブリックコメント・案など）を指していれば confirmed とする。その時点で計画期間中だった前の版を指していれば、理由を書いて rejected とする（期の番号が無い前の版は、付け替えの対象にしない）
- 付け替え：人は、却下した mention の行の発言が、別の計画（manifest にある plan か、`ref/lineage.tsv` にある lin）を指していると分かるときは、`links/relink.tsv` に method が relink の行を足して、その計画に結び付けてよい。from・evidence・where・context は却下した行と同じにし、to に正しい計画、to_label にその名称（§3）、status に confirmed、reviewer・date に付け替えた人と日を書く。note は「付け替え：<却下した行の to> の却下から。<理由>」の形にする。relink の行は機械が作らず、台帳の更新（tools/update_links.py）でも変えない。付け替えを取り消すときは、行を消さずに status を rejected にして note に理由を書く。期の番号が無い前の版の計画は、系譜表に載せる方法が決まるまで付け替えの対象にしない。附表の台帳（fuhyo）では付け替えを使わない
- 年度の台帳（fuhyo-years）：name の行は、機械が candidate を作り、この節のとおり台帳に合わせる。manual の行は機械が作らず、人が確かめた行だけを書き写しの道具（`tools/apply_decisions.py`）で confirmed として足す。台帳の更新（tools/update_links.py）は manual の行を変えない。manual の行を取り消すときは、行を消さずに status を rejected にして note に理由を書く。年度の台帳では付け替えを使わない
- ○の行と附表の台帳（hosei-fuhyo）：name の行は、機械が candidate を作り、この節のとおり台帳に合わせる。附表に名前の一致する事業の無い○の行は、機械は台帳に行を作らず、一覧（name_unmatched.tsv）に出す。名前が一致しても kind（§3）の決まらない○の行も、機械は台帳に行を作らず、一覧（kind_undecided.tsv）に出す（§7 hosei-fuhyo。2026-11-13、依頼者の決定）。manual の行は機械が作らず、人が確かめた行だけを書き写しの道具（`tools/apply_decisions.py`）で confirmed として足す。台帳の更新（tools/update_links.py）は manual の行を変えない。manual の行を取り消すときは、行を消さずに status を rejected にして note に理由を書く。この台帳では付け替えを使わない（年度の台帳と同じ扱い。2026-11-09、依頼者の決定。PR #19 の問い1）
- 再生成で出なくなった行：candidate は削除し、一覧（removed.tsv）に出す。confirmed と rejected は削除せず、一覧（vanished.tsv）に出す。confirmed のうち再生成で出なくなったものがあれば、ビルドを停止する（別名辞書や系譜表の変更が既存の確定に影響したことを見落とさないため）。ただし、§5 で移動となり、移動先の (sid, to, method) が生成の結果にある confirmed・rejected は、出なくなった行に数えず、移動の一覧（moved.tsv）にだけ出す
- 台帳と lock の版：台帳は、lock の版の入力でこの節のとおり更新した結果と同じでなければならない。台帳を検査する道具（`tools/check_links.py`）は、更新と同じ処理で台帳を作り直していまの台帳と比べ、違えば停止して、更新の道具を先に動かすよう示す（§10）
- 出力に使うのは、confirmed で、かつ §5 の照合が「一致」の行だけとする

---

## 7. 照合方法ごとの規則

mention：

- `ref/aliases.tsv` の全 series の語（正式名・略称）をまとめて、正規化後の本文から最長一致で探す。一致した範囲が重なる場合は長い方を採り、短い方は数えない（例：「文化財保存活用地域計画」の中の「地域計画」は chiiki-nogyo に数えない）
- 文脈で決める略称：ある series の語が、別の series の語の末尾と同じになる場合（例：chiiki-nogyo の「地域計画」は、bunkazai の「文化財保存活用地域計画」や kyojin の「国土強靭化地域計画」の末尾と同じ）、最長一致でその語だけが一致した言及は、語だけでは計画を決めず、次のとおり同じやりとりの中の手がかりで決める
  - 同じやりとり：会議録は、その発言を含む一般質問・質疑のまとまり（hino-council-search の segments のうち kind が ippan・shitsugi のもの）。まとまりに入らない発言は、その発言だけとする。議会だよりは、その問いの欄すべて（title・question_text・answer_title・answers）とする
  - 手がかり：その語を持つ series と、その語を末尾に持つ語の series（例では chiiki-nogyo・bunkazai・kyojin）の、語（正式名・略称）と文脈語（§9）
  - 言及より前にある手がかりのうち、いちばん近いものの series とする。前に無ければ、同じ本文（会議録は1つの発言、議会だよりは1つの欄）の言及より後ろで、いちばん近いものの series とする
  - どちらにも無ければ、台帳に行を作らず、`build/` の「文脈で決まらない」一覧に出す
  - 決まった series について、期の明記、系譜表による期の判別（§8）、期間外を、ほかの言及と同じに扱う。同じ本文で同じ to になる一致は、ほかの言及と同じに1行にまとめる
  - 文脈で決めた行は、note に「文脈で決めた（手がかり：文化財）」の形で、使った手がかりの語を書く
- 除外語（§9）の範囲に含まれる一致は数えない
- 期の明記：一致した語の直前に「第N期」または「第N次」がある場合、または直後に「（第N期）」「（第N次）」がある場合、その N を期とする。直前の場合は、「第N期」「第N次」と語の間に、「の」か「「」のどちらか1つと「日野町」を挟んでもよい（例：「第6次の総合計画」「第3期「子ども・子育て支援事業計画」」「第4期の日野町教育振興基本計画」）。N は算用数字または漢数字で、「期」と「次」のどちらで書かれていても N だけを使う
- 明記された期の行が `ref/lineage.tsv` に無い場合は、台帳に行を作らず、`build/` の「期の行なし」一覧に出す。人が系譜表に行を足してから再生成する（§2 の lin は系譜表にある期だけを指すため）
- 期の明記がない言及は `ref/lineage.tsv` で期を判別する（§8）。複数の期に当たる場合は、それぞれ candidate を作る
- 同じ本文（会議録は1つの発言、議会だよりは1つの欄）に、同じ series の期の明記のある言及と明記の無い言及があり、明記の無い言及が発言日で別の期に当たる場合も、どちらの行も candidate とする（明記の期にそろえない）。発言日で決めた行のうち、to が明記で決まったどの行とも違うものは、note に「同じ本文に期の明記がある（第6次）」の形で、その本文にある期の明記を書く（複数あれば、本文で出た順に「・」でつなぐ。期の行なしになった明記も含める）。明記の無い言及が明記と同じ期を指すか、発言日の期を指すかは本文によって違うため、人が確定する
- 期間外：期の明記がなく、発言日がその series のどの期の計画期間にも入らない場合は、台帳に行を作らず、`build/` の「期間外」一覧に出す。人が系譜表に行を足すか、対象外と判断する（前の版への言及を現行の計画に結び付けないため）。ただし、計画期間が空欄の期がある series は、その期の candidate を作り、note に「期間不明」と書く（§8）
- 計画期間の前：期間外のうち、発言の年度が、その series で初年度が最も早い期の初年度より前の3年以内（初年度−3 ≦ 年度 ＜ 初年度）の言及は、その計画を策定している間の言及の可能性があるため、期間外の一覧に出さず、その期の candidate を作る。note は「計画期間の前（2年前）。2023-09-01 は令和5年度。日野町文化財保存活用地域計画（2025〜2034年度）」の形とし、何年前かは初年度から発言の年度を引いた数とする。文脈で決めた行は、§7 の「文脈で決めた（手がかり：…）。」をその前に付ける。その時点で計画期間中だった前の版（系譜表に無い版）を指す場合もあるため、どちらを指すかは人が確定する（§6）
- 同じ plan への一致：系譜表で同じ plan を持つ複数の series（例：shogai-fukushi と shogai-jifukushi は、どちらも plan が shogai-fukushi7）に同じ発言が一致した場合は、to を `plan:<id>` とする1行にまとめる。evidence と context には本文で先に出た一致を使い、ほかに一致した語は note に書く
- 会議録は、role が議長の発言を対象から除く（設計案の試算と同じ）
- 会議録の目次の項目（sid の真ん中に mokuji を含むもの）は、発言ではないため対象から除く

program：

- 事業名（`items[].name`）を照合の語とする。一般的な語で誤った一致が多い事業は、`ref/aliases.tsv` に別名・除外語を足して対応する（工程8で決める）

fuhyo（附表と計画の事業の対応。DESIGN.md ADR-10）：

- 対象は、lock の files に名指しした附表（`data/fuhyo/<附表id>.json`）のうち、突き合わせる計画を決めた附表（いまは令和8年度の附表だけで、計画は jisshi）の全事業と、その計画の programs の全事業。令和3〜7年度の附表は、実施計画の版を持つ形（DESIGN.md ADR-11）ができるまで対象にしない（ADR-33）。事業名と事業概要は §4 で正規化して比べる。計画の programs に key の無い事業や key の重なる事業があれば止める（§2 のとおり key の無い事業は指さないが、候補から黙って抜けないよう、候補を作る段階で止める）
- 柱：附表の柱の no と、計画の programs ブロックを持つタブを文書の順に1から数えた番号を対応させる。附表の柱に当たる計画の柱に事業が無ければ止める（名前の近い候補が黙って0件にならないように）
- 事業名が同じ計画の事業を候補にする。同じ名前の事業が計画に2つ以上あるときは、事業概要も同じものだけを候補にする。事業概要も同じものが無ければ、同じ名前のすべてを候補にする。柱が違っても候補にし、note に書く
- 事業名も事業概要も同じ計画の事業が無い附表の事業には、none（記載なし）も候補にする
- 事業名が同じ計画の事業が無い附表の事業には、none と、同じ柱の計画の事業のうち、事業名の文字の2つ組（2-gram）の Dice 係数が大きい順に3つまで（0 のものは除く。同じ値は key の文字コード順。§1 の並べ方と同じ）を候補にする
- Dice 係数は、正規化した事業名の隣り合う2文字の組の集まり（同じ組は1つと数える）で、2×共通の組の数÷（両方の組の数の和）とする。どちらかの組が0個なら0とする。note の値は小数第3位を四捨五入して小数第2位まで書き、並べるときは四捨五入する前の値を使う
- note は「事業名が同じ。事業概要も同じ」「事業名が同じ。事業概要は違う」「事業名が近い（Dice 0.67）」「事業名が同じ事業が無い」「事業名と事業概要が同じ事業が無い」の形とし、柱が違うときは「。柱が違う（附表 柱1・計画 柱5）」を後ろに付ける
- 判定は、確認ページで附表の事業を突き合わせの区分に仕分けてから、区分ごとに行う（DESIGN.md §5 工程5）。区分は、一致（事業名も概要も同じ）・一致（柱違い）（事業名も概要も同じで、柱だけ違う）・表記の違い（事業名は同じで、概要に小さな違いがあるだけ）・名称の変更（事業名が近く、同じ事業）・一部（実施計画の事業の一部を切り出した事業）・年度の事業（実施計画に無く、その年度に予算化された事業）・中身の違い（事業名は同じで、別の事業）。仕分けの案は Claude が作り、依頼者が確認ページで区分を移せる。一致と一致（柱違い）は、確認ページの一覧で全件を見たうえで、区分ごとにまとめて確定してよい（§6 の抜き取りによるまとめて確定とは別）。ほかの区分は1件ずつ判定する。附表の各事業は、confirmed の node が1行以上か、confirmed の none が1行のどちらかになる（DESIGN.md §5 工程5 のゲート）
- 一致・一致（柱違い）・表記の違い・名称の変更は、実施計画の事業（node）を確定する。一部・年度の事業・中身の違いは、記載なし（none）を確定し、附表の柱によって総合計画の柱に位置づける（実施計画の事業には結び付けない）
- 確定するときの判定のメモ（判定の一覧の note）は「区分：<区分>」で始める。依頼者が書いた説明があれば、その後ろに「。」でつなぐ（例「区分：一部。地域未来交付金事業（e163）の人員」）。台帳の note は、書き写しの道具が、候補を作った決まりの後ろに「。メモ：」でつないだ形になる（例「事業名が同じ。事業概要も同じ。メモ：区分：一致」）
- 判定の範囲（`--keys`）には、附表の事業ごとに、その事業の candidate の行をすべて入れる。書き写したあとに附表の分類（§11）の誤りが出るなら、台帳に書かずに終了コード1
- 正しい計画の事業が候補に無いときは、区分を一部・年度の事業・中身の違いのどれかにして、記載なし（none）を確定する。候補をすべて却下すると附表の分類（§11）の誤りになるため、記載なしは却下しない

fuhyo-years（附表の事業の年度をまたぐ対応。DESIGN.md ADR-33）：

- 対象は、lock の files に名指しした附表のすべての事業。附表は fiscal_year.year の順に並べる。year が無いか、2つの附表で同じなら止める。附表の key は年度ごとに振られるため、年度の違う同じ key を同じ事業とはみなさない
- 名前の一致（method が name）：前の年度の各事業について、後の年度の附表を近い順に見て、事業名（name。正規化しない）が同じ事業がある最初の年度で、その事業を候補にする。その年度か前の年度に同じ名前の事業が2つ以上あるときは、款（kan）と担当課（dept。並びも同じ）も同じ事業だけを候補にする。候補が1つに決まらないとき（0か2つ以上）は、その事業を名前の一致ではつながず、2つ以上のときは一覧（name_ambiguous.tsv）に出す。それより後の年度は見ない
- 名前の一致の note は「事業名が同じ」とし、款と担当課も比べたときは「事業名が同じ。款と担当課も同じ（同じ年度に同じ名前が複数）」とする。間の年度があるときは「。間の年度（R5〜R6）は附表に無い」を後ろに付ける（年度は附表の fiscal_year.label の令和の年。1年だけのときは「（R5）」）。両年度の事業概要（desc）の Dice 係数（§7 fuhyo と同じ求め方）が 0.3 未満のときは「。概要の内容が大きく変わっている（Dice 0.20）」を後ろに付ける。どちらかの desc が空なら付けない
- 名前の一致の判定：依頼者が、この決まりと候補の一覧を見て確定する（CLAUDE.md 不変の制約11 の (2)）。確定した行の note は、候補の note の後ろに「。メモ：判定：依頼者が名前の一致の規則と一覧（<N>行）を確認して確定」を付けた形になる（§7 fuhyo と同じ書き写しの道具による）。<N> は、書き写した時点で、その判定（同じ date）で確定した name の行の実数とする
- 名前が変わった事業（method が manual）：機械は台帳に行を作らない。名前の一致でつながらなかった、隣り合う年度の事業どうしの組のうち、事業名が違い、事業概要か事業名の Dice 係数が 0 より大きいものを、事業概要の Dice 係数の大きい順（同じ値は事業名の Dice 係数の大きい順、その次は from → to の文字コード順）に一覧（rename_candidates.tsv）に出してよい（§11 の一覧の並べ方の例外）。事業名が同じでつながらなかった組は name_ambiguous.tsv に出る。依頼者が両年度の事業概要（必要なら詳細 details）を比べて同じ事業と判断した組だけを、confirmed として足す。from と to の事業名が同じ組は manual にしない
- manual の行の note は「概要の一致：「<両年度の概要に共通する部分>」」で始め、依頼者の説明があれば「。」でつなぎ、最後に「。判定：依頼者が会話で確認（YYYY-MM-DD）」を付ける。概要の文は原典の表記のまま引く
- 1つの事業は、前の年度の事業とも後の年度の事業とも、それぞれ1つまでしかつながない（分かれる・まとまる事業はつながない）。どちらでもつながらない事業は、つながないまま残す。推測でつながない

gian-yosan（予算の議案と補正予算の回の対応。DESIGN.md ADR-34 の4）：

- 対象は、補正予算の議案（専決処分の承認（地方自治法179条）と報告（180条）の議案を含む）。決算の認定の議案は、決算の回のキー（kd）ができてから足す。当初予算の議案と附表の対応は決めていない（DESIGN.md 判断事項29）
- 候補の規則（method が title）：議案の題から年度・会計・号を取り、回の年度・会計・号と一致する回を候補にする。専決処分の議案は、題のかっこの中（「専決処分について（令和６年度日野町一般会計補正予算（第６号））」の「令和６年度日野町一般会計補正予算（第６号）」）から取る。号はかっこの中に全角の数字で書かれるので、数字は §4 の正規化で半角にそろえてから比べる。題の末尾に余計な字があっても、年度・会計・号が取れれば通す
- 題の年度は「令和N年度」を西暦（N＋2018。元年は1）にして fiscal_year と、号は整数にして gou と、会計の名前は §2 の title と kaikei の組で比べる。議案の題の会計・号に当たる回が lock の版の回の表に無い議案（議案はあるが資料の無い回）は、行を作らず、一覧（build/links/gian-yosan/no_kai.tsv）に出す（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）
- 一覧（no_kai.tsv）に出すのは、題の年度が、lock の版の回の表に行のある年度（fiscal_year）の議案だけとする。回の表に行の無い年度の議案（構造化がまだの年度）と、題から年度・会計・号が取れない議案（平成の年度の題など）は、行も一覧も作らず、件数だけを報告（update.md・check.md）に出す。回の表に行の無い年度の議案は年度ごとに数える。回の表にその年度の行が入れば、その年度の議案は一覧の対象になる（2026-11-09、依頼者の決定。PR #19 の問い3）
- 判定：機械が候補を作り、依頼者が、この規則と候補の一覧を見て確定する（CLAUDE.md 不変の制約11 の (2)。DESIGN.md ADR-33 の3 と同じ）

hosei-fuhyo（補正予算の概要の○の行と附表の事業の対応。DESIGN.md ADR-34 の5）：

- 対象は、補正予算の概要の○の行（hj のうち key の頭が m の行）と、同じ年度の附表の事業（fh）。特別会計・企業会計の主な内容の行（key の頭が t の行）は対象にしない。附表は一般会計の主な事業の表で、特別会計・企業会計の補正と、一般会計からその会計への繰出金の事業（「国民健康保険特別会計繰出金」など）は別のものなので、つながない（2026-11-09、依頼者の決定。PR #19 の問い2）。t の行は、記録の台帳の target では指せる（§2）
- 名前の一致（method が name）：○の行の名前と、同じ年度の附表の事業名が完全に一致する事業を候補にする（正規化は §4）。同じ年度の附表に同じ名前の事業が2つ以上あるときは、○の行に款が無いので name ではつながず、一覧（name_ambiguous.tsv）に出して manual で決める
- 名前が一致しない○の行：機械は台帳に行を作らず、一覧（name_unmatched.tsv。§11）に出す。一覧の kind は、概要の説明に「新規計上」か「新たに」の字があれば新規、無ければ附表に無い（機械が付ける候補。§3）。依頼者が、○の行の説明と附表の事業概要を比べて同じ事業と判断した組だけを、method が manual の行として confirmed で足す（§6。年度の台帳の manual の行と同じ扱い）。from と to の名前が §4 の正規化のあとで同じ組は manual にしない。附表に当たる事業が無いと判断した○の行は、台帳に書かず、つながないまま残す（2026-11-09、依頼者の決定。PR #19 の問い1）
- manual の行の kind は、name の行と同じく○の行の金額の符号と額から付ける（増額・減額・財源更正）。決まらなければ足さない。note は「説明と概要の一致：「<○の行の説明と附表の事業概要に共通する部分>」」で始め、依頼者の説明があれば「。」でつなぎ、最後に「。判定：依頼者が会話で確認（YYYY-MM-DD）」を付ける。説明と概要の文は原典の表記のまま引く（§7 fuhyo-years の manual の行と同じ形）
- 1つの○の行は、附表の1つの事業（fh）にしか確定しない。推測でつながない。同じ事業が年度の中で何度も補正されるため、1つの fh が複数の hj の to になることは許す（§7 fuhyo-years の、同じ fh が to に2行以上無いという決まりは当てない）
- kind（§3）：増額・減額・財源更正は、○の行の金額の符号と額から、新規は説明の字から、機械で候補を付ける。推定で新規にしない
- kind の決まらない名前の一致：名前が一致した○の行で、金額が0で、説明に「財源」の字が無いものは、kind が決まらないので、台帳に行を作らず、一覧（build/links/hosei-fuhyo/kind_undecided.tsv。§11）に出す。新しい kind は作らない。上の manual の行の「決まらなければ足さない」と同じ考えを name の行にも当てる。lock の hino-town-docs を 60cd50b に上げたとき、令和4年度一般会計補正予算（第3号）の1行（hj:r4-ippan-03/m003「社会資本整備総合交付金事業（防災・安全）」0千円。附表 fh:fuhyo-r4/b140 と名前が一致する。説明は「町道小御門十禅師線の歩道新設に伴い、学校施設の物件の移転補償をするため、工事請負費を減額し、補償金を新規計上します。」で、歳出の中の組み替え）が当たった（2026-11-13、依頼者の決定）。台帳にこの○の行の confirmed の name の行があれば、再生成で出なくなるので §6 の根拠の消失で止まる。金額が数でない○の行は、これまでどおり止める
- 判定：name の行は、依頼者が、この規則と候補の一覧を見て確定する（CLAUDE.md 不変の制約11 の (2)）。確定した行の note は、候補の note の後ろに「。メモ：判定：依頼者が名前の一致の規則と一覧（<N>行）を確認して確定」を付けた形になる（§7 fuhyo-years と同じ。確認ページで決めたときは、その後ろに「（確認ページ <名前>）」を付ける）。<N> は、書き写した時点で、その判定（同じ date）で確定した name の行の実数とする。manual の行は、依頼者が会話で確認する（同じく (2)。DESIGN.md ADR-33 の4 と同じ）
- 名前が一致しない○の行は、附表とつながず、「附表に無い」も記録しない。行ごとの補正の事情は概要の説明（`hosei-maru.tsv` の desc）により、提案理由が言う財源は提案理由の記録（§15.11）で記録する（2026-11-09、依頼者の決定。DESIGN.md ADR-35）。上の manual の行の決まりは、いまのまま残す（DESIGN.md 判断事項37。2026-11-09、取りまとめ役の決定）。一覧 name_unmatched.tsv の kind（新規・附表に無い）の候補も残す。manual の行は、人が確かめた組があるときだけ足す

semantic：使う時点で、この節と §3 に規則を追加する。

---

## 8. 系譜表 `ref/lineage.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| series | 計画の系列（下の規則で決める短い名前） | `kodomo` |
| edition | 期（数字）。期の概念がない計画は空 | `3` |
| plan | manifest の id。manifest に無い期は空（キーは `lin:<series>/<edition>`） | `kodomo` |
| name | manifest の name。manifest に無い期は原典の表記。1文書を分けた行は、manifest の name のうちその計画の部分 | `第3期 日野町子ども・子育て支援事業計画` |
| start_fy | 計画期間の初年度（西暦の年度） | `2025` |
| end_fy | 計画期間の最終年度（西暦の年度） | `2029` |
| source | 期間の出典（`manifest`、または原典の文書id＋ページ） | `manifest` |
| note | 延長・改定・中間見直しなどの注記 | |

- 載せる行：manifest の43本は全件載せる。manifest に無い期は、原典に名称が書かれているもの（現行の計画の本文に前の期として書かれているものなど）だけを載せ、source にその箇所を書く
- series：manifest の id から、末尾の期を表す数字を除いたもの（例：kyoiku3・kyoiku4 → kyoiku、sogo6 → sogo、kaigo9 → kaigo。kodomo はそのまま）。同じ系列の計画は同じ series にまとめる。数字を除くと別の系列と同じ名前になる場合は、人が決めて note に書く
- edition：その計画自体の名称に付いた「第N期」「第N次」の N（算用数字で書く）。名称に無い場合は空。上位の計画の期は edition にしない（例：jisshi「第6次総合計画 実施計画」の6は総合計画の期なので、jisshi の edition は空）
- 1つの文書に複数の計画が入っている場合は、計画ごとに行を分け、plan 列には同じ manifest の id を書く（例：shogai-fukushi7「第7期 障がい福祉計画・第3期 障がい児福祉計画」は、edition 7 の行と edition 3 の行の2行）。分けた行の series は人が決め、note に理由を書く
- source の書き方：`manifest`（manifest の start・end）、`plan:<id>`（`data/plans/<id>.json` の meta.period）、`<id>/<file> p.N`（shiga-hino-plans の `data/sources_index.tsv` の id と file、原典のページ）、または `<id>/page:<掲載ページのID>`（原典の台帳（sources_index.tsv）で file が空欄の、町の掲載ページ（HTML）の行を出典にする場合。`<id>` は台帳の id、ID は掲載ページの URL の番号（例：`senryaku2/page:8594`））。p.N は PDF ファイルの中のページ番号（印刷されたページ番号ではない）
- 年度は4月1日から翌年3月31日まで。令和N年度＝西暦2018＋N年度、平成N年度＝西暦1988＋N年度
- 発言日：会議録は sid の日付。sid に日付が無い場合は `meetings.json` の会議の日付（各会議の `date` 項目。hino-council-search #22 で足された。`dateFrom` が `pdf` の会議は、`date` が日付のある PDF のうち最も早い日と一致することを、`dateFrom` が `name` の会議は、日付のある PDF が無いことを確認してから使う。合わなければ停止する）。議会だよりは対応する会議（`minutes_links.json` の meeting_id）の日付。対応する会議が無い号は人が確定する
- 期間を確認できない計画は start_fy・end_fy を空にする。その計画への期の明記がない言及は、candidate を作り、note に「期間不明」と書く

---

## 9. 別名辞書 `ref/aliases.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| series | 系譜表の series | `chiiki-nogyo` |
| term | 照合の語（正規化後） | `地域計画` |
| kind | 正式名・略称・除外・文脈語 | `略称` |
| note | 根拠・注記 | |

- 除外：日野町のどの計画の語でもない語（県や国の計画名、系譜表に無い計画の名前、計画名を含む会議や組織の名前など）で、その範囲を一致から外すための語。series 列には、その語の中で誤って一致する計画の series を書く（例：series が kyoiku、term が「滋賀県教育振興基本計画」、kind が除外）
- 文脈語：§7 の「文脈で決める略称」で、どの計画の話かの手がかりにする語（例：series が chiiki-nogyo、term が「農地」、kind が文脈語）。照合の語には使わない（文脈語だけでは言及にしない）
- 日野町の計画名どうしの重なり（「文化財保存活用地域計画」の中の「地域計画」など）は、§7 の最長一致で処理するため、除外には登録しない。最長一致で決まらない短い語（ほかの計画名の末尾と同じ語）は、§7 の「文脈で決める略称」で決める
- kanbatsu と chiiki-nogyo はダッシュボードを作らない計画だが、言及の照合と除外のために辞書に載せる

---

## 10. 入力の固定 `inputs.lock.json`

```json
{
  "council-dashboard": {
    "sha": "<40桁のコミットSHA>",
    "files": ["docs/data/questions.json", "data/minutes_links.json"]
  },
  "hino-council-search": {
    "sha": "<40桁のコミットSHA>",
    "files": ["public/data/index-manifest.json", "public/data/index/*.json", "public/data/proceedings.json", "public/data/meetings.json", "public/data/gian.json"]
  },
  "shiga-hino-plans": {
    "sha": "<40桁のコミットSHA>",
    "files": ["data/manifest.json", "data/plans/*.json", "data/sources_index.tsv", "data/fuhyo/fuhyo-r3.json", "data/fuhyo/fuhyo-r4.json", "data/fuhyo/fuhyo-r5.json", "data/fuhyo/fuhyo-r6.json", "data/fuhyo/fuhyo-r7.json", "data/fuhyo/fuhyo-r8.json", "data/text/*/*.txt", "data/text_raw/*/*.txt"]
  },
  "hino-town-docs": {
    "sha": "<40桁のコミットSHA>",
    "files": ["data/sources.tsv", "data/text/*.txt", "data/text_raw/*.txt", "data/ocr/*.txt", "data/struct/hosei-kai.tsv", "data/struct/hosei-shiryo.tsv", "data/struct/hosei-kan.tsv", "data/struct/hosei-maru.tsv", "data/struct/hosei-jiko.tsv", "data/struct/audit/hosei-*.tsv"]
  }
}
```

- ビルドは、ここに書いた SHA の、ここに書いたファイルだけを読む
- `public/data/gian.json`（会議ごとの議案と結果）は、経緯の検証やテーマの議案の候補に使う（DESIGN.md §5）。いまの台帳の候補と照合には使わない
- hino-town-docs（町の公開資料。DESIGN.md ADR-14）は、テーマのノートのデータ（§13）の語の一致・資料の一覧、記録の台帳（§15）の引用の照合に使う。リンク台帳の候補と照合には使わない。data/text/ は原典の文字、data/ocr/ は OCR の下書きで、§13 と §15.1 の決まりで使い分ける
- 附表は年度ごとのファイルを名指しする（`data/fuhyo/*.json` とは書かない。見本の `_fuhyotest.json` を読まないため）。名指しした附表はすべて年度の台帳（§7 fuhyo-years）の対象になり、実施計画との突き合わせ（§7 fuhyo）の対象は、そのうち突き合わせる計画を決めた附表だけとする
- hino-town-docs の構造化の層は、補正予算の5つの表と、補正予算の検収の台帳（年度ごとの `audit/hosei-<年度>.tsv`）を読む（DESIGN.md ADR-34 の3）。決算・財政指標の表（`kessan-*`・`zaisei-*`）と会計の額（`hosei-kaikei.tsv`）は、このリポジトリが指さないので読まない（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）
- 構造化の層の表は全部の行を読む。キーが無い行と、検収の済んでいない行を分けて示すため。target に書いてよいキーと、数字の出典に使ってよい行は、検収の済んだ行（§2）だけとする
- lock の hino-town-docs を上げるときは、記録の台帳の target にある hs・hj・hk・hz のキーごとに、前の版と新しい版の検収の台帳の key を比べる。key の変わった行、無くなった行、検収が済まなくなった行の件数をコミットメッセージに書き、一覧（build/records/target_changed.tsv）に出す
- lock の更新は1コミットにまとめ、追加・変更・削除された質問と発言の件数をコミットメッセージに書く

---

## 11. 実装に必要な検査

| 検査 | 内容 |
| --- | --- |
| 台帳の形 | §1 と §3 に合う（列名と列の順、UTF-8・BOMなし・LF、セルにタブ・改行が無い、行が from → to → method の文字コード順）。合わない台帳は、更新でも検査でも停止し、並べ直さない |
| キーの形式 | 全行の from・to が §2 の形式に合う。from は bq・sp・fh・gi・hj、to は plan・lin・node・none・fh・hs。mention と relink の台帳は、from が bq・sp、to が plan・lin だけ。fuhyo の台帳は、from が fh、to が node・none だけ。年度の台帳（fuhyo-years）は、from も to も fh だけ。議案と回の台帳（gian-yosan）は、from が gi、to が hs だけ。○の行と附表の台帳（hosei-fuhyo）は、from が hj の○の行（key の頭が m）、to が fh だけ（DESIGN.md ADR-34 の4・5。2026-11-09、依頼者の決定。PR #19 の問い1・2） |
| 行の同一性 | (from, to, method) の重複が0件 |
| 状態 | status が3つの値のいずれか。confirmed・rejected は reviewer と date（YYYY-MM-DD）がある。candidate は reviewer と date が空。rejected は note が空でない |
| 欄の値 | where が、bq は title・question_text・answer_title・answers、sp は text、fh・hj は name、gi は title のいずれか。evidence・context が §4 の正規化を通した値で、context に evidence が含まれる。fh の行は evidence と context が同じ |
| 位置依存キーの照合 | §5 の一致・移動・停止の件数を表示する。停止が1件以上なら終了コード1。rejected の行で移動先が見つからないものは件数を表示し、終了コードは変えない |
| 根拠の消失 | §6 の「再生成で出なくなった confirmed」が1件以上なら終了コード1 |
| 台帳と lock の版 | §6 のとおり lock の版で作り直した台帳と、いまの台帳が同じ。違えば終了コード1 |
| sentinel | 台帳を検査するたびに、§5 の照合の対象の全行（confirmed と candidate）で、context の真ん中（文字数を2で割り、切り捨てた位置）の1文字を「〓」（context に「〓」が含まれるときは「※」）に替えて §5 の手順をかけ、移動か停止になることを確認する。一致になる行が1件でもあれば終了コード1。台帳に検査用の行は置かない。from が gi の行（議案と回の台帳）は、§5 で from を照合しないので、sentinel をかけない（§5 gi。2026-11-09、依頼者の決定。PR #19 の問い4） |
| 付け替えの元 | relink の各行について、from・evidence・context が同じで status が rejected の mention の行があり、その行の to と relink の行の to が違う。無ければ終了コード1。relink の行の status は confirmed か rejected で、candidate は置かない |
| 付け替えの重なり | relink の confirmed の行と同じ (from, to) を持つ mention の行が candidate か confirmed なら、一覧（relink_conflict.tsv）に出して終了コード1。人が、どちらかを却下するか、付け替えを取り消す |
| 方法の制限 | 台帳に crosswalk の行が無い。各行の method が台帳のファイル名（`links/<method>.tsv`）と同じ。ただし年度の台帳（`links/fuhyo-years.tsv`）と○の行と附表の台帳（`links/hosei-fuhyo.tsv`）は、method が name か manual、議案と回の台帳（`links/gian-yosan.tsv`）は、method が title（DESIGN.md ADR-34 の4・5） |
| 予約したキー | リンク台帳・記録の台帳・テーマの定義のどの欄にも、§2 で予約したキー（bk・kk・kd・sk）が無い。1件でもあれば、件数と該当の行を表示して終了コード1（DESIGN.md ADR-34 の8） |
| 書かない資料 | 記録の台帳の資料を書く欄（source・sources・upper_ref・lower_ref）と、テーマの定義の value・source に、§2 で書かないとした資料（定例記者会見の掲載ページ。`doc:kaiken-<日の8桁>-page` と、そのページのキー）が無い。id の形で見る。1件でもあれば、該当の行を表示して終了コード1（2026-11-09） |
| 判定の範囲 | 人の判定の一覧を台帳に書き写すとき（`tools/apply_decisions.py`）、人が判定した範囲（`--keys` で渡す (from, to, method) の一覧。§1 の形で、列は from・to・method）と、判定の一覧の (from, to, method) の集まりが同じ。範囲の外の行、範囲にあって判定の無い行、範囲の一覧の中の重複が1件でもあれば、どちらの台帳にも書かずに終了コード1。書き写す前に、to と status ごとの件数を表示する。fuhyo の台帳では、to の種類（node・none）と status ごとに表示する。年度の台帳と○の行と附表の台帳では、method（name・manual）と status ごとに表示する。議案と回の台帳では、status ごとに表示する。年度の台帳と○の行と附表の台帳の manual の行は、台帳に同じ組の行が無いときに足す（§6）。提案理由の記録（`records/teian.tsv`。§15.11）に書き写すときは、範囲と判定の一覧の行のキーを (maru, sid, quote) とし、件数は status ごとに表示する（DESIGN.md ADR-35）。過程の記録（`records/katei.tsv`。§15.5）に書き写すときは、範囲と判定の一覧の行のキーを (theme, step) とし、件数は theme と status ごとに表示する（2026-11-10）。問いと事項の対応（`records/taio.tsv`。§15.12）に書き写すときは（`--ledger taio`）、範囲と判定の一覧の行のキーを (question, point) とし、件数は status ごとに表示する（DESIGN.md ADR-39）（CLAUDE.md 不変の制約11） |
| テーマの定義 | `ref/themes.tsv` が §1 と §12 の形に合う（列名と列の順、行が theme → kind → value の文字コード順、(theme, kind, value) の重複が0件）。theme ごとに 名前 が1行だけある。kind が §12 の18のどれか。value が kind ごとの形に合い、lock の版の入力にある（系列は系譜表の series、施策と事業は計画の programs の key、議案は gian.json の議案、問いは proceedings.json の一般質問の問い、報告は proceedings.json の委員長の報告（kind が report）の区切りの最初の発言、資料は hino-town-docs の data/sources.tsv の id、施設は ref/shisetsu.tsv の key、地区は ref/chiku.tsv の key、組織は ref/soshiki.tsv の key、枠は `waku:<枠組みの id>` の形で ref/waku.tsv にある枠組み（DESIGN.md ADR-37）、体系は `tk:<体系の id>` の形で ref/taikei.tsv の n が0の行にある体系（DESIGN.md ADR-38））。1つのテーマに kind 体系の行は1行まで。問いの行の source に書いた議員の名前（§2 の mb のそろえ方で）が、審議の記録のその問いの member と同じ。資料の行の value が doc:<id> の形（ページ無し）。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1。views が、§2 の見方のキーを「,」で区切ったもので、テーマの id は書かない（常に含む）。node キーは計画の事業にあり、plan キーは系譜表にあり、fa キーは施設の参照表に、dist キーは地区の参照表に、org キーは組織の参照表に、waku キーは枠組みの参照表に要素（n が1以上の行）としてあり、tk キーは分類の体系の参照表に要素（n が1以上の行）としてある。同じテーマに、views の waku キーの枠組みを value に持つ kind 枠の行がある（DESIGN.md ADR-37）。同じテーマに、views の tk キーの体系を value に持つ kind 体系の行がある（DESIGN.md ADR-38）。kind 事柄・記載・施設・施策の行だけが views を持てる。同じテーマで、1つの事業を views に持つ kind 施策の行は1行まで（§13.3 の programs の policy が1つに決まるため） |
| 枠組みの参照表 | `ref/waku.tsv` が §1 と §12.3 の形に合う（列名と列の順、行が waku → n（数の順）、(waku, n) の重複が0件、waku が英小文字・数字・ハイフン、n が0からの整数）。枠組みごとに n が0の行がちょうど1つあり、n が1以上の行の番号が1からの続いた番号。name が空でない。source が、§2 の doc か pt のページのキーで lock の版の入力にあるか、法令の条項（§12.3）である。source が doc か pt のページのキーの行は、name を「 → 」で分けた各部分が、§4 の正規化のあとで source のページの原典の文字（data/text か data/text_raw）にある（要素の名前は出典の語のまま。DESIGN.md ADR-37 の4）。source が法令の条項の行は、その法令の名前が資料の種類の参照表の source にあり、同じ枠組みの n が0の行の source も法令の条項である。source が空の行は、n が1以上で、同じ枠組みの n が0の行の source が法令の条項であるものだけ（条文に定めの無い要素。§12.3）。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1。ファイルが無ければ0行として扱う |
| 分類の体系の参照表 | `ref/taikei.tsv` が §1 と §12.5 の形に合う（列名と列の順、行が taikei → n（数の順）、(taikei, n) の重複が0件、taikei が英小文字・数字・ハイフン、n が0からの整数）。体系ごとに n が0の行がちょうど1つあり、n が1以上の行の番号が1からの続いた番号。n が0の行の oya と waku は空。oya が空か、同じ体系の n が1以上の要素の番号で、その要素の番号より小さい（親を先に書く）。name が空でない。source が §2 の doc か pt のページのキーで lock の版の入力にあり、name が §4 の正規化のあとで source のページの原典の文字（data/text か data/text_raw）にある（要素の名前は原典の見出しの字のまま。§12.5）。waku が空か、枠組みの参照表にある枠組みの id。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1。ファイルが無ければ0行として扱う |
| 資料の種類の参照表 | `ref/shiryo.tsv` が §1 と §12.4 の形に合う（列名と列の順、行が shurui の文字コード順、shurui の重複が0件）。shurui・match・tsukuru・konkyo・source が空でない。match の各要素が §12.4 の形で、lock の版の hino-town-docs の data/sources.tsv の id に1つ以上当たる。1つの id が2つ以上の行に当たらない。waku が空か、枠組みの参照表にある要素（n が1以上の行）の見方のキー `waku:<枠組みの id>/<n>` である。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1。ファイルが無ければ0行として扱う |
| 施設の参照表 | `ref/shisetsu.tsv` が §1 と §15.8 の形に合う（列名と列の順、行が key の文字コード順、key の重複が0件、key が §2 の fa の形）。district が空か、地区の参照表の name のどれか。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1 |
| 地区・組織の参照表 | `ref/chiku.tsv`・`ref/soshiki.tsv` が §1 と §12.1 の形に合う（列名と列の順、行が key の文字コード順、key の重複が0件、key が §2 の dist・org の形）。reviewer と date がある。合わなければ、テーマのノートのデータを作らずに終了コード1 |
| 附表の分類 | fuhyo の台帳で、附表の全事業が from に1行以上ある。同じ from に confirmed の none と confirmed の node が両方あれば終了コード1。candidate の無い from で confirmed が1行も無ければ（候補をすべて却下した）終了コード1。confirmed の行の note に §7 fuhyo の区分（「メモ：区分：<区分>」）が無いか、node の行の区分が一致・一致（柱違い）・表記の違い・名称の変更のどれでもないか、none の行の区分が一部・年度の事業・中身の違いのどれでもなければ終了コード1。confirmed の node か none で分類された事業の数と、まだ candidate のある事業の数を表示する（DESIGN.md §5 工程5 のゲート）。誤りは、台帳の更新（`tools/update_links.py --ledger fuhyo`。台帳を書かない）でも検査（`tools/check_links.py`）でも止め、誤りの事業を表示する |
| 年度の対応 | 年度の台帳で、confirmed と candidate の行について、from の附表の年度が to の附表の年度より前。同じ fh が from に2行以上、または to に2行以上無い（§7 fuhyo-years）。name の行は from と to の事業名が同じで、manual の行は違う。manual の行の status は confirmed か rejected で、candidate は置かない。name の行の note の間の年度が、lock の附表の年度と合う。confirmed の name の行の note に「判定：」がある。note に「名前の一致の規則と一覧（<N>行）」のある confirmed の name の行を、date と N の組ごとに数え、その数が N と同じ。confirmed の manual の行の note が「概要の一致：「」で始まり、「判定：」がある。誤りは、台帳の更新（`tools/update_links.py --ledger fuhyo-years`。台帳を書かない）でも検査（`tools/check_links.py`）でも止め、件数と該当の行を表示して終了コード1。年度の組ごとに、つないだ数・前の年度だけの事業の数・後の年度だけの事業の数を表示する |
| ○の行と附表の対応 | ○の行と附表の台帳（hosei-fuhyo）で、confirmed と candidate の行について、同じ hj が from に2行以上無い。from の hj の回の年度（`hosei-kai.tsv` の fiscal_year）と、to の fh の附表の年度（fiscal_year.year）が同じ。name の行は、to_label を §4 で正規化した値が context と同じで、manual の行は違う。kind が増額・減額・財源更正を「,」で並べたもの（新規・附表に無いは台帳に付けない。§3）。同じ fh が to に2行以上あることは許し、年度の対応の「同じ fh が to に2行以上無い」の検査は当てない（§7 hosei-fuhyo。DESIGN.md ADR-34 の5）。manual の行の status は confirmed か rejected で、candidate は置かない。confirmed の name の行の note に「判定：」がある。note に「名前の一致の規則と一覧（<N>行）」のある confirmed の name の行を、date と N の組ごとに数え、その数が N と同じ。confirmed の manual の行の note が「説明と概要の一致：「」で始まり、「判定：」がある（2026-11-09、依頼者の決定。PR #19 の問い1・2）。confirmed の行の from の hj と、議案と回の台帳の confirmed の行の to の hs が、検収の済んだ行（§2）でなければ終了コード1（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12） |
| 記録の台帳 | `records/` の10の台帳が §1 と §15 の形に合う。行の同一性（§15 の各台帳）の重複が0件。status・種類などの値が §15 の決まりのどれか。引用（quote）が、§15.1 のとおり資料の本文にある。参照（answers・yaritori・upper_ref・lower_ref・sources など）が、指す先の行や資料にある。やりとりの記録と質疑の記録で、n が1からの整数で、round が「最初の問い」か「再質問」と1からの整数を続けたもので、答えの行の n が answers の指す問いの行の n と同じ。round が turns から求めた値と違う行は、件数を表示して一覧（build/records/round_diff.tsv）に出すが、終了コードは変えない（round は人が決め、turns から求めた値は候補のため。§15.2）。事柄の記録の point が、その行のテーマの kind 事柄の値のどれか。事柄の記録の value が、空か、§4 の正規化のあとで引用（quote）の中にある。やりとりの記録と質疑の記録と審査報告の記録の point が、空か、その問いかそのまとまりかその報告を持つテーマの kind 事柄か記載の値のどれか。審査報告の記録の question が §2 の rp の形で、審議の記録の報告の区切り（kind が report）の最初の発言にあり、どれかのテーマの kind 報告の値にある。sid が §2 の sp の形で、その報告の区切りの発言である。bill が §2 の gi の形で gian.json にある。answers が同じ報告の問いの行を指す。origin が空。speaker が空の答えの行は note に「報告に答えた人の字が無い」がある（§15.10）。構造にしていない記載の about が、空か、そのテーマの kind 事柄か記載の値のどれか。構造にしていない記載の kind が、事実・見通し・評価・要望・空のどれか（§15.6。DESIGN.md ADR-36・ADR-37）。事柄の記録と構造にしていない記載の suji（項目の番号）が、空か1からの整数で、空でない行の資料（source）が doc のページのキー。資料の種類の参照表（§12.4）に当たる資料（監査委員の資料）の candidate の行は suji が空でない。confirmed の行で、資料の種類の参照表に当たる資料の行の suji が空のものは、止めずに一覧（build/records/suji_missing.tsv）に出す（DESIGN.md ADR-37 の2）。同じテーマ・同じ point の事柄の記録の行で、program が同じ（空を除く）。つながりの記録の upper・lower が、そのテーマの kind 記載の値のどれか。施設の記録の facility が ref/shisetsu.tsv にあり、aspect が §15.8 の4つのどれか。やりとりの記録の bq が §2 の bq の形で、議会だよりにある。記録しない文の question・n が、やりとりの記録か質疑の記録にある問い（question が rp のときは、審査報告の記録にある報告で、n は空）で、sid がその問いかその報告の発言で、quote がその発言の本文にある（§15.9）。合わなければ、テーマのノートのデータを作らずに終了コード1。引用が本文に無い行は、一覧（build/records/quote_mismatch.tsv）に出す。kotogara・tsunagari・kisai に theme の列が無く、kotogara に program の列が無い（§15.3・§15.4・§15.6）。kotogara の point と kisai の about がテーマの定義の kind 事柄・記載の値のどれかにある（テーマは問わない）。kisai の同じ title が違う about を持たない。note の頭が §15.1 の「下書き：」の形で、confirmed の行は note に「判定：」の出どころがある |
| 提案理由の記録 | 提案理由の記録（§15.11）の各行で、maru が §2 の hj の○の行（key の頭が m）のキー1つで、lock の版の構造化の層にあり、その回の会計が一般会計（kaikei が ippan）。bill が §2 の gi の形で gian.json にあり、議案と回の台帳（`links/gian-yosan.tsv`）の confirmed の行で maru の回（hs）に対応する。sid が §2 の sp の形で lock の版の索引にあり、その発言の役職が議員（「N番」の形。テーマのノートのデータの役職の区分と同じ）でない。quote を「…」（U+2026）で分けた各部分が、sid の発言の本文の1つの文の中に、この順で、重ならずにある（§4 の正規化のあと。§15.11 の当て方）。頭と終わりの「…」のほかに空の部分が無く、部分は §4 の正規化のあとで2字以上。「…」の前後の部分が本文で続いていない（当てた位置の間に字がある）。当てはまる文がちょうど1つ（2つ以上なら、当て方が1つに決まらないので誤り。§15.11）。ほかの台帳の引用には「…」を使わず、§15.1 の照合のままとする。同じ maru の行は2つ以上あってよい（§15.11）。confirmed の行の maru が検収の済んだ行（§2）で、note に「判定：」がある。合わなければ終了コード1（引用が本文に無い candidate の行は、§15.1 と同じく quote_mismatch.tsv に出すだけ）。sid が、審議の記録の提案の区切り（kind が proposal）のうち bills に bill の議案番号を持つ区切りに入っていない行は、○の行の概要の説明（`hosei-maru.tsv` の desc）を並べて一覧（teian_segment.tsv）に出すだけで、終了コードは変えない（入力の区切りに抜けがあるため。hino-council-search Issue #45）（DESIGN.md ADR-35） |
| 対象の形 | やりとりの記録・質疑の記録・審査報告の記録（§15.2・§15.7・§15.10）の target が、空か、§2 の fh・hs・hj・hk・hz の形のキーを「,」で区切ったもので、同じ行に同じキーが2つ無い。target_text が、空か、「種類:字」を「;」で区切ったもので、種類が名・款・頁・額・源のどれか。検査は区切りの字（半角の「;」と、種類の後ろの半角の「:」）だけを見る（字の中の半角の「;」「:」は §15.2 により全角で書かれているので、「;」で分けた各部分に半角の「:」は1つだけある）。target が空でない行は target_text も空でない。合わなければ、件数と該当の行を表示して終了コード1（DESIGN.md ADR-34 の1・2。2026-11-09、依頼者の決定。ADR-34 の12） |
| 対象の照合 | target のキーごとに次を確かめる。(1) fh は lock の版の附表に同じ key の事業がある。hs は `hosei-kai.tsv` に同じ id の回がある。hj・hk・hz は `hosei-maru.tsv`・`hosei-kan.tsv`・`hosei-jiko.tsv` に同じ kai と key の行がある。(2) hs・hj・hk・hz が検収の済んだ行（§2）である。(3) target_text の字（「種類:」の後ろ）が、その行の sid の発言の本文に §4 の正規化のあとである。(4) 同じ行の target に、hj と、その hj から○の行と附表の台帳の confirmed の行で引ける fh が両方ある、ということが無い。(1)・(3)・(4) に合わない行と、(2) に合わない confirmed の行があれば、件数と該当の行を表示して終了コード1。(2) に合わない candidate の行は、一覧（target_unchecked.tsv）に出すだけで、終了コードは変えない（§15.1）（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12） |
| 対象と議案・名前 | 次の2つを一覧に出す。終了コードは変えない。人が見て、行を直すか note に書く。(a) 質疑の記録と審査報告の記録で、target の hs・hj・hk・hz の回が、その行の bills（審査報告の記録は bill）から議案と回の台帳の confirmed の行で引いた回のどれでもない行（target_bill.tsv。前の号の行やほかの会計の回を聞く発言があるため）。(b) hj・hz の行の name、hk の行の kan_no か name（どれも §4 の正規化のあと）が、target_text の名・款の字のどれにも当たらない行（target_name.tsv）（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12） |
| 問いと事項の対応 | 上の「記録の台帳」の10の台帳とは別に、この行の検査を掛ける。`records/taio.tsv`（§15.12。DESIGN.md ADR-39）が §1 と §15.12 の形に合う（列名と列の順、UTF-8・BOMなし・LF、セルにタブ・改行が無い、行が question → point の文字コード順、(question, point) の重複が0件）。status が3つの値のいずれかで、confirmed・rejected は reviewer と date（YYYY-MM-DD）があり、candidate は reviewer と date が空、rejected は note が空でない。question が §2 の iq・sq・rp の形で、どれかのテーマの定義の値にある（iq は kind 問い、sq は kind 質疑、rp は kind 報告）。point が、question を kind 問い・質疑・報告に持つテーマの kind 事柄か記載の値のどれか。hani が空でなく、§15.12 の形に合う（`sp:<sid>/<段落>` か `sp:<sid>/<始め>-<終わり>` を「,」で区切ったもの。始め＜終わり。発言の順に並び、同じ発言の中は段落の順。同じ発言の続いた段落は1つの範囲にまとめてある。同じ段落が2回出ない）。hani の発言が lock の版の索引にあり、question の区切り（審議の記録 proceedings.json の区切り。iq は kind が ippan の区切りのうち question の発言を含むもの、sq は kind が shitsugi の区切り、rp は kind が report の区切りで、どちらも from が question の発言のもの）の from から to までの発言である。段落の番号が、その発言の段落の数（§2 の数え方）の中にある。bills は、iq の行では空、sq・rp の行では空でなく、§2 の gi の形のキーを「,」で区切ったもので、同じキーが2つ無く、どのキーも gian.json にあり、議案番号が question の区切りの bills にある（sq は gi の会議の id も区切りの会議と同じ。rp は、議案の会議と報告の会議が違うことがあるので、会議の id を比べない。区切りの bills が空の rp の行は、止めずに件数を表示する。§15.10 の bill と同じ扱い）。bq は、空か、iq の行で §2 の bq の形で議会だよりにあり、bq の議員が question の議員と同じ。note は、まとめ直した行（§15.12）は「まとめ直し：」で始まり、ほかの行は §15.1 の「下書き：」の形で始まり、confirmed の行は「判定：」がある。合わなければ、件数と該当の行を表示し、テーマのノートのデータを作らずに終了コード1（テーマのノートのデータを止める所は N4 で入れる）。台帳が無ければ0行として扱う。対応の無い問いの一覧：テーマごとに、テーマの定義の kind 問い・質疑・報告の値のうち、それを question に持つ行（rejected を除く）が1つも無いものを、件数を表示して一覧（build/records/taio_missing.tsv）に出す。終了コードは変えない（DESIGN.md ADR-39 の2・3） |
| 発言の取りこぼし | やりとりの記録の問い（question と n の組）ごとに、行のある発言のうち審議の記録の turns の順で最初のものから最後のものまでを見る。最後の行の発言が議員の発言でなければ、そのあとの議員の最初の発言（次の問いの頭。締めくくりの要望や意見が入る）も見る。質疑の記録は、まとまりの全部の発言を見て、テーマの語（§12 の kind 語）を含む文だけを残す。審査報告の記録も、報告の区切りの全部の発言を見て、テーマの語を含む文だけを残す（報告は1つの発言が長く、全文を見ると記録しない文の台帳に報告の大半が写り、不変の制約9 に触れるため。DESIGN.md ADR-34 の7）。見る発言の本文を §4 の正規化にかけ、「。」「？」「！」（正規化のあとの「?」「!」を含む）のあとで文に分ける。同じ発言を引いた行の引用と1字も重ならず、記録しない文の台帳（§15.9）にも無い文を、件数を表示して一覧（build/records/torikoboshi.tsv）に出す。終了コードは変えない。人が、行を足すか、記録しない文の台帳に理由を書く（DESIGN.md ADR-24）。問いと事項の対応（§15.12）には、この検査を掛けない。代わりに、上の「問いと事項の対応」の対応の無い問いの一覧を出す（DESIGN.md ADR-39 の2） |
| 引用の前後 | 記録の台帳の引用のうち、§4 の正規化のあとの頭が指示語（その・この・これ・それ・あの・こうした・そうした・こういった・そういった・上記・前述・同様・先ほど・さきほど・今申し上げ・以上）で始まるもの（つなぎの言葉と時の語「それと」「それから」「それぞれ」「それでは」「これまで」「これから」「このあと」で始まるものは数えない）と、引用の終わりが本文の文の終わり（「。」「？」「！」の直前か、本文の終わり。§4 の正規化のあとの「?」「!」を含む）でないものを、件数を表示して一覧（build/records/quote_context.tsv）に出す。終了コードは変えない。審査報告の記録の引用は文の途中で切ってよい（§15.10）ので、一覧には出すが止めない。指す先や文の続きを引用に入れるか、行を分けるか、note に書くかは、人がそのつど決める（§15.1）。提案理由の記録の引用（§15.11）は「…」で分けた部分で見る。終わりが「…」でなく、最後の部分が本文の文の終わりで終わらない行を「文の途中で終わる」、頭が「…」でなく、最初の部分が本文の文の頭（本文の始まりか、「。」「？」「！」の直後）から始まらない行を「文の途中から始まる」として出す（「文の途中から始まる」は提案理由の記録にだけ当てる。DESIGN.md ADR-35） |
| 届き先 | 確定した事柄・記載の行（kotogara・kisai・tsunagari）のうち、views の無い点の行の数と一覧（signal_todoku.tsv）。やりとりの記録と質疑の記録で、問いごとに点が空の行の割合（signal_point.tsv）。テーマごとに、確定した記録の行のうち、テーマの定義の kind 名前の行の note に書いた中心の見方に出る行の割合（signal_chushin.tsv）。どれも一覧と件数を出すだけで、終了コードは変えない。止める値は、幼保と介護で測ってから決める（DESIGN.md ADR-31 の4） |
| 形の点検 | check.md の節「形の点検」に、毎回同じ道具で次の数を出す（点検の報告 tenken-2026-11-14.md の E.2。終了コードは変えない）。(1) 台帳ごとに、列ごとの空の行の数と率（共通の列 status・reviewer・date・note を除き、空の行が1以上の列だけ）。(2) 値の決まった列（side・stage・問いと答えの kind・bulletin・事柄と施設の kind・記載の kind・link・aspect）で、tools/records.py の定数にあって0行の値。(3) 同じ資料・同じ引用で点が違う行の組（事柄の記録の point、構造にしていない記載の about。rejected を除く）。(4) target が引用に無い行（事柄の記録・構造にしていない記載・施設の記録で、target が空でなく、§4 の正規化のあとで引用に無い。rejected を除く）。(3)・(4) の行は一覧（build/records/katachi.tsv）に出す |

テーマの定義・枠組みの参照表・分類の体系の参照表・資料の種類の参照表・施設の参照表・記録の台帳・書かない資料・提案理由の記録・対象の形・対象の照合・「対象と議案・名前」・発言の取りこぼし・引用の前後は、`tools/check_records.py` で確かめる。報告と一覧は `build/records/` に出す（check.md・round_diff.tsv・quote_mismatch.tsv・target_unchecked.tsv・target_bill.tsv・target_name.tsv・torikoboshi.tsv・quote_context.tsv・teian_segment.tsv・suji_missing.tsv・katachi.tsv）。記録しない文の台帳（§15.9）が無ければ、0行として扱う。ほかの検査は、リンク台帳の道具（`tools/update_links.py`・`tools/check_links.py`）で行う。問いと事項の対応（§15.12）も `tools/check_records.py` で確かめ、一覧 taio_missing.tsv を `build/records/` に出す（行は theme → question の文字コード順）。`--prev <前の SHA>` は、渡した SHA が hino-town-docs のコミットなら target_changed.tsv を、hino-council-search のコミットなら taio_changed.tsv を出し、両方にあるかどちらにも無ければ止める。2つの入力を同時に上げたときは、SHA を替えて2回動かす。

まとめ直しの確かめ（DESIGN.md §5 の N2）：いまの台帳（やりとり・質疑・審査報告の記録）から §15.12 のとおりまとめ直した行の数を、テーマごとに、テーマの定義の kind 問い・質疑・報告の値を question に持つ行の数で数え、介護（kaigo）81・幼保（hoiku）29・公共施設（kokyo）17・地域のあり方（chiiki）6 になること（main ca856e9 の台帳と ref/themes.tsv で数えた数。DESIGN.md ADR-39 の文脈）。1つの行が2つのテーマで数えられることがあるので、テーマごとの数の和は台帳の行の数（124）と同じではない。同じ時点で、対応の無い問いの一覧の件数は、介護6・幼保12・公共施設33・地域のあり方29 になる（DESIGN.md §5 の N3・N7 の件数）。上の「問いと事項の対応」の検査の誤りは0件であること。`tools/check_records.py` は、台帳のまとめ直したままの行（§15.12。判定を書き写した行を除く）が、いまの台帳からまとめ直した組（判定を書き写した行と同じ (question, point) の組を除く）と同じかを、毎回確かめる。違えば誤りとし、件数と該当の行を表示して終了コード1。判定を書き写した行は確かめず、その行と同じ (question, point) の組がまとめ直しで別の中身（hani・bills・bq のどれか）になるか、組が無くなるときは、件数と該当の行を check.md に出す（終了コードは変えない）

target のキーの消失は、対象の照合の (1) で止まる。値の変化は、hino-town-docs が検収を戻す（DOCS_SCHEMA §13.10。値が変わると台帳の key が変わり、未検収になる）ので、対象の照合の (2) で止まるか、一覧に出る。lock を上げるときの版どうしの比べ方は §10 にある。check.md には、target のキーの種類（fh・hs・hj・hk・hz）ごとの数と、target_text の種類ごとの数を出す（docs/kasetsu.md の H-7 の確かめのため）。役職と課の参照表（§12.2）の role の検査は、参照表を書くときに足す（2026-11-09、依頼者の決定。DESIGN.md ADR-34 の12）。

リンク台帳の一覧は、リンク台帳の道具が `build/links/<method>/` に、§1 の形（行は from → to → method の文字コード順。no_kai.tsv と name_unmatched.tsv と kind_undecided.tsv は from の文字コード順）で出す。下の表の target_ で始まる3つは、記録の台帳の一覧で、`tools/check_records.py` が `build/records/` に、§1 の形（行は ledger → question の文字コード順、同じ question の中は row の数の順）で出す（2026-11-09 の決定、PR #17 の問い3）。teian_segment.tsv も `tools/check_records.py` が `build/records/` に出す。行は maru → sid → quote の文字コード順とする（DESIGN.md ADR-35）。

| ファイル | 内容 | 列 |
| --- | --- | --- |
| moved.tsv | §5 で移動となった行（confirmed・candidate・rejected） | from・to・method・status・moved_to・context |
| stopped.tsv | §5 で停止となった行（confirmed・candidate） | from・to・method・status・reason・context |
| rejected_unmatched.tsv | §5 で移動先が見つからなかった rejected の行（0件・2件以上） | from・to・method・status・reason・context |
| vanished.tsv | 再生成で出なくなった confirmed・rejected（移動として数えたものを除く） | §3 の11列・check（§5 の結果） |
| removed.tsv | 更新で削除した candidate | §3 の11列 |
| note_changed.tsv | 更新で note が変わった candidate | from・to・method・old_note・new_note |
| relink_conflict.tsv | 付け替えの重なりになった relink の行と mention の行 | from・to・relink_status・mention_status・context |
| name_ambiguous.tsv | 年度の台帳で、名前の一致の候補が2つ以上になった事業（§7 fuhyo-years）と、○の行と附表の台帳（`build/links/hosei-fuhyo/`）で、同じ年度の附表に同じ名前の事業が2つ以上ある○の行（§7 hosei-fuhyo。from は○の行、to・name・kan・dept は附表の事業） | from・to・name・kan・dept |
| name_unmatched.tsv | ○の行と附表の台帳（`build/links/hosei-fuhyo/`）で、同じ年度の附表に名前の一致する事業が無い○の行（§7 hosei-fuhyo。台帳には書かない。行は from の文字コード順）。name・amount は `hosei-maru.tsv` の字のまま。kind は §3 の新規か附表に無い（機械が付けた候補）。desc_head は説明（desc）の先頭40字（原典の字のまま。40字に満たなければ全部）（2026-11-09、PR #19 の問い1 の決定による） | from・name・amount・kind・desc_head |
| kind_undecided.tsv | ○の行と附表の台帳（`build/links/hosei-fuhyo/`）で、同じ年度の附表に名前の一致する事業が1つあるが、金額が0で説明に「財源」の字が無く、kind（§3）が決まらない○の行（§7 hosei-fuhyo。台帳には書かない。行は from の文字コード順）。to は名前の一致した附表の事業。name・amount は `hosei-maru.tsv` の字のまま。desc_head は name_unmatched.tsv と同じ（2026-11-13、依頼者の決定） | from・to・name・amount・desc_head |
| rename_candidates.tsv | 年度の台帳で、名前の一致でつながらなかった隣り合う年度の事業の組（§7 fuhyo-years。台帳には書かない。行は Dice 係数の順） | from・to・from_name・to_name・dice_desc・dice_name |
| no_kai.tsv | 議案と回の台帳（`build/links/gian-yosan/`）で、題の年度が回の表に行のある年度で、題の年度・会計・号に当たる回が lock の版の回の表に無い議案（§7 gian-yosan。ほかの年度の議案と、題から年度・会計・号が取れない議案は件数だけを報告に出す。2026-11-09、依頼者の決定。PR #19 の問い3。行は作らない） | from・title |
| target_unchecked.tsv | 対象の照合の (2) に合わない candidate の記録の行（`build/records/`）。key は検収の済んでいない target のキー（1行に1つ） | ledger・question・row・status・key |
| target_bill.tsv | 「対象と議案・名前」の (a) に当たる記録の行（`build/records/`）。key はその行の target の hs・hj・hk・hz のキー、kai は bills（審査報告の記録は bill）から引いた hs を「,」で区切ったもの | ledger・question・row・key・bills・kai |
| target_name.tsv | 「対象と議案・名前」の (b) に当たる記録の行（`build/records/`） | ledger・question・row・key・name・target_text |
| teian_segment.tsv | 提案理由の記録で、sid が bill の議案番号を持つ提案の区切りに入っていない行（`build/records/`。§11 提案理由の記録） | maru・sid・bill・quote・desc |
| suji_missing.tsv | confirmed の事柄の記録と構造にしていない記載のうち、資料が資料の種類の参照表（§12.4）に当たり、suji が空の行（`build/records/`。§11 記録の台帳。行は ledger → key の文字コード順。DESIGN.md ADR-37 の2） | ledger・key・source・shurui |
| katachi.tsv | 形の点検の (3)・(4) に当たる行（`build/records/`。§11 形の点検）。kind は「同じ引用で点が違う」か「target が引用に無い」。(3) は組ごとに行の数だけ並べ、detail に点の名前を書く。(4) は detail に target を書く | kind・ledger・key・detail |
| taio_missing.tsv | 題材に選んだ問い・質疑・報告（テーマの定義の kind 問い・質疑・報告の値）のうち、それを question に持つ問いと事項の対応（§15.12）の行が1つも無いもの（`build/records/`。§11 問いと事項の対応。DESIGN.md ADR-39 の2）。kind は「問い」「質疑」「報告」（テーマの定義の kind）、date は question の発言の日 | theme・kind・question・date |
| taio_changed.tsv | lock の hino-council-search を上げるときに、`tools/check_records.py` に前の版の SHA を渡して出す（`build/records/`。§15.12 の位置への依存）。問いと事項の対応の行のうち、hani に書いた発言の本文（段落の区切りを含む）が、前の版といまの版で違うもの。1行×発言ごとに1行。change は「本文が変わった」か「前の版に発言が無い」。行は question → point → sid の文字コード順 | question・point・status・sid・change |
| target_changed.tsv | lock の hino-town-docs を上げるときに、`tools/check_records.py` に前の版の SHA を渡して出す（`build/records/`。§10）。記録の台帳の target にある hs・hj・hk・hz のキーのうち、前の版と新しい版で、検収の台帳の key が変わった行・行が無くなったもの・検収が済まなくなったもの。change はその3つのどれか（2026-11-09、PR #18 の問い3） | ledger・question・row・key・change |
| update.md・check.md | 更新・検査の件数の報告 | — |

---

## 12. テーマの定義 `ref/themes.tsv`

試作のテーマ（DESIGN.md ADR-13）ごとに、含める計画・施策・事業・議案と、語の一致に使う語を、人が根拠つきで決めて書く表。台帳ではなく、系譜表・別名辞書と同じ参照表である。

| 列 | 内容 | 例 |
| --- | --- | --- |
| theme | テーマの id（英小文字） | `hoiku` |
| kind | 名前・系列・施策・事業・議案・語・除外の語・問い・資料・質疑・報告・事柄・記載・施設・地区・組織・枠・体系のどれか（18。体系は DESIGN.md ADR-38 で足した。報告は §15.10 の台帳とともに道具に入れた（2026-11-15）。テーマのノートのデータ・画面・持ち込み用の資料・MCP に出す形は §13〜§17（2026-11-15 の5つめ）） | `系列` |
| value | kind ごとの値（下の表） | `youho` |
| source | 根拠（入力のどこを見て決めたか） | `shiga-hino-plans data/plans/jisshi.json 分野① e008` |
| views | 見方のキー（§2）を「,」で区切ったもの。kind 事柄・記載・施設・施策・地区・組織の行で書く。テーマの id は書かない（常に含む）。空なら、その点はテーマ全体の見方にだけ出る。事項（論点）を枠組みの要素に対応づけるときは、その要素の waku キーを書く（DESIGN.md ADR-37 の4）。事項（論点）を分類の体系の要素に対応づけるときは、その要素の tk キーを書く（DESIGN.md ADR-38 の4） | `node:jisshi/e110,node:jisshi/e093,node:jisshi/e109`、`plan:kaigo9,waku:kaigo-hokenryo/6`、`plan:kaigo9,tk:kaigo9/12` |
| reviewer | 決めた人の GitHub ユーザー名 | `kken78` |
| date | 決めた日（YYYY-MM-DD） | `2026-10-24` |
| note | 注記 | |

| kind | value | 使い道 |
| --- | --- | --- |
| 名前 | テーマの名前（画面に出す表記） | 1テーマに1行だけ |
| 系列 | 系譜表（§8）の series | その series の全期の計画（plan と lin）を、テーマの計画とする。計画への確定の言及（mention・relink の confirmed）を、議会での経緯に使う |
| 施策 | 総合計画の施策の node キー（例 `node:sogo6/e011` 分野、`node:sogo6/e047` 基本施策） | テーマの位置づけ（共通の軸。DESIGN.md 判断事項3）に使う。基本施策の行の views に、その基本施策に属する事業の node キーを書く。見方が事業のときの要点の基本施策は、この対応で引く（テーマの最初の1つを出さない。DESIGN.md ADR-31 の6） |
| 事業 | 計画の事業の node キー（例 `node:jisshi/e008`） | テーマの事業とする。附表の台帳でこの事業に確定した附表の事業を、予算として引く |
| 議案 | §2 の gi キー | テーマの議案とする。議案は名前で選べないため（docs/review-2026-10-21.md §7.3）、人が1件ずつ選ぶ |
| 語 | §4 の正規化を通した語 | 語の一致（§13）を探す。語が一致しても、台帳の行にはしない（ADR-3） |
| 除外の語 | §4 の正規化を通した語 | この語の中で一致した語は、語の一致にしない（例 テーマ hoiku で「学童保育」の中の「保育」） |
| 問い | §2 の iq キー | テーマの一般質問の問いとする。やりとりの記録（§15.2）を、この問いについて作る。問いは名前や語で選ばず、人が1件ずつ選ぶ |
| 資料 | §2 の doc キー（ページ無し。例 `doc:shingi-youho-teigen`、`doc:koho-no792-04`） | テーマの資料とする。過程・事柄・つながりの記録の下書きは、この資料と、テーマの計画・問いから作る。語の一致（hits.docs）とは別に、人が選んだものとして示す |
| 質疑 | §2 の sq キー | テーマの議案の質疑のうち、テーマにかかわるものとする。質疑の記録（§15.7）を、この質疑について作る。1つの質疑がいくつもの事業や議案にまたがるため、人が1件ずつ選ぶ |
| 報告 | §2 の rp キー | テーマの委員会の審査報告（委員長の報告）のうち、テーマにかかわるものとする。審査報告の記録（§15.10）を、この報告について作る（DESIGN.md ADR-34 の7） |
| 事柄 | 事柄の名前（人が決めた表記。例「新こども園の開園時期」） | 事柄の記録（§15.3）の point と、やりとりの記録（§15.2）・質疑の記録（§15.7）の point・構造にしていない記載（§15.6）の about に使う名前を決める。source に、その事柄を書いた主な資料を書く。views に、その事柄を出す見方を書く。同じ名前は、テーマをまたいで同じ点を指す（題材の間で重なってよい。DESIGN.md ADR-30） |
| 記載 | 記載の見出し（人が決めた表記。例「子育て環境の未来に向けての提言」「再編整備方針」） | つながりの記録（§15.4）の upper・lower と、やりとりの記録・質疑の記録の point・構造にしていない記載の about に使う名前を決める。source に、その記載がある資料のキーか計画の記載の参照を書く。views に、その記載を出す見方を書く |
| 施設 | §2 の fa キー | テーマの施設とする。施設の記録（§15.8）を、この施設について作る。人が1件ずつ選ぶ。views に、その施設を出す見方を書く（施設自体も見方になれる） |
| 地区 | §2 の dist キー | テーマの地区とする（見方。DESIGN.md ADR-32）。views に、その地区を出すほかの見方を書いてよい |
| 組織 | §2 の org キー | テーマの組織とする（見方。DESIGN.md ADR-32）。views に、その組織を出すほかの見方を書いてよい |
| 枠 | §2 の waku キーの枠組み（`waku:<枠組みの id>`。要素の番号は付けない） | テーマの、資料の外の枠組み（その分野で何が何を決めるか）とする（DESIGN.md ADR-37 の4）。source に枠組みの出典（ref/waku.tsv の n が0の行の source と同じ字）を書く。views は持たない。事項（論点）と要素の対応は、点（kind 事柄・記載）の行の views に要素の waku キーを書いて持つ。要素に事項ではなく資料を置く枠組み（例 決算の認定までの流れ）では、資料の種類と要素の対応を、資料の種類の参照表（§12.4）の列 waku で持ち、点の行の views には書かない（DESIGN.md ADR-37 の経過、2026-11-14）。枠組みの選び方、要素の名前、事項と要素の対応、資料の種類と要素の対応は依頼者が決める（CLAUDE.md 不変の制約11） |
| 体系 | §2 の tk キーの体系（`tk:<体系の id>`。要素の番号は付けない） | テーマの分類の体系（町が計画の中で決めた分け方。DESIGN.md ADR-38 の2）とし、論点の地図（§13 の chizu）の縦の骨にする。1つのテーマに1行。source に体系の出典（目次のページなど）を書く。views は持たない。事項（論点）と要素の対応は、点（kind 事柄・記載）の行の views に要素の tk キーを書いて持つ。どの要素の tk キーも持たない事項は、地図の「体系の外」に出る。体系の選び方と、事項と要素の対応は依頼者が決める（DESIGN.md ADR-38 の7）。依頼者の判定の前に案として書いた対応は、その点の行の note に「体系の要素への対応：案」と書き、地図に案の印を出す（§13.4） |

- 行は人が決める。エージェントが自分の判断で行を足したり変えたりしない（CLAUDE.md 不変の制約11 と同じ扱い。依頼者が会話で行を特定して認めた行は書いてよい）
- kind 議案 には、補正予算の議案を書いてよい。どの議案を足すかは依頼者が決める（DESIGN.md ADR-39 の8）
- source には、決めた根拠の入力と場所を書く（計画の programs の分野・事業の key、議案の会議と番号など）。語は、どの資料のどの表記によるかを書く
- 問いの行の source には、会議・日付・議席・議員の名前（会議録の表記のまま）・問いの番号・題を書く
- 質疑の行の source には、会議・日付・議席・議員の名前（会議録の表記のまま）・対象の議案の番号と、テーマにかかわる部分（例「新こども園の用地」）を書く
- テーマの名前の行（kind 名前）の note に、その題材の中心の見方のキーを書く（例「中心の見方：node:jisshi/e110」）。検査の信号（§11 届き先）に使う
- 行を変えたら、テーマのノートのデータ（§13）を作り直す
- 同じ値（施設・記載・事柄）を2つ以上のテーマの定義に書いてよい。記録の行はテーマを持たないので（DESIGN.md ADR-31 の2）、両方のテーマに出る（例 公民館を kokyo と chiiki の両方の施設にする。DESIGN.md ADR-32・判断事項22）

### 12.1 地区の参照表 `ref/chiku.tsv` と組織の参照表 `ref/soshiki.tsv`

系譜表・別名辞書・施設の参照表と同じ参照表。人が根拠つきで決める。エージェントが自分の判断で行を足したり変えたりしない（DESIGN.md ADR-32）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| key | `dist:<英小文字・数字・ハイフン>` か `org:<英小文字・数字・ハイフン>` | `dist:hino`、`org:kucho-kai` |
| name | 名前（資料の表記。地区は 日野・東桜谷・西桜谷・西大路・鎌掛・南比都佐・必佐 の7つ） | `日野`、`日野町区長会` |
| aliases | ほかの表記（「;」で区切る。無ければ空） | `区長会` |
| source | 根拠（入力のどこを見て決めたか） | `pt:kokyo-kanri/honpen/30 の施設概要の表の地区` |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記 | |

- 行は key の文字コード順
- 地区は公民館の単位の7地区だけとする。組織は町の外の組織（自治会・区長会・まちづくり協議会・農村RMO推進協議会・社会福祉協議会など）で、記録の行に出てくるものだけを足す。町の課は組織にしない。全自治会の一覧は作らない
- 施設の参照表（§15.8）の district は、地区の参照表の name のどれかとする

### 12.2 役職と課の参照表 `ref/yakushoku.tsv`

2026-11-18 に作業を閉じた時点で、このファイルは置いていない（道具も読まない）。§13 の ledgers の例にある名前も同じ。

系譜表・別名辞書・施設の参照表・§12.1 と同じ参照表。答弁の役職と、附表の担当課の対応を、年度ごとに持つ（DESIGN.md ADR-34 の6）。人が根拠つきで決める。エージェントは行を足さない。

| 列 | 内容 | 例 |
| --- | --- | --- |
| fiscal_year | 会議の日の年度。組織は4月1日に変わるため、3月の定例会は前の年度 | |
| role | 役職（会議録の字のまま） | `総務主監` |
| depts | 附表の担当課の字。2つ以上は「,」で区切る | |
| source | 根拠。会議の id と「出席者欄」（会議録の「説明のため出席した者の職氏名」）、または広報ひのの doc | |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記 | |

- 行の同一性は (fiscal_year, role)
- 使う向きは、事業→課→役職の確かめとする。役職から課を決めない（主監・次長・兼務は1対多で決まらないため）
- 確かめは、記録の行の答えの事業の、附表の担当課（議案の年度の附表）を、会議の日の年度の表で引く。3月の定例会の当初予算の質疑では、附表の年度と表の年度が1つずれる。課の新設・改称の年（交通環境政策課長・地域共生担当課長は2023年に初出）は外れうる。確かめが外れた行は、記録の行を変えずに一覧（build/）に出す
- 「課」の字を含む役職（建設計画課長・総務課主席参事など）は表に書かず、名前で当てる
- 記録の行の speaker は役職のまま変えない
- 例規は当面使わない。課のキーは設けず、附表の担当課の字で持つ（DESIGN.md 判断事項27）

### 12.3 枠組みの参照表 `ref/waku.tsv`

資料の外にある、その分野で何が何を決めるかの枠組み（例 介護保険料の計算の流れ、決算の認定までの流れ）と、その要素を持つ参照表（DESIGN.md ADR-37 の4）。系譜表・施設の参照表と同じく、人が出典つきで決める。エージェントは行を足さない（依頼者が会話で行を特定して認めた行は書いてよい）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| waku | 枠組みの id（英小文字・数字・ハイフン） | `kaigo-hokenryo` |
| n | 要素の番号。0 は枠組みそのものの行で、name は枠組みの名前。要素は1からの続いた番号で、出典の図の順（出典が法令の条項のときは、条文が定める手続きの順） | `6` |
| name | 要素の名前。出典の語のまま。図の箱を2つ以上まとめたときは「 → 」（前後に半角の空白）でつなぎ、note にまとめたことを書く | `介護保険各サービスの給付費の推計` |
| source | 出典（§2 の doc か pt のページのキー、または法令の条項（下の決まり）。法令の条項を出典とする枠組みの要素の行は空でもよい） | `pt:kaigo9/honpen/49`、`地方自治法233条1項` |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記（作業の注。画面・持ち込み用の資料・MCP には出さない） | |

- 行のキーは (waku, n)。行は waku の文字コード順、同じ waku の中は n の数の順
- 要素の間の関係（図の矢印）は持たない。矢印は原典の文字の層に無いため。関係は出典の図を開いて見る。参照表は要素の順だけを持つ
- 出典が doc か pt のページのキーのときは、要素の名前の字は出典のページの原典の文字にある字だけにする（§11 の枠組みの参照表の検査）。図の注（「※」で始まる字）は名前に入れず、note に書く。note は画面・持ち込み用の資料・MCP に出さないので、図の注はいまは利用者に見えない（出すときは、出すための列を、この節を改めてから足す。2026-11-14）
- 見方のキーは `waku:<waku>/<n>`（n が1以上。§2）。事項（論点）と要素の対応は、テーマの定義の点の行の views に書く（§12）。資料の種類と要素の対応は、資料の種類の参照表の列 waku に書く（§12.4）。事項も記録も無い要素は、テーマのノートのデータと画面に空のまま出す
- 法令を出典とする枠組み（DESIGN.md ADR-37 の経過、2026-11-14）：n が0の行の source は、資料の種類の参照表（§12.4）の source と同じ書き方で、法令の名前・法令番号・条と、確かめた版を書く（例 `地方自治法（昭和二十二年法律第六十七号）第233条（e-Gov 法令検索。令和8年11月2日施行の版）`）。要素の行の source は、その要素の条項を `<法令の名前><条>条<項>項` の形で書き、2つ以上の項は「・」で並べる（例 `地方自治法233条2項・4項`。資料の種類の参照表の konkyo と同じ略し方）。条文に定めの無い要素（例 議会の審議）は source を空にし、note にそのことを書く。法令の名前は、資料の種類の参照表の source に書いた法令（条文を確かめた法令）に限る。要素の名前は依頼者が決めた字とし、条文の字とは照らさない（条文の文字は入力に無いため）。法令の出典は url を持たない（§13）

### 12.4 資料の種類の参照表 `ref/shiryo.tsv`

資料の種類ごとに、その資料の位置づけ（作成者・根拠法令・提出先・公表・対応状況を確認できる資料）を持つ参照表（DESIGN.md ADR-37 の5）。人が出典つきで決める。エージェントは行を足さない（依頼者が会話で行を特定して認めた行は書いてよい）。推定で根拠法令を当てない。

| 列 | 内容 | 例 |
| --- | --- | --- |
| shurui | 資料の種類の名前（画面と持ち込み用の資料に出す） | `決算審査の意見書` |
| match | この種類に当たる資料の id の形。hino-town-docs の data/sources.tsv の id か、`*`（英小文字・数字・ハイフンの0字以上の並び）を含む id の形を「,」で区切ったもの | `kessan-*-ikensho`、`kansa-r3-14,kansa-r4-04` |
| tsukuru | 作成者 | `監査委員（合議）` |
| konkyo | 根拠法令（条項まで） | `地方自治法233条2〜4項` |
| atesaki | 提出先・公表 | `町長へ提出。町長が決算に付して議会の認定に付す` |
| outou | 対応状況を確認できる資料 | `議会の決算審議（質疑・答弁）。措置の通知・公表の規定なし` |
| waku | この種類の資料が当たる枠組みの要素の見方のキー（`waku:<枠組みの id>/<n>`。§12.3）か空。枠組みの要素に事項ではなく資料を置くときに書く。画面・持ち込み用の資料・MCP には、この列の字は出さず、要素の所に資料を置く形で示す（DESIGN.md ADR-37 の経過、2026-11-14） | `waku:kessan-nintei/2` |
| source | 出典（確かめた資料と、確かめていない資料。画面では「<資料の種類>の出典」として表の下に出す） | |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記（作業の注。画面・持ち込み用の資料・MCP には出さない） | |

- 行のキーは shurui。行は shurui の文字コード順
- 記録の行の資料（source。過程の記録は sources の1つめ）が doc で、その id が match に当たれば、その行の資料の種類は shurui とする。当たる行が無い資料は、いまの決まり（§17.1：会議録・広報ひの・町の資料）のまま
- waku は1つの要素だけを書く。waku のある資料の種類の資料は、その枠組みの流れの中に、資料の年度ごとに置く（§13.4 の waku の nendo、§16.1 の年度ごとの節目）。waku の無い資料の種類の資料は、流れとは別に、資料の種類ごとの節に置く（§16.1）。例 決算審査の意見書は `waku:kessan-nintei/2`（監査委員の審査と意見）、定期監査の報告は空（別の流れ。地方自治法199条）
- 1つの id が2つ以上の行に当たってはならない（§11）。id の形だけで種類を分けられない資料（例 監査等の結果の kansa-* は、定期監査と財政援助団体等の監査が同じ形）は、確かめた id を並べて書く

### 12.5 分類の体系の参照表 `ref/taikei.tsv`

題材ごとの分類の体系（町が計画の中で決めた分け方：章・節、基本方針、施策、施設類型など）と、その要素を持つ参照表（DESIGN.md ADR-38 の2）。何が何を決めるかは示さないので、枠組み（§12.3）とは別の種類とする。系譜表・施設の参照表・枠組みの参照表と同じく、人が出典つきで決める。エージェントは行を足さない（依頼者が会話か指示で体系と範囲を特定して認めた行は書いてよい）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| taikei | 体系の id（英小文字・数字・ハイフン） | `kaigo9` |
| n | 要素の番号。0 は体系そのものの行で、name は体系の出どころの資料の名前。要素は1からの続いた番号で、原典の並び（目次の順）とする | `12` |
| oya | 親の要素の番号。いちばん上の要素は空。n が0の行は空 | `10` |
| name | 要素の名前。原典の見出しの字のまま（番号の字も含める）。名前を作らない | `（１）地域共生社会づくりの推進` |
| source | 出典（§2 の doc か pt のページのキー）。要素は、本文でその見出しのあるページ | `pt:kaigo9/honpen/39` |
| waku | その要素の下に、枠組みの要素の順で事項を並べるときの枠組みの id（§12.3）。無ければ空 | `kaigo-hokenryo` |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記（作業の注。画面・持ち込み用の資料・MCP には出さない） | |

- 行のキーは (taikei, n)。行は taikei の文字コード順、同じ taikei の中は n の数の順。要素の順は n の順
- 要素の名前の字は、出典のページの原典の文字にある字だけにする（§11 の分類の体系の参照表の検査）。目次の字と本文の見出しの字が違うときは本文の見出しの字を使い、note に目次の字を書く。見出しの後ろの注（「※」で始まる字）は名前に入れず、note に書く
- 見方のキーは `tk:<taikei>/<n>`（n が1以上。§2）。事項（論点）と要素の対応は、テーマの定義の点の行の views に書く（§12）。事項も記録も無い要素は、テーマのノートのデータと画面に空のまま出す
- tk の見方は、いまは論点の地図（§13 の chizu）だけで使い、見方ごとの整理シート（§13.1）・画面・持ち込み用の資料・MCP は作らない。見方ごとに作るかは、地図を出してから決める（2026-11-15）
- 町の公式の体系でない分け方（資料が記した区分）を使うときは、n が0の行の name と source でその資料を示す（DESIGN.md ADR-38 の2）
- 体系に入れるのは、計画が課題・方針・施策・見込みを分けている章・節とする。計画の位置づけ（はじめに）・現状のデータ・資料編は入れない（論点の置き場所でない要素が「事項なし」で並び、空きとして読まれるため。2026-11-15）。入れる範囲は依頼者が決める（いまの kaigo9・youho の範囲は案）。n が0の行の note に、入れた範囲と外した範囲を書く
- 事項（論点）と要素の対応の案を作るとき、事項の source のページを含む要素は候補を作る手がかりにとどめる。source のページが評価の表・用語の説明・資料編にあるときは手がかりに使わない（そこは論点の置き場所でないため。2026-11-15）

## 13. テーマのノートのデータ `build/theme/<theme>.json`

テーマのノートの画面（DESIGN.md §5 試作の工程 U4、§16）と、生成AIに渡す MCP の道具（U3）が読むデータ。`tools/` が、lock の版の入力・台帳・`ref/themes.tsv`・記録の台帳（§15）から作る。手で直さない（CLAUDE.md 不変の制約8）。テーマの単位で1つ作る。その中の sheets と issues の scope は、見方（§2 の見方のキー）の単位で持つ。見方は、テーマの定義の views に現れるキーと、テーマ自体である（DESIGN.md ADR-31）。git に入れない。

全体の形：

```json
{
  "theme": "hoiku",
  "name": "幼児教育・保育施設の再編",
  "lock": {"<入力のリポジトリ>": "<コミットSHA>"},
  "ledgers": {"links/mention.tsv": "<sha256>", "links/relink.tsv": "<sha256>", "links/fuhyo.tsv": "<sha256>", "ref/themes.tsv": "<sha256>", "records/yaritori.tsv": "<sha256>", "records/katei.tsv": "<sha256>", "records/kotogara.tsv": "<sha256>", "records/tsunagari.tsv": "<sha256>", "records/kisai.tsv": "<sha256>", "records/shitsugi.tsv": "<sha256>", "records/shisetsu.tsv": "<sha256>", "records/nozoki.tsv": "<sha256>", "records/hokoku.tsv": "<sha256>", "records/taio.tsv": "<sha256>", "links/gian-yosan.tsv": "<sha256>", "links/hosei-fuhyo.tsv": "<sha256>", "ref/yakushoku.tsv": "<sha256>", "ref/shisetsu.tsv": "<sha256>", "ref/waku.tsv": "<sha256>", "ref/shiryo.tsv": "<sha256>", "ref/taikei.tsv": "<sha256>", "ref/lineage.tsv": "<sha256>", "ref/aliases.tsv": "<sha256>"},
  "plans": [], "policies": [], "programs": [], "budget": [], "council": [], "exchanges": [], "bills": [],
  "docs": [], "records": {"yaritori": [], "katei": [], "kotogara": [], "tsunagari": [], "kisai": [], "shitsugi": [], "shisetsu": [], "hokoku": [], "taio": []},
  "hits": {"council": [], "docs": []},
  "sheets": [], "issues": [],
  "waku": [], "shiryo": [], "suji": [],
  "chizu": {},
  "youten": {}, "nendo": [],
  "names": {"sources": {"<資料のキー>": "<資料の名前>"}, "facilities": {"<fa キー>": {"name": "", "district": ""}}, "bills": {"<gi キー>": "<議案の題>"}},
  "theme_questions": 16,
  "chushin": "node:jisshi/e008"
}
```

- 各項目に `layer` を付ける。値は「確定」（確定した台帳の行と、入力の構造データ。records は confirmed の行）、「語の一致（未確認）」、「OCR の下書き」、「記録（未確認）」（records の candidate の行）、「論点の候補（未確認）」（13.2）のどれか。画面と MCP の道具は、layer の違う項目をまぜずに示す
- 各項目に、出典の `url` を付ける（下の表）。出典の無い項目は作らない
- names・theme_questions・chushin は、項目を示すための名前と数と、題材の中心の見方のキーで、項目ではない。layer と url を付けない（§13.3）
- chizu（論点の地図。DESIGN.md ADR-38）は、テーマの定義と記録の行から数えた数と、分類の体系の参照表の字で、項目ではない。layer を付けない。体系と要素の出典にだけ url を付ける（§13.3・§13.4）
- waku・shiryo・suji は、資料の外の枠組みと資料の種類（参照表）と、資料の中の項目（記録の行のまとまり）を示す（DESIGN.md ADR-37）。waku と suji は url を持つ（出典の図のページ、項目の資料）。ただし、法令を出典とする枠組み（§12.3）の waku は url を空にする（法令の条文は入力に無いため。出典は source の字で示す）。shiryo は参照表の字だけで url を持たない
- 抜粋（`excerpt`）は、照合の語や一致した語を中心に前後あわせて200字までとする（不変の制約9）。会議録の発言は、台帳の context か、入力の発言の本文から切り出す
- 日付は YYYY-MM-DD。並びは、council・exchanges・bills・hits は日付の順（同じ日付は from のキーの文字コード順）、ほかはキーの順（§1。records の row と step は数の順）
- 序列化しない（不変の制約6）：議員ごとの件数や順位を作らない
- records.taio・youten・nendo は、記録の単位を問い×事項にしたあとの、事項のページと年度のページと題材の入口（§16.6）と MCP（§14.1）のための項目である（DESIGN.md ADR-39 の7・9）。いまある項目（records.yaritori・records.shitsugi・records.hokoku、sheets の asked、issues など）は、N4（DESIGN.md §5）で画面と MCP を置き換えるまで、そのまま残す
- 議会の記録の数は、records.taio からは問いの単位の件数（一般質問N問・議案質疑N件・委員長の報告N件）で数える。1つの問い・質疑・報告は、組がいくつあっても1と数える（DESIGN.md ADR-39 の9）

| 項目 | 中身 | layer | 出典の url |
| --- | --- | --- | --- |
| plans | 系列の計画（キー・名前・計画期間） | 確定 | plan は `https://kken78.github.io/shiga-hino-plans/plans/<id>.html`。lin は系譜表の source の原典 |
| policies | 施策（キー・番号・名前・説明） | 確定 | sogo6 の計画のページ |
| programs | 事業（キー・名前・説明・実施年度・概算事業費） | 確定 | 事業の計画のページ |
| budget | テーマの事業に確定した附表の事業（附表のキー・名前・予算額・区分・どの事業に当たるか） | 確定 | 附表の原典の PDF（`#page=<n>`） |
| council | 系列の計画への確定の言及（発言日・from・役職の区分・場面・抜粋） | 確定 | 会議録の発言は `https://kken78.github.io/hino-council-search/#thread=<やりとりの最初の sid>&focus=<sid>`（やりとりに入らない発言は会議録の原本 PDF）。議会だよりの問いは questions.json の minutes_exchange か議会だよりの PDF |
| exchanges | council の会議録の言及を含む一般質問の問いと、テーマの問い（§12 の kind 問い）ごとの、問い（議員）と答え（当局）の並び（発言日・問いの番号・発言ごとの役職の区分・抜粋）（§13.4） | 確定 | council と同じ |
| bills | テーマの議案（gi キー・会議・日付・番号・件名・結果・採決の方法・討論の並び（日付・議員・賛否・発言の sid）） | 確定 | 会議の掲載ページ（meetings.json の url） |
| docs | テーマの資料（§12 の kind 資料。hino-town-docs の id・区分・名前・年度・日付・ページ数・check） | 確定 | 原典の PDF の URL |
| records | テーマの記録（§15.2〜§15.8 と §15.10 の8つの台帳のうち、テーマの行と、テーマの問いのやりとりの記録と、テーマの質疑の記録と、テーマの報告の審査報告の記録と、テーマの施設についての施設の記録。rejected は入れない） | 確定か記録（未確認） | 行ごとの資料の出典 |
| records.taio | 問いと事項の対応（§15.12）のうち、point がテーマの kind 事柄・記載の値の行（rejected は入れない）と、その問い・質疑・報告の日付・会議・質問者（報告は委員会）・議会だよりの見出し（無ければ通告の題・議案の題）（DESIGN.md ADR-39 の7） | 確定か記録（未確認） | 会議録の発言（範囲の段落ごとに `#sid=<sid>&p=<段落>`。§2） |
| hits.council | テーマの語が題名か本文に一致した、一般質問の問い・議案の質疑のまとまり・議会だよりの問いのうち、確定の層（exchanges・council・テーマの質疑）に無いもの（発言日・from・一致した語・抜粋）（§13.4） | 語の一致（未確認） | council と同じ |
| hits.docs | テーマの語が一致した町の公開資料のページ（資料の id・名前・年度・ページ・一致した語・抜粋・どの層で一致したか・想定外の字のあるページか） | 語の一致（未確認） | 原典の PDF の URL に `#page=<n>` |
| sheets | テーマの事業ごとの整理シート（DESIGN.md ADR-19。資料の種類から機械で置ける記載と、その事業にかかわる記録への参照） | 項目ごとに、もとの項目の layer | 項目ごとの出典 |
| issues | 論点の候補（比べ方・事業のキー・比べた事実・比べた項目への参照） | 論点の候補（未確認） | 比べた項目ごとの出典 |
| waku | テーマの枠組み（§12 の kind 枠）ごとの、要素と該当する事項、資料別の記載年、議会での質問・答弁の記録数（DESIGN.md ADR-37 の4・7）。要素に資料の種類が当たる枠組み（§12.4 の waku）は、資料の年度ごとの、要素ごとの資料と項目（nendo。DESIGN.md ADR-37 の経過、2026-11-14） | 確定（枠組みと要素は参照表）。年の数え方は §13.4 | 枠組みの出典のページ（法令を出典とする枠組みは空） |
| shiryo | 資料の種類の参照表（§12.4）の行のうち、テーマの資料か記録の行の資料に当たるもの | （付けない） | （付けない） |
| suji | 資料の中の項目（同じ資料の同じ suji の記録の行。§15.3・§15.6）と、項目の中の行の並び（資料の本文の中の位置の順） | 行の layer がすべて確定なら確定、ほかは記録（未確認） | 項目の資料（doc のキー）の url |
| chizu | 論点の地図（DESIGN.md ADR-38）。テーマの分類の体系（§12 の kind 体系）の要素ごと・事項（論点）ごと・年度ごとの記録の行の数、過程の記録の段階、見た範囲、議会の側の状態、体系の外の事項。kind 体系の無いテーマでは空のオブジェクト | （付けない。数には記録（未確認）の行を含む） | 体系と要素の出典のページ |
| youten | 題材の要点（DESIGN.md ADR-39 の7）。正式な名前、検討の段階、最近変わった記載（§13.3） | 欄ごとに、もとの項目の layer | 欄ごとに、もとの項目の出典 |
| nendo | 年度のページ（DESIGN.md ADR-39 の7）。予算・決算の対象の年度ごとの節目と、節目ごとの議案・資料・問い・質疑・報告と、当たる事項（§13.3・§13.4）。waku の nendo（資料の年度ごとの枠組みの要素）とは別の項目 | 欄ごとに、もとの項目の layer | 議案は bills、資料は docs、問い・質疑・報告は records.taio と同じ |

- 役職の区分は、会議録の発言の role から「議員」「当局」「議長」「その他」に分ける（docs/review-2026-10-21.md §5.3 e）。role が議席（「4番」など）なら議員、議長・副議長・臨時議長・新議長・新副議長なら議長、空か、委員長（選挙管理委員長を除く）・事務局長・議会事務局長ならその他、ほかは当局。その他の分け方は暫定で、あとで決める（DESIGN.md 判断事項24）
- 語の一致は、本文に §4 の正規化をかけて探す。除外の語の中で一致した語は数えない。抜粋は、§4 の正規化をかけた本文から、最初に一致した語を中心に200字を切り出す（言及の台帳の context と同じく、空白を除いた文になる）
- hits.docs の語は、原典の文字（data/text/、当たらなければ data/text_raw/）で探し、当たらないページは OCR の下書き（data/ocr/）でも探す。ページごとに、最初に一致した層で1行にする。抜粋は、原典の文字で当たったページは原典の文字から、OCR の下書きでだけ当たったページは OCR の下書きから切り出し、layer を「OCR の下書き」とする（ADR-14）。テーマの資料（docs）のページも入れる（docs は資料の単位で、どのページに語があるかは hits.docs で分かる）
- 台帳の note に「想定外の字のあるページ」とある資料のそのページは、`unexpected` を true にする。画面と MCP の道具は、そのページの数字を出典に使えないことを示す（ADR-14）
- 数字（予算額・概算事業費）は、入力の構造データ（附表・計画の programs と、hino-town-docs の構造化の層の検収の済んだ行）の値をそのまま使う。町の公開資料の文字から数字を取り出さない。構造化の層の検収の済んだ行を数字の出典に使うのは、DESIGN.md ADR-34 の10 による（附表と同じ構造データとして扱う）
- target と target_text（§15.2・§15.7）は exchanges の行に出す。審査報告の記録（§15.10）は exchanges と同じ形で出し、委員長の報告からの記録であることを欄の名前で示す（DESIGN.md ADR-34 の10）

### 13.1 整理シート（sheets）

整理シートは、テーマの見方（テーマの定義の views に現れる見方のキーと、kind 地区・組織の value と、テーマ自体）ごとに1つ作る（DESIGN.md ADR-19・ADR-31・ADR-32）。施設は、その施設の行の views に自身の fa キーを書いたときだけ見方になる（判定シート K4-0）。地区・組織の見方は、施設の見方と同じ形（その見方に属する点の並び。事業費と予算・事業の説明は空）。枠組みの要素の見方（`waku:<枠組みの id>/<n>`。DESIGN.md ADR-37 の4）も同じ形で、view_kind は「枠の要素」とする。分類の体系の要素の見方（`tk:<体系の id>/<n>`。DESIGN.md ADR-38 の4）は、いまは整理シートを作らない（§12.5）。記載をロジックモデルの区分に置くことはしない。

| 欄 | 入れるもの |
| --- | --- |
| 課題の記載 | 見方が期の計画のときは、その計画の課題のブロック。ほかは、テーマの系列の計画の課題のブロック（`challenges`）の項目の見出し（title）。説明（desc）は置かない（計画の JSON の文で、原典の文とは限らないため。§15.1）。url は原典の PDF のそのページ（challenges の source のページに、計画の sources の pdf_page_offset を足す）。source（ページ）の無い課題のブロックの項目は、出典が付けられないので入れず、tools/build_theme.py が計画ごとの件数を表示する（入力側の不足として報告する。CLAUDE.md 不変の制約4）。その計画の課題の記載が無いときは、空の配列（「資料の構造からは置けない」） |
| 事業費と予算 | 見方が事業のときだけ。事業の概算事業費・実施年度（programs の cost・years）。附表の予算額と区分（budget） |
| 事業の説明 | 見方が事業のときだけ。事業の説明（programs の desc） |
| めざす姿 | テーマの施策のうち分野（総合計画）の説明（desc）の、「めざす姿:」で始まる行 |
| つながり | つながりの記録（§15.4）のうち、upper か lower の記載の views にこの見方があるか、テーマ自体の見方であれば、テーマの記載の行への参照 |
| 事柄 | 事柄の記録（§15.3）のうち、point の views にこの見方があるか、テーマ自体の見方であれば、テーマの事柄の行への参照。事柄ごとに資料の日付の順 |
| 施設 | 施設の記録（§15.8）のうち、facility の views にこの見方があるか、facility がこの見方自体であるか、見方が地区でその施設の district がその地区であるか、テーマ自体の見方であれば、テーマの施設の行への参照 |
| 過程 | 過程の記録（§15.5）のうち、テーマの段階への参照 |
| 議会での問い | テーマの問いのやりとりの記録（§15.2）と、テーマの質疑の記録（§15.7）への参照と、問いの行をロジックモデルの区分（課題・投入・活動・手続き・結果・成果・めざす姿）で数えた数 |

- 項目は、もとの資料の文や値のまま並べる。要約や言い換えをしない
- 課題の記載・めざす姿・過程・議会での問いは、テーマの単位のもので、どの見方のシートにも同じものを置く（期の計画の見方の課題の記載を除く）
- 欄に項目が無いときは、空の配列とする。画面は「記録に無い」と示す（資料に無いのか、まだ記録していないのかは分けられないため、「資料に無い」とは書かない）。機械で置く4つの欄は、項目が無ければ「資料の構造からは置けない」と示す
- 参照（ref）の形は、§13 の項目は `<項目>/<キー>`（例 `programs/node:jisshi/e008`）、記録は `records/<台帳>/<行のキー>`、計画の記載は `<plan キー>/<タブ id>/<ブロックの種類>/<そのタブでのそのブロックの種類の番号>/<項目か行の番号>`（番号は1から。例 `plan:sogo6/mokuhyo/table/1/2` は sogo6 の「施策と目標」のタブの1つめの表の2行目「保育所等待機児童数(件)」）

### 13.2 論点の候補の比べ方（issues）

DESIGN.md ADR-16・ADR-19 による。どの比べ方も、比べた事実と出典だけを示す。理由・評価・どうすべきかは書かない。

| 比べ方 | 比べるもの | 候補にする条件 |
| --- | --- | --- |
| 予定の変更 | 事柄の記録の、同じ事柄の行。施設の記録の、同じ施設・同じ面の行 | 種類が変更の行がある。または、種類が予定の行の対象の時期が、資料の日付のあとの予定の行と違う |
| 留保のその後 | やりとりの記録の答えのうち種類が留保の行と、同じ点（point）の、そのあとの記録 | 留保の答えがある。そのあとの日付に同じ点のやりとりの記録か事柄の記録があれば並べ、無ければ「記録に無い」とする。中身が合っているかは比べない |
| 繰り返し問われている点 | やりとりの記録と質疑の記録の問いの行の点 | 同じ点の問いが、2つ以上の会議にある。議員ごとには数えない（不変の制約6） |
| 問われていない区分 | やりとりの記録と質疑の記録の問いの行のロジックモデルの区分 | テーマの問いの行を区分ごとに数え、すべての区分の数を、一般質問と質疑に分けて並べる。0件の区分があれば、その区分を示す |
| 問われていない点 | テーマの定義の kind 事柄・記載の値と、やりとりの記録と質疑の記録と審査報告の記録（§15.10）の問いの行の点 | 値のうち、問いの行の点に一度も無いもの。その値を about に持つ構造にしていない記載、point に持つ事柄の記録、upper か lower に持つつながりの記録の行の資料（意見募集の結果を含む）を並べる |
| つながりの記録に無い目的 | つながりの記録 | 目的と手段の行で、目的の側にだけ現れ、手段の側に現れない記載がある（その記載を手段とする、さらに上の目的の記録が無い）。「資料に無い」ではなく「つながりの記録に無い」と書く |
| 役割のその後 | 施設の記録の、役割の行と状態の行 | 役割の行（例 指定避難所）がある施設に、そのあとの日付の状態の行（休園・閉園・移行など）がある。その役割について、状態の行のあとの日付の記録（同じ施設の役割の行、同じ地区の施設の同じ役割の行）があれば並べ、無ければ「記録に無い」とする |
| 計画と予算 | 実施計画の事業と附表 | 附表の事業に当たる実施計画の事業が無い（記載なし）、実施計画の事業に当たる附表の事業が無い、または実施年度にその年度があるのに附表に無い |

- 候補の refs には、比べた項目の layer を付ける。記録（未確認）の行から作った候補は、statement の頭に「記録（未確認）による」と書く
- statement の形（DESIGN.md ADR-25。判定シート S5-1 の #64〜69 で決めた言い方）：
  - 日付は「2025年3月10日」「2025年3月」と書く（項目の date の欄は YYYY-MM-DD のまま）。会議の名前と資料の名前は §13.4 による
  - 予定の変更「<事柄>は、<資料の日付>の<資料>では<対象の時期>（<種類>）、<資料の日付>の<資料>では<対象の時期>（<種類>）」。変更の行に理由の引用があれば、そのあとに「。変更理由として「<引用>」」
  - 留保のその後「<日付>の答弁（<役職>）では、<点>について、時期や内容を今後決めるとされた。その後の記載として、<日付>の<資料>がある」。無ければ「その後の記載は未記録」
  - 繰り返し問われている点「「<点>」は、<会議の一覧>で質問されている」
  - 問われていない区分「記録した質問（一般質問N問・議案質疑N件、<最初の会議>〜<最後の会議>）を内容により分類すると、一般質問は課題N件、投入（予算・人員）N件、活動N件、手続きN件、結果（施設・定員等）N件、成果N件、めざす姿N件（全N件）、議案質疑は課題N件、…（全N件）」。区分のかっこ書きは最初に出る所にだけ付ける
  - 問われていない点「「<値>」は、記録した質問（一般質問N問・議案質疑N件、<最初の会議>〜<最後の会議>）では取り上げられていない。この事項の記載がある資料：<資料の一覧>」
  - 問われていない点の委員長の報告（2026-11-15 の5つめ、8つめに改めた）：テーマの審査報告の記録（§15.10）が1報告以上あるときは、比べた範囲を「記録した質問（一般質問N問・議案質疑N件、<最初の会議>〜<最後の会議>）と委員長の報告（N件、<最初の会議>〜<最後の会議>）」とする。前のかっこの会議はやりとりの記録と質疑の記録のまとまりの会議、後のかっこの N は審査報告の記録の報告（question）の数で、会議は報告の会議（どちらも §13.4 の会議の名前）。1つの期間にまとめると、一般質問も委員長の報告の最初の会議から記録しているように読めるため、期間を分ける（依頼者の決定）。審査報告の記録が無いテーマは、いまのとおり書く（「と委員長の報告（…）」を書かない）。画面・持ち込み用の資料・MCP は、この文をそのまま出す。問われていない区分の範囲には入れない（審査報告の記録は区分（stage）を持たないため。§15.10）
  - 審査報告の記録は、比べ方のうち問われていない点にだけ入れる。繰り返し問われている点・留保のその後・問われていない区分には入れない（委員長の要約には、問いの回と区分が原典に無いため。§15.10。2026-11-15 の9つめ、依頼者の決定）。枠組みの表の「議会での質問・答弁の記録数」には入れた（§13.4 の waku の gikai）
  - つながりの記録に無い目的「「<記載の見出し>」を手段とする上位の目的との関係は、未記録」
  - 役割のその後「<施設>は、<資料の日付>の<資料>で<役割>。<資料の日付>の<資料>では<状態>（<種類>）。その後の記載として、<日付>の<資料>がある」。無ければ「その後の記載は未記録」
  - 計画と予算「<附表の事業>は実施計画に当たる事業が無い（記載なし）」「<実施計画の事業>は実施年度に令和N年度があるが、令和N年度の附表に当たる事業が無い」
- 問われていない区分と問われていない点の statement には、比べた範囲を書く。テーマの問い（§12 の kind 問い）のうち、やりとりの記録の無い問いがあれば、そのあとに「テーマ「<テーマの名前>」の一般質問として選定したN問のうち、N問は未記録」と書く。議論すべきだったか、問わなかったことの良し悪しは書かない（DESIGN.md ADR-12）
- scope：比べた行の点の views が1つの見方に決まる候補と、計画と予算の候補は、その見方のキー。ほかはテーマ自体
- 問いと事項の対応（§15.12）を置いたあとの比べ方（DESIGN.md ADR-39。N4 で道具に入れる。それまではこの節のいまの決まりのまま）：
  - 問われていない区分は出さない（DESIGN.md ADR-39 の6）
  - 問われていない点は、題材に選んだ問い・質疑・報告（テーマの kind 問い・質疑・報告の値）の全部に、それを question に持つ問いと事項の対応の行（rejected を除く）がある題材でだけ出す（§11 の taio_missing.tsv にそのテーマの行が無い題材。DESIGN.md ADR-39 の3）。比べるのは、テーマの kind 事柄・記載の値と、その題材の問い・質疑・報告を question に持つ行の point で、値のうち point に一度も無いものを候補にする。全部に行の無い題材では、この比べ方の候補を作らない
  - 繰り返し問われている点は、問いと事項の対応の行から出す。テーマの問い・質疑（iq と sq。いまの決まりと同じく、委員長の報告 rp は入れない）を question に持つ行で、同じ point の行が2つ以上の会議にあるもの。議員ごとには数えない（不変の制約6）
  - 留保のその後と予定の変更は、いまある行（やりとりの記録・質疑の記録の答えの kind 留保の行、事柄の記録・施設の記録の行）から出し続ける（DESIGN.md ADR-39 の5、判断事項55・56）
  - statement の文の形の改め（比べた範囲の書き方など）は、N4 で見本を依頼者に見せて決める

### 13.3 項目の欄

どの項目にも `layer` と `url` を付ける（§13）。値の無い欄は空文字か空の配列とし、推定で埋めない。

| 項目 | 欄 |
| --- | --- |
| plans | key（plan・lin のキー）・series・edition・name・start_fy・end_fy・posted（計画の meta の posted を原文のまま。例「令和7年3月策定・令和8年6月一部改正」。計画の策定・改正の日はこの文でしか分からないため）・url |
| policies | key・kind（「分野」か「基本施策」）・no・name・desc・source（原典のページ）・posted（その計画の meta の posted を原文のまま）・url |
| programs | key・plan・field_no・field_name・name・desc・years・cost（label・amount・unit）・source・posted（その計画の meta の posted を原文のまま）・url・policy（その事業を views に持つ基本施策の node キー。無ければ空） |
| budget | key（fh のキー）・program（当たる事業の node キー）・category（附表の台帳の区分）・name・desc・kan・kubun・amount・unit（千円）・dept・page・url |
| council | from・to・to_label・method・date・kind（sp か bq）・speaker（議員・当局・議長・その他）・role・scene・excerpt・url |
| exchanges | meeting_id・meeting・date・n（問いの番号）・question（iq のキー）・member（mb のキー・名前・議席）・titles（議会だよりの見出しの並び。title・theme・issue（号）・n（議会だよりの問番号）。§13.4）・titles_chosen（titles をやりとりの記録の bq で選んだか）・turns（sid・side（問い・答え）・speaker・role・excerpt・url・target・target_text の並び。target・target_text は、その発言を sid に持つやりとりの記録の行の値（§15.2。DESIGN.md ADR-34 の10）。行が無ければ空）・mentions（この問いの中の council の from） |
| bills | key・meeting_id・meeting・date・no・kind・title・committee・result・method（gian.json の議案の値）・debates（date・member（mb のキー・名前・議席）・stance・sid・url の並び。審議の記録の討論（kind が debate）のうち、bills にこの議案を含むもの）・url・kessan（kind が「決算」の議案だけ。ほかは空の辞書。fiscal_year（題の字から取った決算の年度。YYYY）・decided_meeting_id・decided_meeting（議決の会議の id と名前）・vote_date（採決の日。採決の区切りが無ければ空）・proposals（提案の説明の区切りごとに date・role・sid・url）・steps（質疑・委員長の報告・討論の区切りごとに kind（「質疑」「委員長の報告」「討論」）・date・member（mb のキー・名前・議席）・committee（委員長の報告の委員会の名前）・nbills（その区切りの bills の数）・stance（討論の賛否。入力に値があるときだけ）・sid・url。日付と会議録の順。kind が質疑と委員長の報告の行は rows も持つ（§13.4）））（DESIGN.md ADR-37 の経過、2026-11-14 の2つめ） |
| docs | id・category・title・fiscal_year・date・pages・check・text_layers（原典の文字・OCR の下書きのどれがあるか）・url・original_url と archived（町のサイトに載らなくなった資料の、町の元の url と保存版の保存日。ほかは空。§13.4） |
| records | yaritori・shitsugi・katei・kotogara・tsunagari・kisai・shisetsu・hokoku の8つ。それぞれ §15 の行の列と、資料の url・layer。kisai は kind（事実・見通し・評価・要望）と target（対象の時期）を含む（§15.6。DESIGN.md ADR-36・ADR-37）。kotogara と kisai は suji（項目の番号）と suji_key（項目のキー `suji:<資料の id>/<suji>`。suji が空なら空）を含む。katei・kotogara・tsunagari・kisai・shisetsu の行は shurui（資料の種類。§12.4 に当たる資料なら shurui、当たらなければ空）を含む（DESIGN.md ADR-37 の2・5）。yaritori は問いの単位、shitsugi は質疑の単位、hokoku は報告の単位にまとめ、問いと質疑に member（mb のキー・名前・議席）を持たせる |
| records.taio | 行ごとに question・kind（「一般質問」「議案質疑」「委員長の報告」。question の接頭辞 iq・sq・rp による）・point・hani（§15.12 の字のまま）・ranges（hani を範囲ごとに分けたもの。sid（sp のキー）・paras（段落の番号の並び）・url（`#sid=<sid>&p=<最初の段落>`））・bills・bq・status・layer・date（question の発言の日）・meeting_id・meeting（§13.4 の会議の名前）・member（iq と sq は mb のキー・名前・議席。rp は空）・committee（rp だけ。審議の記録の報告の区切りの committee。ほかは空）・title（議会だよりの見出し。無ければ通告の題か議案の題。§13.4）・title_src（「議会だより」「通告の題」「議案の題」のどれか。title が空なら空）・url（question の発言。`#sid=<sid>`）。範囲の段落の本文をこのデータに持つか、画面と MCP が lock の版の会議録から読むかは、N4 で決める（どちらでも、本文はリポジトリに入れない。不変の制約9） |
| hits.council | kind（「問い」「質疑」「議会だより」）・meeting_id・meeting・date・n・question（iq・sq・bq のキー）・member（mb のキー・名前・議席）・bills（質疑の対象の議案の gi キー）・titles（審議の記録の topics のうちその問番号のもの。議会だよりと会議録の両方を、src で分ける。議会だよりの問いはその題名）・words（一致した語と回数）・from（語が最初に一致した発言の sp のキー。題名だけで一致したときは問いの最初の発言。議会だよりの問いは bq のキー）・excerpt（その発言から）・first_sid・url |
| hits.docs | doc・title・category・fiscal_year・date（資料の日付。並べるため）・page・words・text_layer（「原典の文字」か「OCR の下書き」）・excerpt・unexpected・url |
| sheets | view（見方のキー。テーマ自体はテーマの id）・view_kind（「事業」「期の計画」「施設」「地区」「組織」「枠の要素」「テーマ」）・name（見方の名前）・kadai（課題の記載）・cost（事業費と予算）・desc（事業の説明）・vision（めざす姿）・tsunagari・kotogara・shisetsu・katei・asked（やりとりの記録と質疑の記録への参照と、問いの行の区分ごとの数）。どれも、項目への参照（ref）・text か value・source・url・layer の並び。asked は、問いと質疑のまとまりごとに1項目とし、value を区分ごとの問いの行の数（7つの区分。0も書く）とする |
| issues | type（13.2 の比べ方）・scope（「見方」か「テーマ」）・view（scope が見方のときの見方のキー）・statement・refs（比べた項目への参照・text か value・url・layer の並び）・layer |
| names | sources（records・council・issues の refs に出る資料のキーごとの、§13.4 の資料の名前）・facilities（records.shisetsu に出る施設ごとの、ref/shisetsu.tsv の name と district）・views（テーマの定義の views と kind 施設・地区・組織の value に出る見方のキーごとの名前。事業と期の計画は {name}、施設は {name, district}（ref/shisetsu.tsv）、地区と組織は {name, aliases}（参照表の name と、「;」で区切った aliases の並び）、枠組みの要素は {name, waku}（ref/waku.tsv の要素の name と、枠組みの名前））・bills（審査報告の記録の bill に出る議案ごとの、gian.json の議案の題（title）を字のまま。§17.1 の審査報告の記録の行の議案の欄に使う。2026-11-15 の MCP の確かめ）。sources には waku の source も入れる（doc か pt のキーのときだけ。法令の条項は入れない）。layer と url は付けない |
| waku | key（`waku:<枠組みの id>`）・name（枠組みの名前。ref/waku.tsv の n が0の行）・source（出典のキー）・url・note（画面・持ち込み用の資料・MCP には出さない）・elements（要素ごとに view（`waku:<枠組みの id>/<n>`）・n・name・note（同じく出さない）・points（その要素を views に持つテーマの点の名前。テーマの定義の順）・source（要素の行の出典。空もある）・shiryo（その要素に当たる資料の種類（ref/shiryo.tsv の waku がその要素の行の shurui）の並び）・rec（資料の種類（shiryo の shurui）ごとの、記録の行のある資料の日付の年（YYYY）の並び）・gikai（points の点を point に持つ、テーマのやりとりの記録と質疑の記録と審査報告の記録の確定した行の数。2026-11-15 の9つめに審査報告の記録を入れた）の並び）・nendo（要素の shiryo が1つでもある枠組みだけ。ほかは空の配列。資料の年度ごとに fiscal_year（YYYY）と elements（要素ごとに n と docs（その年度の、その要素に当たる資料ごとに doc（`doc:<id>`）・date（資料の日付）・suji（項目のキーの並び。資料の本文の中の位置の順）・nosuji（その資料の、suji が空の記録の行の数））の並び））の並び）・layer |
| shiryo | shurui・match・tsukuru・konkyo・atesaki・outou・waku・source・note（ref/shiryo.tsv の字のまま） |
| suji | key（`suji:<資料の id>/<suji>`）・doc（`doc:<資料の id>`）・n（suji の数）・shurui・url（資料の url）・rows（項目の行の並び。ledger（kotogara か kisai）・ref（`records/<台帳>/<行のキー>`）・point（kotogara は point、kisai は about。空もある）・kind・target・quote・source・source_date・page・pos（引用が本文のどこにあるか。ページの中の、§4 の正規化のあとの字の位置。見つからなければ -1）・layer）・bun（項目の文の並び。同じ文を2つ以上の行に記録したとき（引用が同じか、1つの行の引用がほかの行の引用に含まれるとき）は1つにまとめる。文ごとに quote（含むほうの行の引用）・kind（含むほうの行の記載の種類。事柄の記録は「事実」）・points（まとめた行ごとの point と kind の並び。行の並びの順）・refs（まとめた行の ref）・layer（まとめた行がすべて確定なら確定、ほかは記録（未確認）））・layer |
| chizu | taikei（key（`tk:<体系の id>`）・name（ref/taikei.tsv の n が0の行の name）・source・url）・years（年度の並び。西暦の年度（4月〜翌3月）の数）・elements（要素ごとに view（`tk:<体系の id>/<n>`）・n・oya（親の要素の n。いちばん上は null）・depth（階層の深さ。いちばん上が1）・name・source・url・points（その要素を views に持つ事項の名前の並び）・under（その要素の下の要素（子・孫…）の points の名前を重ねずに数えた数）・waku（列 waku に枠組みがある要素だけ。key（`waku:<枠組みの id>`）・name（枠組みの名前）・elements（枠組みの要素ごとに n・name・points（その要素の points のうち、views にその枠組みの要素の waku キーがあるもの）））・counts（points の事項の counts を年度ごとに足したもの））・points（テーマの kind 事柄・記載の値ごとに name・kind・elements（その事項を views に持つ要素の n の並び）・waku（その事項の views の枠組みの要素ごとに key（`waku:<枠組みの id>/<n>`）・name（枠組みの名前）・n・element（要素の名前））・an（体系の要素への対応が案のとき true）・counts）・soto（体系のどの要素も views に持たない事項の名前の並び）・katei（年度の字 → 過程の記録の段階（step と name）の並び）・mita（年度の字 → kind 問い・質疑・報告ごとの [題材に選んだ数, 記録が済んだ数]。題材に選んだものが無い kind は入れない）・gikai（年度の字 → 議会の側の状態。nai（記録した範囲に無い）・mi（まだ見ていない）・nashi（題材の問いが無い））。counts は、年度の字（YYYY。年度の無いものは空の字）→ [町の資料の記載の行の数, 議会の記録の行の数] で、どちらも0の年度は入れない。kind 体系の無いテーマでは、chizu は空のオブジェクト（DESIGN.md ADR-38） |
| youten | seishiki（正式な名前の並び。§14.2 の overview の「正式な名前」と同じ選び方で、テーマ全体について。名前ごとに name・source・url・layer）・dankai（検討の段階。過程の記録の step の順の後ろから3つ。§14.2 の overview の「いまの段階」と同じ。段階ごとに §15.5 の行の欄と url・layer）・kawatta（最近変わった記載。選び方は N4 で見本を依頼者に見せて決める。決まるまでは空の配列）。layer と url は欄の中の項目ごとに付け、youten 自体には付けない |
| nendo | 年度ごとに fiscal_year（予算・決算の対象の年度。西暦の年度の YYYY）・fushime（節目の並び。§13.4 の順。節目ごとに name（節目の名前）・items（type（「議案」「資料」「一般質問」「議案質疑」「委員長の報告」「討論」「議決」のどれか）・key（gi・doc・iq・sq・rp・sp のキー）・name（議案の題・資料の名前・議会だよりの見出しなど）・date（出来事のあった日。資料は資料の日付）・meeting（会議の名前。資料は空）・points（当たる事項の名前の並び。§13.4）・url・layer の並び））の並び。年度の並びは古い順。layer と url は items ごとに付け、年度と節目には付けない |
| theme_questions | テーマの定義（§12）の kind 問いの行の数（数だけ。layer と url は付けない） |
| chushin | 題材の中心の見方のキー（テーマの定義の kind 名前の行の note の「中心の見方：<キー>」。無ければ空。layer と url は付けない）。テーマ自体の見方の要点（§14・§16.1）に出す |

- hits.council の単位は3つとする。一般質問の問い（turns の問番号の単位。exchanges に無いもの）、議案の質疑のまとまり（テーマの質疑に無く、council の発言を含まないもの）、議会だよりの問い（council に無いもの）。委員長報告・提案説明・討論など、問いと答えの形でない発言は入れない
- 議会だよりの問いは、題名・問い・答えの題名・答えの順に探し、最初に一致した欄から抜粋する。date は号の公表日とし、meeting_id・meeting・first_sid は空、member の議席は空とする
- excerpt は、テーマの語か照合の語が一致した箇所を中心に切り出す。どの語も一致しない発言（問いの中の当局の答えなど）は、発言の頭から切り出す
- 議員は、問いの単位で member（キー・名前・議席）として持つ。行ごとに名前を繰り返さない。画面と出力での見せ方は DESIGN.md ADR-12 の決まりによる

### 13.4 項目の作り方

テーマのノートのデータは `tools/build_theme.py` が作る。先に記録の台帳の検査（§11 のテーマの定義・施設の参照表・記録の台帳）をかけ、誤りがあれば作らない。出典の url の無い項目が1つでもあれば作らない（§13.1 の、source の無い課題のブロックの項目は、作らずに件数を表示する）。

- plans：系譜表（ref/lineage.tsv）のテーマの系列の行。plan のある行は、key を plan、url を計画のページ、posted を計画の meta の posted とする。plan の無い行（前の期）は、key を lin、url を系譜表の source の PDF のページとし、posted は空
- policies・programs：計画の programs の事業（key がテーマの kind 施策・事業）。policies の kind は、desc に「めざす姿:」で始まる行があれば分野、無ければ基本施策（§13.1 のめざす姿と同じ見分け方）。source は計画の原典の PDF（計画の JSON の sources の1つめ）。事業ごとのページは計画の JSON に無いので付けない。posted は、その計画の meta の posted（無ければ空）
- budget：附表の台帳の confirmed の行のうち、to がテーマの事業のもの。category は note の「メモ：区分：<区分>」。url は附表の原典の PDF にページを付けたもの
- council：言及の台帳（mention・relink）の confirmed の行のうち、to がテーマの plans の key のもの。会議録の言及の scene は審議の記録の場面（どの場面にも入らない発言は「範囲外」）。議会だよりの言及は、date を号の公表日（pub_date）、scene を「議会だより」とし、speaker は問いの欄（title・question_text）なら議員、答えの欄（answer_title・answers）なら当局
- exchanges：問いの単位は、審議の記録の turns の問番号（機械の値。やりとりの記録の n とは違うことがある）。question は、その問番号の最初の q の発言。titles は DESIGN.md ADR-28 による。やりとりの記録にその問いの行（rejected を除く）があり bq が入っていれば、その bq の議会だよりの問い（questions.json の title・theme・issue・q_num）とし、titles_chosen を true にする。bq の議員が問いの議員と違えば作らない。bq が無ければ、審議の記録の topics のうちその質問の議会だよりのものを問番号の順にすべてとし、titles_chosen を false にする。会議録の言及（sp）を含む問いと、テーマの問いから作る。議会だよりの言及（bq）からは作らない（議会だよりの問いと会議録の問いのつなぎを、問いごとに確かめていないため。暫定で、あとで決める。DESIGN.md 判断事項25）
- bills：結果と採決の方法は gian.json（§15.7）。date は採決の日（審議の記録の採決。無ければ会議の日）。debates は、審議の記録の討論のうち bills にその議案を含むもの。審議の記録は、議案の会議（gi の会議）の区切りと、gian.json のその議案の decidedIn（議決の会議）が別の会議ならその会議の区切りの両方を見る（議案の番号は年の通し番号で、議決の会議の区切りの bills の同じ番号は同じ議案とする。2026-11-14 の2つめ。それまでは議案の会議の区切りだけを見ていたため、12月の定例会で議決した9月の決算の議案は、date が9月の会議の日で、討論が空だった）
- bills の kessan（DESIGN.md ADR-37 の経過、2026-11-14 の2つめ）：kind が「決算」の議案について作る。fiscal_year は、題（§4 の正規化のあと）の「令和N年度」「平成N年度」（元年は1）を西暦の年度にしたもの。取れなければ空。どの会計の決算かは、人がテーマの定義の kind 議案に足したことで決まり、題の字では決めない。proposals は議案の会議の区切りのうち kind が proposal で bills にその議案を含むもの（役職だけ。名前は持たない）。steps は、議案の会議と議決の会議の区切りのうち kind が shitsugi・report・debate で bills にその議案を含むものを、(日付、区切りの最初の sid) の順に並べたもの。vote_date は、同じ会議の区切りのうち kind が vote で bills にその議案を含むものの日付（最も早いもの）。stance は入力の値のまま（無ければ空）。proposals の行には paras を持つ（2026-11-15。DESIGN.md ADR-37 の経過）：テーマの records の kotogara と kisai のうち、source がその発言（`sp:<sid>`）の行を、発言の本文の段落（入力の本文の改行で分けたもの。引用が本文のどこにあるかで道具が決める）ごとにまとめたもの。段落ごとに p（段落の番号。1から）と rows（ledger・ref・point（kotogara は point、kisai は about）・kind（kotogara の行は「事実」）・quote・layer。本文の中の位置の順）。構造にしていない記載のうち about が空で source がその発言の行（status が rejected でないもの）は、テーマの records には入らないが、同じ段落にテーマの records の行があるときだけ、その段落の rows に入れる（段落の文を全部出すため。ほかの会計の段落の行は入れない）。行が無ければ空。steps の kind が質疑の行には rows を持つ：テーマの records の shitsugi のうち、question が `sq:<その区切りの最初の sid>` の行（row の順。row・side・sid・speaker・round・quote・point・layer）。行が無ければ空。steps の kind が委員長の報告の行にも rows を持つ（2026-11-15 の5つめ）：テーマの records の hokoku（§15.10）のうち、question が `rp:<その区切りの最初の sid>` で、bill がその議案の key の行（row の順。row・side・sid・speaker・quote・point・layer・p。speaker は台帳の字のまま）。同じ報告のほかの議案の行（一般会計の決算など）は入れない。行が無ければ空。p は画面の段落の番号（1から）で、道具が報告の発言の本文と行から求める（2026-11-15 の6つめ。本文は画面に持たないため。不変の制約9）：row の順に見て、1行目を1とし、次のどれかのとき前の行の p に1を足す。(1) side か speaker が前の行と違う。(2) 問いの行で、前の行も問いの行であり、報告の発言の本文（§4 の正規化のあと）で、前の行の引用の終わりからこの行の引用の始まりまでの間に「。」があるか、前の行の引用が「。」で終わる（別の文の問いや意見。同じ文の中の項目の並びや「…のか、」「…は」のつながりは続ける）。(3) 答えの行で、前の行も答えの行であり、answers（答えている問い）が前の行と違う。引用が本文に無い行は止める。この切り方は審査報告の記録の行だけに当て、質疑の記録の rows と提案の説明の paras には当てない
- docs：text_layers は、「原典の文字」（data/text か data/text_raw がある）と「OCR の下書き」（data/ocr がある）のある方
- 出典の url：hino-town-docs の台帳の note に「取得元：Webアーカイブの保存版（保存日時、保存版の url）」がある資料は、すべての項目の url の欄を保存版の url にする（ページの指定はそのまま。shiga-hino-plans の計画の原典で同じ url のものも同じ）。docs の項目には original_url と archived を入れる。note の書き方が読めない、保存版の元の url が台帳の url と違う、同じ url の計画の原典と sha256 が違うときは作らない（DESIGN.md ADR-29）
- records：テーマの行は、katei は theme の列がテーマのもの、kotogara は point がテーマの kind 事柄の値のもの、tsunagari は upper か lower がテーマの kind 記載の値のもの、kisai は about がテーマの kind 事柄か記載の値のもの（about が空の行は §15.6 の決まりで決める）、shisetsu は facility がテーマの kind 施設の値のもの、hokoku は question がテーマの kind 報告の値のもの。やりとりの記録と質疑の記録は、問い（question）の単位にまとめ、meeting_id・meeting・date（question の発言の日）・member と、行（rows）を持つ。審査報告の記録は、報告（question）の単位にまとめ、meeting_id・meeting・date（question の発言の日）と、行（rows）を持つ。ほかの台帳は行の並び。どの行にも資料の url と layer（confirmed は確定、candidate は記録（未確認））を付ける。rejected と、記録しない文の台帳（§15.9）は入れない
- ledgers：§13 の台帳と参照表（審査報告の記録・議案と回の台帳・○の行と附表の台帳・役職と課の参照表を含む。DESIGN.md ADR-34 の10）に、系譜表（plans を作るため）、別名辞書（言及の台帳を作ったときの参照表）、記録しない文の台帳（検査に使うため）を入れる
- hits・sheets：§13 と §13.1・§13.3 の決まりによる
- issues の予定の変更：対象の時期は、元号と年の数で比べる（「令和10年度」と「令和10年4月」はどちらも令和10とする。表記の読み替えはせず、字の並びの「令和N年」「平成N年」などから取り出す。取り出せない行は比べない）。施設の記録は、施設・面・値（value）が同じ行どうしで比べる（同じ施設の「休園」と「開設」の時期を比べないため）。statement には、最初の予定の行と、年の数が前の予定の行と変わった予定の行と、変更の行を書き、refs には比べた予定と変更の行をすべて入れる
- issues の留保のその後：候補は、問い（と質疑のまとまり）と点の組ごとに1つ。そのあとの記録は、同じ点の、やりとりの記録と質疑の記録の問い（日付が後のもの）と、事柄の記録の行。statement には一番早いものを書き、ほかは「（ほかN件）」とする
- issues の役割のその後：状態の行は、役割の行（一番早いもの）より後の日付のもの。statement には一番早い状態の行を書く。同じ地区は ref/shisetsu.tsv の district で見る。district が空の施設は、どの地区にも数えない
- issues の計画と予算：「その年度の附表」は lock の版にある附表とする。附表の事業のうち記載なしのものは、テーマの事業に当たらないので、テーマの候補にしない
- issues の「日付が後」：月だけの日付（広報ひのなど）は、その月が比べる日付の月より後のときに後とする（同じ月は後にしない）
- issues の statement の資料の名前：町の公開資料は「」で囲んだ題名、計画は計画の名前、会議録の発言は「<会議の名前>の<役職>の発言」（議員は「議員の発言」とし、議席や名前を書かない）、議会だよりは「議会だより第N号」、議案は「<会議の名前>の<番号>」。施設は ref/shisetsu.tsv の name
- 会議の名前：hino-council-search の会議の名前から「第N回」と「会議録」を除き、「（M月）」「（M月D日）」は「M月」とする（「令和7年第2回（3月）定例会会議録」→「令和7年3月定例会」、「令和7年第3回（5月14日）臨時会会議録」→「令和7年5月臨時会」）。「令和7年6月定例会議」「令和7年7月臨時会議」の形の名前はそのまま。定例会と定例会議は分けたままにする（令和7年6月から町の会議の名前が変わったため。DESIGN.md ADR-25）。statement のほか、records・exchanges・bills・hits の meeting の欄も同じ書き方にする
- waku：テーマの定義の kind 枠の値ごとに、ref/waku.tsv の行から作る。elements は n が1以上の行を n の順に全部（該当する事項の無い要素も）入れる。points は、テーマの kind 事柄・記載の行のうち views にその要素の waku キーがあるものの value。rec は、テーマの records の kotogara と kisai（rejected を除く。candidate を含む）のうち、point（kisai は about）が points のどれかで、資料の種類（shurui）が空でない行の、source_date の頭の4字（年）を、shurui ごとに重ねずに並べたもの。gikai は、テーマの records の yaritori と shitsugi と hokoku の行（問いと答えの両方）のうち layer が確定で point が points のどれかのものの数（2026-11-15 の9つめに hokoku を入れた。論点整理の事項のカードの「質問・答弁 N件」と同じく、記録の行を1件と数える。違いは、事項のカードは記録（未確認）の行も数え、1つの事項の数であること）。url は source のページの原典の url（法令を出典とする枠組みは空）。要素の source は ref/waku.tsv のその要素の行の source、shiryo は ref/shiryo.tsv の行のうち waku がその要素の見方のキーのものの shurui（行の順）。rec には、上の行に加えて、資料の種類が要素の shiryo のどれかである kotogara と kisai の行（point・about を問わない）の年も入れる
- waku の nendo：要素の shiryo が1つでもある枠組みについて、テーマの records の kotogara と kisai のうち、資料の種類がどれかの要素の shiryo に当たる行の資料（doc の id）を集め、hino-town-docs の data/sources.tsv のその資料の fiscal_year（資料の年度）ごとにまとめる。年度の並びは古い順。年度ごとの elements は、枠組みの要素を n の順に全部（その年度の資料の無い要素も、docs を空にして）入れる。docs は資料の id の順、date はその資料の記録の行の source_date のうち最も早いもの、suji はその資料の項目（§13.4 の suji）のキーを、項目の最初の行の引用の位置（ページ、ページの中の位置）の順に並べたもの、nosuji はその資料の記録の行のうち suji が空の行の数。fiscal_year の無い資料は入れず、tools/build_theme.py が件数を表示する
- waku の nendo の議案（DESIGN.md ADR-37 の経過、2026-11-14 の2つめ）：枠組み「決算の認定までの流れ」（`waku:kessan-nintei`）の要素3・4・5 には、議案を置く。要素の番号はこの決まりで持つ（参照表に列を足さないため）。年度ごとの要素3・4・5 に gian（その年度の決算の議案の gi キーの並び。テーマの bills のうち kessan の fiscal_year がその年度のもの。無ければ空の配列）を入れ、ほかの要素には gian を入れない。nendo の年度は、資料の年度と、テーマの決算の議案の年度を合わせたもの（議案だけの年度もある）
- shiryo：ref/shiryo.tsv の行のうち、match がテーマの docs の id か、records の行の資料の id に当たるもの（行の順）
- suji：テーマの records の kotogara と kisai のうち suji が空でない行を、(資料の id, suji) ごとにまとめる。rows の並びは、引用が資料の本文（data/text。無ければ data/text_raw）のどこにあるかの順（ページ、ページの中の位置の順。位置が同じか見つからないときは ledger、行のキーの順）。項目の並びは資料の id、suji の数の順。bun は、rows を並びの順に見て、引用（§4 の正規化のあと）がほかの行の引用と同じか、ほかの行の引用に含まれる行を、含むほう（同じなら先の行）にまとめたもの。並びは含むほうの行の位置の順
- chizu（DESIGN.md ADR-38）：テーマの定義の kind 体系の値の体系について、ref/taikei.tsv の行から作る。kind 体系の無いテーマでは空のオブジェクトにする
  - elements は n が1以上の行を n の順に全部（事項の無い要素も）入れる。points は、テーマの kind 事柄・記載の行のうち views にその要素の tk キーがあるものの value（テーマの定義の順）。要素の列 waku に枠組みがあるときは、その枠組みの要素（ref/waku.tsv の n が1以上の行）を n の順に全部 waku.elements に入れ、points を、views にある枠組みの要素の番号の小さい順に並べ替える（どの枠組みの要素も views に持たない事項は、そのあとにテーマの定義の順）
  - points の an は、その事項の行の note に「体系の要素への対応：案」があるとき true（§12）
  - 数え方（見本の数え方と同じ。2026-11-15）：やりとりの記録・質疑の記録・審査報告の記録の行（rejected を除く。テーマの問いに限らない）のうち point が事項の名前のものを、議会の記録の行として、sid の発言の日の年度に数える。事柄の記録（point）と構造にしていない記載（about）の行（rejected を除く）のうち、事項の名前のものは、資料（source）が会議録の発言（sp）でなければ町の資料の記載の行として source_date の年度に数え、sp なら、同じ事項・同じ発言の行が上の3つの台帳か、先に数えた事柄・記載の行にあれば数えず、無ければ議会の記録の行として発言の日の年度に数える。年度は、日付の年と月から、4月〜翌3月で決める。月の無い日付は年度の無いものとする
  - 要素の counts は、その要素の points の事項の counts を年度ごとに足したもの（1つの事項を2つの要素に置いたときは、どちらの要素にも数える）
  - katei は、テーマの過程の記録（rejected を除く）の段階を、from（空なら to）の年度ごとに step の順に並べたもの。年度の取れない段階は空の字の年度に入れる
  - mita は、テーマの定義の kind 問い・質疑・報告の値ごとに、値の sid の発言の日の年度に数える。記録が済んだものは、その値を question に持つ行（rejected を除く）が、やりとりの記録・質疑の記録・審査報告の記録にあるもの
  - gikai は、years の年度ごとに、mita のその年度の数が無いか0なら nashi、題材に選んだものが全部記録済みなら nai、ほかは mi とする。町の資料の記載の側は、資料の中を全部読んだかを台帳に持っていないので、状態を分けない（DESIGN.md ADR-38 の5）
  - years は、points の counts と katei と mita に出る年度（空の字を除く）のうち、最も古い年度から最も新しい年度までの続いた並び
  - taikei と elements の url は source のページの原典の url
- names：sources は、records の source・sid・upper_ref・lower_ref・sources と、審査報告の記録の bill（§17.1 の議案の名前に使う。2026-11-15 の5つめ）と、council の from と、issues の refs と、waku の source（doc か pt のキーのとき）に出る資料のキーごとに、上の資料の名前を入れる。facilities は、records.shisetsu の facility ごとに ref/shisetsu.tsv の name と district を入れる。bills は、審査報告の記録の bill に出る議案ごとに、gian.json のその議案の title を字のまま入れる（題材の kind 議案に無い議案（一般会計の決算など）も入れる。bills の項目には入れない。2026-11-15 の MCP の確かめ）
- records.taio（DESIGN.md ADR-39 の7）：問いと事項の対応（§15.12）の行のうち、status が rejected でなく、point がテーマの kind 事柄・記載の値のもの。行の順は question → point。date・meeting_id・meeting・member・committee は、question の発言と、審議の記録のその区切りから取る（member は exchanges と同じ形）。title は、bq があればその議会だよりの問いの title（title_src は「議会だより」）。iq で bq が無ければ、審議の記録の一般質問の区切りの questions のうち、start の発言が question の発言であるものの title（「通告の題」）。sq と rp は、bills の議案の gian.json の title を「、」で並べたもの（「議案の題」）。取れなければ空にし、`tools/build_theme.py` が件数を表示する
  - あわせて、テーマに選んだ問い・質疑・報告（テーマの定義の kind 問い・質疑・報告）を question に持つ行のうち、point がほかのテーマの事項のものも入れ、そのテーマの名前を添える（other_theme）。2つのテーマに選んだ問いで、片方のテーマの事項にだけ当たる組が、もう片方のテーマのデータから消えないようにするため（2026-11-16 の台帳では、公共施設で3組、地域のあり方で6組）。件数（§13 の数え方）には、この行も数える
- chizu の数の改め（DESIGN.md ADR-39 の9。N4 で道具に入れる。それまでは上の数え方のまま）：counts の議会の側を、行の数から問いの単位の件数に改める。事項の counts の議会の側は、その事項を point に持つ問いと事項の対応の行（rejected を除く。テーマの問いに限らない）の question の数を、question の発言の日の年度に数える。要素の counts の議会の側は、その要素の points の事項の行の question を、重ねずに数える。町の資料の記載の側は、いまのとおり行の数とする。mita の「記録が済んだもの」は、その値を question に持つ問いと事項の対応の行（rejected を除く）があるものとする。会議録の発言を出典にした事柄の記録と記載の行（いまの数え方では、議会の記録の行として数えている）を、改めたあとの議会の側に入れるかは、まだ決めていない
- youten（DESIGN.md ADR-39 の7）：seishiki と dankai は、§14.2 の overview の「正式な名前」と「いまの段階」の選び方を、テーマ全体の見方に当てて作る。kawatta は、N4 で選び方を決めるまで空の配列とする
- nendo（DESIGN.md ADR-39 の7）：対象の年度と、出来事のあった日を分けて持つ
  - 対象の年度：議案は、題（§4 の正規化のあと）の「令和N年度」「平成N年度」（元年は1）を西暦の年度にしたもの（bills の kessan の fiscal_year と同じ取り方）。取れない議案は置かず、`tools/build_theme.py` が件数を表示する。資料は、hino-town-docs の data/sources.tsv の fiscal_year（waku の nendo と同じ）。一般質問は、question の発言の日の年度（4月〜翌3月）
  - 年度：テーマの kind 議案のうち、gian.json の kind が予算か決算の議案の、対象の年度を古い順に並べたもの
  - 節目は、DESIGN.md ADR-39 の7 の並びのとおり、次の順に置く。どの節目にも、対象の年度がその年度のものを置く（(9) だけは次の年度）。(1) 当初予算：gian.json の kind が予算で、題に「補正予算」の字が無い議案。(2) 補正予算：kind が予算で、題に「補正予算」の字がある議案。(3) 年度の間の一般質問と定期監査：テーマの kind 問いのうち、発言の日がその年度の中のもの。テーマの資料と記録の行の資料のうち、資料の種類（§12.4）が定期監査の報告のもの。(4) 決算の提出と説明：kind が決算の議案と、その bills の kessan の proposals。(5) 決算審査の意見書：資料の種類が決算審査の意見書の資料。(6) 質疑：(4) の議案の kessan の steps のうち質疑。(7) 委員長の報告と討論：同じく委員長の報告と討論。(8) 認定：(4) の議案の議決（kessan の vote_date と、bills の result・method）。(9) 次の当初予算：対象の年度が次の年度の、(1) と同じ議案
  - (1)・(2)・(9) の議案には、その議案を bills に持つ問いと事項の対応の行の question（議案質疑・委員長の報告）と、bills の debates（討論）と、議決（bills の result・method・date）を続けて置く
  - 当たる事項（points）：議案・議案質疑・委員長の報告は、その議案を bills に持つ問いと事項の対応の行の point。一般質問は、その問いを question に持つ行の point。資料と提案の説明は、テーマの records の kotogara と kisai のうち、source がその資料のページかその発言の行の point（kisai は about）。討論と議決には付けない（討論は記録しない。§15.7）。どれも、テーマの kind 事柄・記載の値の行だけ
  - 提案の説明は、発言の全体を1つの項目として置く。議案ごとの範囲を持つかは、DESIGN.md 判断事項58 で決める
  - 節目に当たらない議案（条例・契約など）と、題材の外の議案を年度のページに置くかは、N4 で見本を依頼者に見せて決める

## 14. MCP の道具

生成AIに、題材のデータと原文を読ませる道具。14.1 は DESIGN.md ADR-39 の9 の形で、N4（DESIGN.md §5）で作る。14.2 は、N4 で 14.1 に置き換えるまでの、いまの道具である。ほかの節で「§14 の overview」などと書いているものは、14.2 の道具を指す。

### 14.1 ADR-39 の形の道具（N4 で作る）

DESIGN.md ADR-39 の9 による。比べで作った C の形（docs/kurabe-mcp-2026-11-15.md §1）を土台にする。道具のファイルの名前と起動のしかたは、N4 で決める。

- 形：MCP（Model Context Protocol）の stdio のサーバー。標準ライブラリだけで作る。JSON-RPC 2.0（1行に1つ）で、`initialize`・`tools/list`・`tools/call`・`ping` に答える（§14.2 と同じ）
- 題材：1つのサーバーで全部の題材を扱い、題材を道具の引数 theme（テーマの id）で受ける。§14.2 のように、題材と見方をサーバーの起動のときに決めない
- 読むだけ：何も書かない（呼び出しの記録を除く）。ネットワークを使わない。どの道具にも、読むだけの印（tools/list の annotations で readOnlyHint を true、openWorldHint を false）を付ける
- 読むもの：build/theme/<theme>.json（§13）、ref/themes.tsv、lock の版の入力の会議録の発言と審議の記録（hino-council-search）、計画の原典の文字（shiga-hino-plans）、町の資料の原典の文字（hino-town-docs）
- 取る順：題材の一覧（themes）→ 目次（outline）→ 事項（point）とする。原文は read_question・read_doc で読み、語から探すのは search_minutes・search_docs、題材の定義は theme、年度のページは fiscal_year で取る。この順を、サーバーの説明（initialize の instructions）に書く
- 返す量：どの道具も、1回に返す文は12,000字までとする。超えるときは切り、返す文の終わりに、続きの取り方（引数 offset に渡す値と、残りの件数か字数）を書く。offset は、一覧を返す道具では何件目から（0から）、本文を返す道具では何字目から（0から）とする
- 引数：どの引数にも説明（inputSchema の properties の description）を付ける。必須の引数は inputSchema の required に書き、ほかは省けることと、省いたときの値を説明に書く。決まりに合わない引数（無い題材・事項・id・年度）には、その旨を返し、推定で近いものを返さない（§14.2 と同じ）
- 数：議会の記録の数は、問いの単位の件数（一般質問N問・議案質疑N件・委員長の報告N件）で返す（§13）。記録の行の数は返さない。DESIGN.md ADR-38 の決定1 のうち「地図を MCP の全体像の頭に出す」は outline の目次に、決定5 の数え方（行の数）はこの数え方に改める（DESIGN.md ADR-39 の9）
- 【未確認】の印：問いと事項の対応（records.taio）と、町の資料の記載（事柄の記録と記載）の、candidate の行に付ける（CLAUDE.md 不変の制約2、DESIGN.md ADR-39 の10）。印が指すのは、問い・質疑・報告と事項の対応や、記載の分類で、引いた原文ではない。原文は、道具が原典と照らしたものである。このことを、サーバーの説明と、印を付けることのある道具の説明（tools/list の description）と、印を付けた文を返すときの返す文の頭に書く
- 対応の無いことの言い分け（DESIGN.md ADR-39 の3）：題材に選んだ問い・質疑・報告のうち、問いと事項の対応の行が1つも無いもの（§11 の taio_missing.tsv と同じ）は「事項との対応を付けていない」と返す。対応を付けた問い・質疑・報告のどれにも、その事項の行が無いことは「対応を付けた範囲に無い」と返す。2つを分けて書き、どちらも「取り上げていない」とは書かない
- 文：返す文は、決まった文とデータの項目と原文だけで作る。評価や結論を書かない。評価で数える語の一覧（docs/eval-shisaku1.md §7）を道具に入れない（§14.2 と同じ）。原文は字を変えずに返し、発言・ページごとに出典の url を付ける
- 序列化しない（CLAUDE.md 不変の制約6）：議員を件数で並べたり比べたりする文を返さない。議員の名前は、問いの単位で「質問者」として返す
- 呼び出しの記録：§14.2 と同じ（日時・道具の名前・引数・返した文の字数。返した中身は書かない）

| 道具 | 引数（＊は必須） | 返すもの |
| --- | --- | --- |
| themes | なし | 題材ごとに、id・名前、題材に選んだ一般質問・議案質疑・委員長の報告・議案・資料・事項の数、事項との対応を付けていない問い・質疑・報告の数。最初に呼ぶ道具であることを説明に書く |
| outline | theme＊（題材の id）・section（「soto」で体系の外の事項を全部返す。省ける）・offset（省くと0） | 頭に題材の要点（§13 の youten：正式な名前、検討の段階、最近変わった記載）。続けて、分類の体系（§12.5）の要素の順に、事項の名前と、事項ごとの数（問い・質疑・報告の件数と、町の資料の記載の行の数。年度ごと）。体系の無い題材では、事項の名前の一覧に数を付ける。事項との対応を付けていない問い・質疑・報告の数。数の無いことは取り上げられていないことを意味しないこと |
| point | theme＊・name＊（事項の名前。outline か theme が返す字のまま）・detail（「brief」か「full」。省くと brief。full は町の資料の記載の全部の行）・offset（省くと0） | 目次での置き場所。いまの町の説明（町の資料のいちばん新しい記載の原文と出典）。これまでの記載と答弁の値（町の資料の記載と、会議録の発言を出典にした事柄の記録の値を、日付順）。当たる問い・質疑・報告の一覧（問いと事項の対応の行ごとに、日付・会議・質問者（報告は委員会）・議会だよりの見出し（無ければ通告の題・議案の題）・id・範囲（hani）・【未確認】の印）。つながりの記録と施設の記録のうち、その事項にかかわる行の言い回し（原文と出典）。題材に選んだ問い・質疑・報告に「事項との対応を付けていない」ものがあれば、その数 |
| theme | theme＊・section（「questions」「bills」「docs」「points」のどれか1つ。省くと全部） | 題材の定義：題材に選んだ一般質問・議案質疑・委員長の報告の一覧（日付・会議・質問者・議会だよりの見出し・id・url と、対応を付けた事項の名前か「事項との対応を付けていない」）、議案の一覧（題・id）、資料の一覧（名前・日付・id・url）、事項の名前の一覧 |
| search_minutes | query＊（空白で区切った語。すべてを含む発言を返す）・theme（付けると、その題材に選んだ問い・質疑・報告の発言を先に並べる）・from・to（YYYY-MM-DD）・limit・offset | 会議録の発言の、日付・会議・場面・発言者・前後の抜粋・sid・url。語は NFKC にそろえ、空白と改行を除いて比べる |
| read_question | id＊（iq・sq・rp のキーか、sp のキー）・point（id が iq・sq・rp のときだけ。その事項の範囲（hani）の段落だけを返す）・part・from_sid・to_sid・context・offset・max_chars（12,000字まで） | 一般質問の問い・議案質疑・委員長の報告のやりとりを、発言の順に原文で。発言ごとに発言者・sid・url を付ける。point を付けたときは、範囲の段落ごとに段落の番号と url（`#sid=<sid>&p=<段落>`）を付ける |
| search_docs | query＊・theme＊・doc（資料を1つに絞る。省ける）・limit・offset | 題材の資料（町の資料と計画）のページの、資料の名前・日付・ページ・抜粋・id・url |
| read_doc | id＊（`doc:<id>/<ページ>` か `pt:<id>/<名前>/<ページ>`）・offset・max_chars（12,000字まで） | 資料の1ページの原典の文字と url |
| fiscal_year | theme＊・year（予算・決算の対象の年度。西暦の年度の4桁。省くと年度の一覧）・offset | year を省いたとき：年度のページのある年度（§13 の nendo）の一覧と、年度ごとの節目の数。year を付けたとき：その年度の節目（§13.4 の順）ごとに、議案・資料・一般質問・議案質疑・委員長の報告・討論・議決の、出来事のあった日・会議・題か名前・id・url と、当たる事項の名前。対象の年度と出来事のあった日を分けて書く |

- 引数ごとの既定の値と上限（limit・max_chars など）は、比べで作った C（作業の場所の mcp_c.py。docs/kurabe-mcp-2026-11-15.md §1）の値を土台に、N4 で決める
- 道具の名前 fiscal_year は、§13 のデータの fiscal_year（予算・決算の対象の年度。4月〜翌3月）と同じ語とし、出来事のあった日の年と分ける

### 14.2 N4 で置き換えるまでの、いまの道具 `tools/mcp_ronten.py`

生成AIに、テーマのノートのデータ（§13）を読ませる道具（DESIGN.md ADR-13・ADR-27）。読むだけで、何も書かない（呼び出しの記録を除く）。2026-10-30 に、試作で確かめた形（docs/eval-shisaku1.md §7）に改めた。N4 で 14.1 の道具に置き換える（DESIGN.md ADR-39 の9）。

- 形：MCP（Model Context Protocol）の stdio のサーバー。標準ライブラリだけで作る。JSON-RPC 2.0（1行に1つ）で、`initialize`・`tools/list`・`tools/call`・`ping` に答える
- 起動：`python3 -B tools/mcp_ronten.py <theme> <見方のキー> [--log <jsonl>]`。1つのサーバーが1つの見方を扱う。見方のキーにテーマの id を渡すと、テーマ全体を扱う
- 読むもの：`build/theme/<theme>.json`（§13）、`ref/themes.tsv`（テーマの語）、lock の版の hino-council-search の `public/data/index/<年>.json`（speeches が読む会議録の本文）だけ。ネットワークを使わない
- 記載の書き方：持ち込み用の資料（§17.1）と同じ「［資料の日付］資料の名前：欄：値。「引用」（出典：url）」とし、記録（未確認）の行には【未確認】を付ける。過程の記録の行、照合結果の文の出典、町の資料に記載なしの書き方も §17.1 による。どの記載にも id（`kotogara:3`・`yaritori:<問いのキー>/<行>`・`issue:2` など）を付け、fetch で取れるようにする
- キーワード検索の結果（hits）は返さない（DESIGN.md ADR-26 と同じ理由）
- 記録した質問・質疑の行には、対象の字（target_text。§15.2）を発言の字のまま付けて返す（DESIGN.md ADR-34 の10）
- 枠組みと項目（DESIGN.md ADR-37 の7）：overview に節「分野の枠組みと資料の種類」を置き、枠組みの表（枠組みごとに出典と、要素ごとの番号・名前・該当する事項・資料別の記載年・議会での質問・答弁の記録数。§17.1 の枠組みの表と同じ）と「資料の種類と根拠法令」（shiryo の行）を書く。要素に資料の種類が当たる枠組み（§12.4 の waku）は、続けて節「<枠組みの名前>（年度ごと）」に、年度ごと・要素ごとに、その要素に当たる資料の名前と資料の日付と項目の id（`suji:<資料の id>/<suji>`）か、議案（§16.1 の「議案を置く枠組みの要素」。持ち込み用の資料と同じ書き方）を並べる（どちらも無い要素は §16.4 の決まった文）。枠組みの要素に当たらない資料の種類は、節「<資料の種類>（資料ごと）」に、資料ごとに資料の名前と資料の日付と項目の id を並べる。項目は fetch の id `suji:<資料の id>/<suji>` で、項目の段落（§17.1 の項目の段落の形）と、項目の置き場所（「<枠組みの名前>：<年度>：要素<n> <要素の名前>」か「<資料の種類>」）を返す。項目のある事柄と記載の行の記載には、欄「項目」に `suji:` の id を書く（DESIGN.md ADR-37 の経過、2026-11-14。それまでの「同じ項目の記載」の一覧は、この2つの節に替えた）
- 論点の地図（DESIGN.md ADR-38 の1）：overview の頭（書き方の説明と、いちばん新しい記載の日付の次）に節「論点の地図」を置き、持ち込み用の資料の論点の地図（§17.2）と同じ文を書く。分類の体系の要素の順に、事項の名前と、年度ごとの数・状態を書き、見た範囲の行と読み方を付ける。事項が無い要素は「事項なし」と書く。事項の名前は topic で取れる名前のまま書く。テーマに kind 体系が無ければ（chizu が空なら）節を置かない
- 審査報告の記録（§15.10）は、記録した質疑と同じ形で返し、委員長の報告からの記録であることを欄の名前で示す（DESIGN.md ADR-34 の10）
- 審査報告の記録の返し方（2026-11-15 の5つめ）：行の id は `hokoku:<報告のキー>/<行>`、報告ごとの全行は fetch の `hokoku:<報告のキー>`。記載の種類（search の kind）は「委員長の報告」。行の書き方は持ち込み用の資料（§17.1）と同じ。overview の議会の件数には、テーマに審査報告の記録があるときだけ「委員長の報告 N件」を足す。council の「項目ごとに記録した質問・質疑」に報告ごとの行（日付・会議・行の数）を足す。topic の「この事項についての質問・答弁」には入れ、「当局の答弁のうち新しいもの（原文）」には入れない（委員長がまとめた字で、当局の発言の字ではないため）。決算の認定までの流れの要素4 の文は §17.1 と同じ（委員長の報告の行は段落の番号 p ごとの箇条。2026-11-15 の7つめ）
- 事項の名前（2026-11-15 の MCP の確かめ）：topic は、テーマの定義の kind 事柄・記載の値（論点の地図の事項と同じ集まり）を、記録の有無にかかわらず受ける。MCP はこの値を ref/themes.tsv から読む。事柄の記録の行がある事項は、下の表のとおり返す。事柄の記録の行が無い事項は、記載の行（about がその事項の名前の構造にしていない記載）と、この事項についての質問・答弁（やりとりの記録・質疑の記録・審査報告の記録のうち point がその事項の名前の行。委員長の報告の行も入れる）を返す。どれも無い事項は、「記録が無い」と、論点の地図での置き場所（その事項を points に持つ体系の要素の名前を、いちばん上の要素から「：」でつないだもの。2つ以上は「、」で並べ、枠組みと対応の案の印（§17.2 の0 の<印>）を付ける。体系のどの要素にも無ければ「体系の外」。テーマに kind 体系が無ければ置き場所を書かない）を返す（それまでは、事柄の記録の行も記載の行も無い事項は「無い」のエラーにしていた。委員長の報告の行だけを持つ事項（介護の「多様な生きがいと居場所づくり」など）が、論点の地図に出るのに topic で取れなかった）
- overview の事項の一覧（2026-11-15 の MCP の確かめ）：節「事項」の最後に、事柄の記録の行も記載の行も無い事項を、行「事柄・記載の記録の無い事項（topic で取れる）：<名前>（質問・答弁 N件）、…」で並べる（質問・答弁の行も無い事項は「（記録なし）」）。N は、その事項を point に持つやりとりの記録・質疑の記録・審査報告の記録の行の数（記録（未確認）の行を含む。論点整理の事項のカードの「質問・答弁 N件」と同じ数え方）。これで、節「事項」の名前（ほかの見方の事項を含む）と節「記載の見出し」の名前（「（記載の名前なし）」を除く）を合わせた集まりは、テーマの定義の kind 事柄・記載の値と同じになり、テーマに kind 体系があれば論点の地図の事項の集まりとも同じになる
- 一般質問の数の言い分け（2026-11-15 の MCP の確かめ）：exchanges の数（関連する一般質問）と theme_questions（題材に選んだ問い）は、数えるものが違う。exchanges は、系列の計画への確定の言及を含む問いと、題材に選んだ問い（§12 の kind 問い）を、重ねずに並べたもの（§13.3）。overview の議会の件数は「関連する一般質問 N問（系列の計画への言及を含む問い A問と、題材に選んだ問い B問を、重ねずに数えた数。うち質問・答弁を項目ごとに記録した問い C問。ほかの問いの答弁は speeches で会議録の本文を読む）」と書く。A は exchanges のうち mentions のある問いの数、B は theme_questions、C は records.yaritori の問いの数。council の頭の文にも同じ内訳を書く。論点の地図の見た範囲の一般質問の数と、照合結果の文の「一般質問として選定したN問」は、B を年度ごとか全体で数えたもので、どちらも題材に選んだ問いの数である
- 道具の説明（tools/list の description）と返す文は、決まった文とデータの項目だけで作る。評価で数える語の一覧（docs/eval-shisaku1.md §7）を道具に入れない
- 呼び出しの記録：`--log` を渡したときは、呼び出しごとに、日時・道具の名前・引数・返した文の字数を1行ずつ書く。返した中身は書かない
- 引数が決まりに合わないとき（無い id・名前・比べ方）は、その旨を返し、推定で近いものを返さない

| 道具 | 引数 | 返すもの |
| --- | --- | --- |
| overview | なし | 頭に【未確認】と照合結果の意味、記載の書き方と欄「資料の種類」「記載の種類」「項目」の意味（§17.1）、取り込んだ資料のうちいちばん新しい記載の日付。続けて、テーマに kind 体系があるときは節「論点の地図」（§17.2 の論点の地図と同じ文。DESIGN.md ADR-38）。見方の要点（見方が事業のときは事業の要点（§17.2 の1と同じ）。期の計画のときは、計画の名前・期間・策定の年月（posted）・課題の記載の見出し。施設のときは、施設の名前・地区・いまの状態の行。地区のときは、地区の名前と、その地区の施設の名前。組織のときは、組織の名前とほかの表記。テーマ自体のときは、テーマの名前・系列の計画・中心の見方）。正式な名前（関連計画の名前と、つながりの記録の上位・下位の記載のうち計画・構想・提言で終わるもの）。目的（つながりの記録の「目的と手段」の上位の記載ごとに、資料の日付がいちばん新しい行の原文）。いまの段階（過程の記録の、step の順の後ろから3つ。§16.2 の並び）。事項（見方の範囲：その見方の事柄とテーマ全体の事柄。§16.2）・施設・記載の見出し・照合結果の比べ方の一覧と件数。事項の一覧のあとに、ほかの見方だけに属する事項があれば「ほかの見方の事項（topic で取れる）：<名前>（N件）」の行と、事柄・記載の記録の無い事項があれば「事柄・記載の記録の無い事項（topic で取れる）：<名前>（質問・答弁 N件）」の行（上の決まり）。議会の件数（上の一般質問の数の言い分け）。分野の枠組みと資料の種類（テーマに枠組みか資料の種類があるときだけ）。<枠組みの名前>（年度ごと）と<資料の種類>（資料ごと）（項目があるときだけ） |
| search | query（空白で区切った語）・kind（記載の種類。省ける）・limit（省くと20） | 記載の id・種類・抜粋（160字まで）。合う語の数の多い順、同じなら資料の日付順。語は NFKC にそろえ空白を除いて比べる |
| fetch | ids | 記載の全文。`yaritori:<問いのキー>`・`shitsugi:<キー>` は記録した質問・質疑の全行、`issue:<番号>` は照合結果と比べた記載、`suji:<資料の id>/<suji>` は項目の段落とその置き場所 |
| topic | name（事項（テーマの定義の kind 事柄・記載の値）・施設・記載の見出しの名前） | 事項：町の資料の最新の記載（§16.2 と同じ選び方。最新の日付の行が複数なら値を「／」でつなぎ、いまの町の説明はその行ごとに書く。町の資料の行が無いときは「町の資料に記載なし（会議録の発言 N 件）」）、いまの町の説明（その記載の原文）、当局の答弁のうち新しい3つ（原文）、記載の推移（資料の日付順。about がその事項の名前の記載の行を含む）、この事項についての質問・答弁。いまの町の説明が広報ひのの記載のときは、広報ひの以外でいちばん新しい町の資料の記載も並べ、時期や数字の書き方が違うときは両方を資料の日付とともに示すことを書く（DESIGN.md ADR-14・ADR-27）。施設・記載の見出し：その記載を資料の日付順に。事柄の記録の行が無い事項：記載の行と、この事項についての質問・答弁。どれも無ければ「記録が無い」と論点の地図での置き場所（上の決まり） |
| council | from_date・to_date（YYYY-MM-DD。省ける） | 頭の文に、一般質問の数の内訳（上の言い分け。絞ったときも全体の数）。関連する一般質問（日付・会議・質問者・議会だよりの見出し。見出しの示し方は §17.1）と関係議案（議決結果・採決方法・討論）、項目ごとに記録した質問・質疑の一覧 |
| speeches | exchange（council が返す `exchange:<番号>`） | その一般質問の会議録の本文のうち、テーマの語（ref/themes.tsv の kind 語）のある発言の全文（質問か答弁か・発言者・url）。頭に、資料そのもので項目ごとの記録ではないことを書く |
| issues | type（比べ方。省ける） | 省いたとき：照合結果の id と文の一覧（文の後ろに比べた記載の出典。§17.1）。指定したとき：その比べ方の照合結果と比べた記載（§17.1 と同じ書き方。問われていない点は記録の節と件数） |
| links | なし | つながりの記録の全行、過程の記録（step の順）、総合計画のめざす姿と計画に掲げる課題（課題は §17.1 の書き方で、資料の日付と計画の名前を付ける） |

## 15. 記録の台帳 `records/`

資料の文を引いて、議会でのやりとり（一般質問と議案の質疑）、委員会の審査報告（§15.10、DESIGN.md ADR-34 の7）、補正予算の提案理由で言われた財源（§15.11、DESIGN.md ADR-35）、政策の過程、事柄の時点、記載どうしのつながり、構造にしていない記載、施設の役割と状態を記録する台帳（DESIGN.md ADR-16・ADR-19・ADR-21・ADR-23）。やりとりの記録と質疑の記録で記録しない文と、その理由も台帳に置く（§15.9、ADR-24）。2026-11-16 から、議会の記録（一般質問のやりとり、議案質疑、委員長の報告）は、問いと事項の対応（§15.12）で持つ（DESIGN.md ADR-39）。

### 15.1 共通の決まり

- 形は §1 による。どの台帳にも、status（candidate・confirmed・rejected）・reviewer・date・note の列を、この順で最後に置く
- 生成AIと機械は candidate だけを作る。人は行ごとに判定し、引用・種類・参照などを直してから confirmed にしてよい。直したときは note に書く。却下は rejected にして note に理由を書く。抜き取りでまとめて確定しない（§6 のまとめて確定を使わない）
- note の頭には、下書きの作り方を「下書き：<日付>・<モデルの名前>（<プロンプトの版>）」の形で書く（例「下書き：2026-11-04・Opus 5.5（プロンプトの版なし）」。2026-11-04 より前の行の「生成AI」はそのまま）。見直しを通した行は、続けて「見直し：<モデルの名前>」を書く。confirmed の行は、判定の出どころを「判定：行ごと（判定シート X）」か「判定：二者一致・抜き取り（判定シート X）」の形で書く（CLAUDE.md 不変の制約11、DESIGN.md ADR-31 の3・9）。2026-11-04 以前の confirmed の行は、判定シートの番号が note にあるものをそのまま「行ごと」とみなし、無くても検査で止めない。問いと事項の対応（§15.12）のうち、いまの台帳からまとめ直した行は、note の頭を「下書き：」ではなく「まとめ直し：」とする（§15.12）
- DESIGN.md ADR-34 より前に確定した行（やりとりの記録・質疑の記録）に target・target_text を足したときは、note に「対象：判定シート X」の形で、対象を判定したシートを書く。この注の無い既存の確定した行は、対象をまだ見ていない行として扱う。ADR-34 のあとに下書きする行は、判定の出どころ（「判定：…（判定シート X）」）が target・target_text も含む。target・target_text は、根拠の行として CLAUDE.md 不変の制約11 の (4) で通す（確定済みの行に足すときも同じ。DESIGN.md ADR-34 の1・11）
- 資料（source）は、§2 の sp・bq・doc・pt・gi のキーで書く。計画の記載の参照（`plan:<id>/<tab>/<type>/<n>/<item>`、§13.1）は、計画の JSON の項目を指すため（つながりの記録の upper_ref・lower_ref、テーマの定義の source）にだけ使い、引用のある行の source にしない。計画の JSON の文は、画面のために平易に書き直したものがあり、原典の文とは限らないため（shiga-hino-plans PLAN_SCHEMA §8・§10、DESIGN.md ADR-22）。doc のうち、§2 で書かないとした資料（定例記者会見の掲載ページ）は、source・sources に使わない
- 引用（quote）は、資料の本文から原文のまま、200字まで（不変の制約9）。照合のしかた：sp は lock の版の発言の本文、bq は議会だよりの問いと答えの本文、doc はそのページの原典の文字（hino-town-docs の data/text/ か data/text_raw/ の、そのページの部分）、pt はそのページの原典の文字（shiga-hino-plans の data/text/ か data/text_raw/ の、そのページの部分）。data/text/ は既定の取り出し、data/text_raw/ は PDF の中で書かれた順の取り出しで、どちらも原典の文字である（hino-town-docs DOCS_SCHEMA.md §5.1、shiga-hino-plans PLAN_SCHEMA §10.1）。どちらか一方にあればよい。data/text_raw/ だけにある引用は、段や文字の枠の順が入れ替わることがあるため、判定のときに原典のページの画像で文の続きを確かめる。どれも §4 の正規化を通して、引用が本文にあること。原典の文字が data/text/ にも data/text_raw/ にも無い資料（hino-town-docs の台帳の check が image のもの）は、校正済みの読みができるまで、記録の台帳の source・sources に書かない（§11 の記録の台帳の検査で止まる。OCR の下書きは照らし合わせに使わない。hino-town-docs DOCS_SCHEMA.md §9）。原典の文字はあるが、そのページの文字が無いか少ないページ（check が partial の資料の一部のページなど）からは、校正済みの読みができるまで引用しない（その行は candidate のまま置けるが、confirmed にしない）
- 資料の日付（source_date）は YYYY-MM-DD か YYYY-MM。DESIGN.md ADR-19 の時点の取り方による。広報ひのは発行月（YYYY-MM）。監査等の結果（hino-town-docs の区分 kansa）は公表の日（告示の文に書かれた日付）とし、監査を行った日は対象の時期であって資料の日付にしない（ADR-19 の、資料の日付と対象の時期を分ける決まりの当てはめ）
- 台帳の行には、議員の名前の列を置かない。問いのキー（iq）と質疑のキー（sq）から、入力の審議の記録で議員が引けるため（同じことを2か所に写さない）。評価や良し悪しは書かない。議員ごとの件数は作らない（DESIGN.md ADR-12 の画面と出力の決まり）
- 計画の文を引く行は pt で書き、その版の原典の文字から引く。改正の前の版は、shiga-hino-plans が前の版の原典の文字を残している（PLAN_SCHEMA §10.3）。同じ PDF が hino-town-docs にもあるとき（例 doc:jigyo-youhosaihen-keikaku-202503）は、pt で引く。資料の日付は、その版の策定か改正の年月（原典の表紙などによる。分からなければ人が決め、note に根拠を書く）
- 広報ひのの引用に数字（日付・年度を含む）があるときは、判定するときに原典の PDF のページの画像と見比べる（ADR-14）
- 行の並びは、台帳ごとの行のキーの順（§1。row と step は数の順）
- 公開を確認できない資料（例 子育て支援施設の個別施設計画）は引かない。その資料の中身を述べた答弁などを資料（sp）として記録し、note にもとの資料の名前を書く

### 15.2 やりとりの記録 `records/yaritori.tsv`

一般質問の問いと答えを、議会でのやりとりの型で記録する（DESIGN.md ADR-16）。

2026-11-16 から、この台帳には新しい行を作らない（DESIGN.md ADR-39 の2）。いまある行は残し、問い×事項にまとめ直した対応は §15.12 に置く。答えの種類「留保」の行（§15.7 の質疑の記録の答えを含む）も、いまある行は残し、新しく作るかは DESIGN.md 判断事項55 で決める。

| 列 | 内容 | 例 |
| --- | --- | --- |
| question | 問い（§2 の iq） | `iq:0000008691_20251212_0229` |
| n | 問いの番号（その議員の一般質問の中の、何番目の問いか。人が決める。審議の記録の turns の問番号を候補として示し、議会だよりの問番号（bq の問番号）と、会議録の中の「２つ目の…」などの言い方で確かめる） | `1` |
| row | 問いの中の行の番号（1から） | `6` |
| side | 問い・答え | `問い` |
| sid | 引用した発言（§2 の sp） | `sp:0000008691_20251212_0233` |
| quote | 発言の本文からの引用 | `やはりそれでも285人の定員の新こども園を建てるのか、なぜそんなに大きい保育園を建てなければならないのか` |
| speaker | 問いは「議員」。答えは発言の役職のまま（例 町長・教育長・子ども支援課長） | `議員` |
| round | 質問の回。問いの番号（n）の中で人が決める：最初の問い、再質問1・再質問2… turns から機械で求めた値（最初の問い（q）、再質問1・再質問2…（rq の順））を候補として示す | `再質問1` |
| stage | 問いの行だけ：課題・投入・活動・手続き・結果・成果・めざす姿 のどれか。投入は予算・人員・体制、手続きは仕組み・ルール・計画の立て方を問うもの（kokyo P3-1a、2026-11-05）。答えの行は空 | `結果` |
| kind | 問いの行：「事実の確認」「数字・見込み」「方針・考え」「提案への考え」「住民意見・手続き」「時期・手順」「要望」「その他」のどれか。答えの行：「事実・数字」「方針・考え」「留保」「考えていない」「時期・手順」「その他」のどれか。「その他」のときは、補いを note に書く | `方針・考え` |
| answers | 答えの行だけ：答えている問いの行の row（2つ以上は「,」で区切る） | |
| target | 質疑の対象。発言が字で名指しした、元のデータにある行のキー（fh・hs・hj・hk・hz）。2つ以上は「,」で区切り、発言に出た順に並べる。問いの行にも答えの行にも書く。無ければ空（下の決まり） | |
| target_text | 対象の字。発言の字のまま、「種類:字」を半角の「;」で区切って並べる（下の決まり） | `款:２款総務費、１項総務管理費、５目財産管理費` |
| point | 点の名前。テーマの定義の kind 事柄か記載の値のどれか（事柄の記録・つながりの記録と同じ名前を使う）。当たる名前が無ければ空とし、note に理由を書く | `新こども園の定員` |
| bq | 問いの行だけ：この問いが議会だよりに載っているとき、その問いの bq キー（人が決める。council-dashboard の minutes_links.json の問いごとのリンクは候補として使う。同じ号・同じ議員の問1と問2が同じ発言を指すものがあり（2026-10-25 に、問1と問2の両方がある104まとまりのうち6）、問いごとのリンクが審議の記録の正しい問いに当たるかも確認していないため） | `bq:36/中西佳子/2` |
| bulletin | 議会だよりとの違い：載っている・載っていない・言い回しが違う のどれか。議会だよりが無い問いは空 | `載っていない` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (question, row)
- iq は、審議の記録の turns の問い（q）の最初の発言を指す（§2）。審議の記録の q と議会だよりの問いは一対一でないので、1つの iq の中に問いがいくつも入ることがある（審議の記録の上で、問2 が問1 の再質問の発言の途中から始まることがある。例 2025年6月の松田議員の問2）。turns の順の番号は、問いの中の回を表さないことがあるため、round は問いの番号の中で人が決める（DESIGN.md ADR-22）
- round は、議会の運び方の「再々質問まで」を当てはめない。一問一答の方式では再質問が何回も続くため、番号だけを書く。最初の問い・再質問・再々質問・要望の読み分けは、kind（要望）と画面で行う
- 1つの発言が2つ以上の点を問うときや答えるときは、点ごとに行を分ける（審議の記録の1つの発言が2つ以上の問いにまたがることがある。docs/review-2026-10-21.md §7.7）
- 試作1では、依頼者が選んだ問いの行を1行ずつ判定する
- target と target_text は、やりとりの記録（この節）・質疑の記録（§15.7）・審査報告の記録（§15.10）に置く。やりとりの記録に置くのは、一般質問で事業の進み具合や予算の使い方を問う発言（予算の執行の質疑）を、附表の事業や補正の行につなぐため（DESIGN.md ADR-34 の1）
- target の値は、附表の事業 fh、補正予算の回 hs、補正予算の概要の○の行と特別会計の主な内容の行 hj、款の行 hk、繰越明許費・債務負担行為・地方債の事項 hz に限る。予約したキー（bk・kk・kd・sk。§2）は、元のデータができるまで書かない
- hs は、発言が号か議案の題を名指ししたときだけ書く。「今回の補正」のような言い方は、bills で分かるので書かない
- 事業名が同じ回の○の行に当たれば hj だけを書き、附表の事業は○の行と附表の台帳（`links/hosei-fuhyo.tsv`）から引く。fh を書くのは、○の行に当たらず附表に当たるとき（当初予算の事業を聞いている発言）だけ。hj と fh の両方は書かない
- 見方のキー（node・plan・fa・dist・org）は target に書かない。事業・施設・期の計画との関係は、附表の台帳（`links/fuhyo.tsv`）と点の見方（`ref/themes.tsv` の views）から引く（DESIGN.md ADR-31 の2）
- 対象が無い行は target を空とし、note に理由を書かない（対象の無い問いが多いため）
- target_text の種類は、名（事業・事項の名前）・款（款項目節。発言の区切りのまま。例「款:２款総務費、１項総務管理費、５目財産管理費」）・頁（例「頁:23ページ」）・額（例「額:168万2,000円」）・源（財源の語）の5つ。字は、次の置き換えのほかは正規化しない。発言の字に半角の「;」「:」が出たときは、全角の「；」「：」に置き換えて書き、置き換えたことを note に書く（§11 の対象の形の検査は区切りの字だけを見るため。対象の照合の (3) は §4 の正規化のあとで比べるので、置き換えた字も発言の本文に当たる。2026-11-09 の決定、PR #17 の問い2）。キーに当たらない字（予算書のページ、まだ指す先の無い款項目節）も target_text に残す（DESIGN.md ADR-34 の2・8）

### 15.3 事柄の記録 `records/kotogara.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| point | 事柄の名前。テーマの定義の kind 事柄の値のどれか | `新こども園の開園時期` |
| source | 資料 | `doc:koho-no792-04/1` |
| source_date | 資料の日付 | `2026-07` |
| quote | 引用 | `開園時期：令和11年４月（予定）` |
| value | 事柄の値（引用の中の語をそのまま短く。対象の時期だけで足りるときと、会議録の発言（sp）の行は空でよい） | `２８５名`（定員の行の例） |
| target | 対象の時期（資料に書かれた表記のまま。無ければ空） | `令和11年４月` |
| kind | 済んだこと・いまのこと・予定・変更 のどれか | `予定` |
| prev | 変更のとき、前の値（資料に書かれた表記のまま） | `令和10年４月` |
| reason | 変更のとき、理由を書いた文の引用（無ければ空） | `施設の確実な整備と安全性・品質確保を優先する観点から、開園時期（当初：令和10年４月）を見直しました。` |
| yaritori | 資料が会議録の答えで、やりとりの記録にその行があるとき、その行への参照（`<question>/<row>`）。ほかは空 | |
| suji | 項目の番号（1からの整数か空）。同じ資料（doc の id）の同じ番号の行が1つの項目（構造にしていない記載の行を含む。DESIGN.md ADR-37 の2） | `1` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (point, source, quote)。テーマへの帰属と、出す見方は、テーマの定義の kind 事柄の行（theme・views）で決める（DESIGN.md ADR-31 の2）。かかわる事業は program の列ではなく views で持つ
- 施設の状態（開設・休園・閉園・移行など）は、この台帳ではなく施設の記録（§15.8）に記録する（DESIGN.md ADR-23）
- 会議録の答えは、やりとりの記録にあっても、事柄にかかわるものはこの台帳にも1行置く（yaritori の列でつなぐ）。議会と広報と計画の記載を、同じ表で資料の日付の順に見るため
- 会議録の発言を出典にした行（source が sp の行）は、いまある行を残し、新しく作るかは DESIGN.md 判断事項56 で決める（DESIGN.md ADR-39 の5。2026-11-16）
- value は、テーマのノートの画面で事柄の最新の記載を短く示すために使う。施設の記録の value（§15.8）と同じく資料の表記のまま書き、言い換えや単位の付け足しをしない。会議録の発言は話し言葉で、短く切ると意味が変わりやすいため、空でよい（2026-10-29 の依頼者の判断）
- kind の決め方は、資料の書き方による（「〜しました」は済んだこと、「〜しています」はいまのこと、「〜します」「（予定）」「〜をめどに」は予定、「当初〜」「見直しました」「延期」など前の予定を変えたと書いてあるものは変更）。書き方から決められないときは、note に書いて人が決める
- 監査委員の資料の事実は、対応づける事項（論点）が無いことを理由に落とさない。対応づける事項が無い事実の文は、構造にしていない記載（§15.6）に about を空にし、kind を事実として残す（DESIGN.md ADR-36・ADR-37）
- suji は、資料の中で項目を見分ける番号で、source が doc のページのキーの行に書く。項目は、決算審査の意見書の一般会計の意見に付いている ①②③… の1つ1つに当たる単位である。番号の無い所（介護保険特別会計のまとめ、定期監査の報告）では、項目の境目は、文を読んで人が決める。目安は2つ。原典の段落（PDF の字下げで確かめる。文字の層の改行だけでは、行がちょうど「。」で終わる所を決められない）と、要望の文（§15.6。多くの項目は、数や事情を述べて要望の文で終わる）。段落をまたいで前の文を受ける所（「このような中、」など）は1つの項目にしてよく、同じ段落の中で別のことへの求めに移る所（「他方、」など）は分けてよい。目安と違う切り方をした項目は、note に理由を書く。番号は資料の中だけで意味を持ち、年度の違う資料の間でそろえない。目安は、監査委員の資料の意見の部分を全部数えた結果による（docs/chosa-kansa-bunsho-2026-11-14.md。DESIGN.md ADR-37 の経過）。監査委員の資料では「意見の項目」と呼ぶ。項目の中の文の順は列に持たず、引用が資料の本文のどこにあるかで道具が決める（§13.4）。資料の種類の参照表（§12.4）に当たる資料（監査委員の資料）の行のうち、意見の部分（決算審査の意見書では、一般会計の意見と会計ごとのまとめ）の行は、suji を空にしない。意見の部分の外の行（決算審査の意見書の「歳入決算について」「歳出決算について」の説明の文など）は、項目に当たらないので suji を空にする（2026-11-15。全部数えたのは意見の部分だけ。docs/chosa-kansa-bunsho-2026-11-14.md）。confirmed で suji が空の行は、意見の部分かどうかを道具で見分けられないので、どちらも一覧に出す（§11）。項目の境目は人が判定する（DESIGN.md ADR-37 の2）
- 項目は、資料が何をどの順に記したかを残すもので、論点の構造（点と見方）を項目から作らない（DESIGN.md ADR-37 の1）

### 15.4 つながりの記録 `records/tsunagari.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| link | 目的と手段・もとにした のどちらか | `もとにした` |
| upper | 目的の側、またはもとにした側の記載。テーマの定義の kind 記載の値のどれか | `子育て環境の未来に向けての提言` |
| upper_ref | その記載の参照（資料のキーか計画の記載の参照。無ければ空） | `doc:shingi-youho-teigen/1` |
| lower | 手段の側、またはもとにされた側の記載。テーマの定義の kind 記載の値のどれか | `再編整備方針` |
| lower_ref | その記載の参照 | `doc:koho-no792-04/1` |
| source | つながりを書いた文のある資料 | `doc:koho-no792-04/1` |
| source_date | 資料の日付 | `2026-07` |
| quote | つながりを書いた文の引用（1つの文。2つの資料をまたがない） | `日野町幼児教育保育の在り方検討懇話会において、保護者、保育者、地域住民等からの意見を踏まえた「子育て環境の未来に向けての提言」を基に、` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (link, upper, lower, source)。テーマへの帰属は、テーマの定義の kind 記載の行で決める
- つながりは、1つの資料の文が書いているものだけを記録する。2つの資料の記載が似ている、同じ語を使っている、というだけでつながりを作らない
- 同じつながりを、別の資料が書いていれば、資料ごとに行を分ける（どの資料がいつそう書いたかが残る）

### 15.5 過程の記録 `records/katei.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| theme | テーマの id | `hoiku` |
| step | 段階の番号（テーマの中で、時の順に1から。期をまたいで通す） | `2` |
| cycle | 期ごとに繰り返す計画の期の名前（例「第9期」）。繰り返さないテーマは空 | `第9期` |
| name | 段階の名前（テーマごとに人が決める） | `懇話会の提言` |
| from | 始まりの日（YYYY-MM-DD か YYYY-MM。分からなければ空） | `2024-02` |
| to | 終わりの日（1日のものは from と同じ。続いているものは空） | `2024-02` |
| sources | 段階を示す資料のキーを「,」でつないだもの | `doc:shingi-youho-teigen/1` |
| quote | 段階の日付や中身を示す引用（sources の1つめから） | `令和６年２月` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (theme, step)
- theme の列を残す。段階の番号（step）がテーマの範囲の時の並びで、テーマを外すと並びの範囲を別に決める必要があるため（DESIGN.md ADR-31 の2）
- 段階の名前と区切り方は、テーマごとに決める（DESIGN.md ADR-19。政策の始まりと過程の現れ方はテーマによって違う）。決めた名前は、テーマの最初の行の note に書く
- 議会での議論は、過程の段階としては記録しない。画面で、過程の段階の期間と、やりとりの記録・議案の日付を並べて示す。ただし、議決が政策の過程そのものに当たるもの（期の計画の保険料を定める条例の改正など）は、議案とは別に段階として記録してよい。その段階の周知の資料（広報ひの）は、同じ行の sources に足す（kaigo、2026-11-05）
- 町長が町政や予算の方針を述べた発言は、段階を示す資料（sources）に書いてよい。この発言は次の3種類とし、`sp:<sid>` で引く。(1) 3月の定例会の初日の開会の挨拶。(2) 当初予算の提案理由の説明（3月の定例会の初日の、一般会計予算の議案の段に予算編成の方針がある）。(3) 町長の就任のあとの臨時会の開会の挨拶の中の所信。この3種類は、上の「議会での議論」（一般質問と議案の質疑のやりとり）に当たらないものとして扱う。会議録に「施政方針」の名の発言は無いので、文書と画面では「施政方針」をこれらの発言の名前に使わず、「町長が方針を述べた発言」と書く（2026-11-09、lock の版の会議録で確かめた。依頼者の決定）
- 題材の始まりを示す町長の一般質問への答弁は、依頼者が行を決めたときに限り、段階を示す資料（sources）に書いてよい（上の「議会での議論」を段階にしない決まりの例外。どの行かは依頼者が決める。chiiki の step 1、2026-11-10）
- 定例記者会見は、次第と資料の PDF を `doc:<id>/<ページ>` で段階を示す資料に書いてよい（掲載ページは書かない。§2）
- 町長が方針を述べた発言と記者会見を段階とするか、どの段階の資料とするか、段階の名前と区切り方は、テーマごとに依頼者が決める（上の段階の名前の決まりと、CLAUDE.md 不変の制約11 による）。会議録の発言は全文を写さず、引用は200字まで（§15.1）。1つの発言が長いので、引用は方針を述べた段から取る
- 前の期の評価の段階の cycle は、評価を行った期（次の期の計画の策定の中で行った評価なら、次の期）とする（kaigo、2026-11-05）
- 資料に日付の無い段階は from・to を空にし、答弁などからの読み（「来年度」など）は note に書く
- cycle は、介護保険事業計画のように期ごとに作り直す計画の題材で書く（DESIGN.md ADR-30）。前の期の評価から次の期の計画までを、1つのテーマの中で step の順に並べる。cycle のある行は、画面・持ち込み用の資料・MCP で、段階の名前の前に期を示す（「期：第9期。段階：…」）

### 15.6 構造にしていない記載 `records/kisai.tsv`

| 列 | 内容 | 例 |
| --- | --- | --- |
| title | 短い見出し（人が決める） | `ワークショップの開き方` |
| about | かかわる事柄か記載の名前。テーマの定義の kind 事柄か記載の値のどれか（無ければ空） | `適正な集団規模の確保` |
| source | 資料 | `doc:shingi-youho-teigen/5` |
| source_date | 資料の日付 | `2024-02` |
| quote | 引用 | |
| kind | 記載の種類。事実（数が無いか、対応づける事項（論点）が無い事実の文）・見通し（これから起きると資料の作成者が見込むことを記した文）・評価（資料の作成者の判断を記した文）・要望（相手に求めることを記した文）のどれか。監査委員の資料の行に付ける。ほかの行は空でよい（DESIGN.md ADR-36・ADR-37 の3） | `要望` |
| target | 対象の時期（資料に書かれた表記のまま。引用にその字が無いときは空。事柄の記録の target と同じ） | `令和６年度` |
| suji | 項目の番号（1からの整数か空。§15.3 と同じ。同じ資料の同じ番号の事柄の記録の行と、1つの項目になる） | `1` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (title, source)。テーマへの帰属は about の点（テーマの定義の kind 事柄・記載の行）で決める。about が空の行は、source の資料（doc のキーの id）がテーマの定義の kind 資料にあるテーマに属する（2026-11-04。合う事柄・記載の名前が無い行を、判定を変えずにテーマに残すため）。同じ title は1つの about を指す（§11 の検査）。1つの資料から同じ点に評価と要望の2行を書くときは、title を分ける
- 欄に分けず、出典つきの文として残す。分けられるものは、ほかの台帳に記録する
- about に、ほかの台帳の point・upper・lower と同じ名前を書くと、テーマのノートで、その事柄や記載の経緯として、ほかの台帳の行と資料の日付の順に並べられる（DESIGN.md ADR-21）
- 監査委員の資料（hino-town-docs の区分 kansa と、各会計決算審査意見書。資料の種類の参照表 §12.4 に当たる資料）は、意見の項目を単位に読む。数のある事実で、対応づける事項（論点）があるものは事柄の記録（§15.3）に、ほかの事実と見通し・評価・要望はこの台帳に書き、項目は suji の列で示す。1つの項目の行が違う事項にまたがってよい。項目は (資料の id, suji) で決まり、同じ点・同じ資料であることでは決めない（DESIGN.md ADR-36 の決定3 を ADR-37 の2 で改めた）
- kind は、項目（suji）の中の文の並びを読んで付ける。文末の字は目安とする。「〜と思われる」「〜が伺えた」「〜は評価すべき」は評価、「〜されたい」「〜お願いしたい」「〜期待する」は要望、「〜が予想される」「〜が懸念される」「〜が予測される」は見通し、「〜である」「〜であった」「〜となっている」で受ける点や数の無い文は事実。1つの文に理由と要望が入るときは、分けずに1行とし、要望とする。決められないときは空とし、note に書く
- 「〜必要がある」「〜必要である」「〜不可欠である」「〜重要である」「〜急務である」「〜が求められる」で終わる文は、文末だけで決めない。同じ項目で要望の文が続くときと、その文で段落が終わるときは、要望とする。あとに数や事情を述べる文が続くときは、文を読んで決め、決められないときは空とし、note に書く。先の年のことを述べていても、数や出来事を述べる文（「令和７年には…75歳以上となる」）は事実とする（docs/chosa-kansa-bunsho-2026-11-14.md）
- target は、引用にその字があるときだけ書く。同じ項目のほかの行（事実の文など）の字を写さない。対象の時期は、項目の事実の行から読む（DESIGN.md ADR-37）
- 対応づける事項（論点）が無い評価・要望・事実・見通しの文は、about を空にして残す（kind は文の種類のまま）
- 決算の議案の提案の説明のうち、代表監査委員の発言（決算審査の報告。本会議の会議録）は、source を sp にして、監査委員の資料と同じ分け方で書く（2026-11-15。DESIGN.md ADR-37 の経過）。数のある事実で、対応づける事項（論点）があるものは事柄の記録（§15.3）に、ほかの事実と見通し・評価・要望はこの台帳に kind を付けて書く。テーマにかかわる段落の文を、段落ごとに全部書く（要望の文だけを抜かない）。項目に当たる単位は発言の本文の段落で、道具が引用の位置から求める（§13.4 の bills の kessan の paras）。suji は空にする（suji は doc のページのキーの行に書く。§15.3）

### 15.7 質疑の記録 `records/shitsugi.tsv`

議案の質疑の問いと答えを、やりとりの記録（§15.2）と同じ型で記録する（DESIGN.md ADR-21）。

2026-11-16 から、この台帳には新しい行を作らない（DESIGN.md ADR-39 の2）。いまある行は残し、問い×事項にまとめ直した対応は §15.12 に置く。

| 列 | 内容 | 例 |
| --- | --- | --- |
| question | 質疑のまとまり（§2 の sq） | `sq:0000008942_20260305_0013` |
| n | 問いの番号（そのまとまりの中の、何番目の問いか。人が決める。審議の記録の turns の問番号を候補として示し、会議録の中の「２点目」などの言い方で確かめる） | `1` |
| row | まとまりの中の行の番号（1から） | `3` |
| bills | 質疑の対象の議案（§2 の gi。2つ以上は「,」で区切る）。審議の記録のそのまとまりの bills から機械で求める | `gi:0000008942/議第115号` |
| side | 問い・答え | `答え` |
| sid | 引用した発言（§2 の sp） | |
| quote | 発言の本文からの引用 | |
| speaker | 問いは「議員」。答えは発言の役職のまま | |
| round | 質問の回。§15.2 と同じく、問いの番号（n）の中で人が決め、turns から機械で求めた値を候補として示す | `最初の問い` |
| stage | 問いの行だけ：§15.2 と同じ | |
| kind | §15.2 と同じ値 | |
| answers | 答えの行だけ：§15.2 と同じ | |
| target | §15.2 と同じ | |
| target_text | §15.2 と同じ | |
| point | §15.2 と同じ | |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (question, row)
- 1つのまとまりの中に問いがいくつも入ることは、やりとりの記録と同じように起こりうる（審議の記録の turns の問番号は、一般質問と議案の質疑の両方にある。hino-council-search README）。そのため n と round は §15.2 と同じ決め方にする（DESIGN.md ADR-22）
- テーマの定義の kind 質疑で選んだまとまりだけを記録する。1つのまとまりがいくつもの事業や議案にまたがるときは、テーマにかかわる部分だけを記録し、note にそう書く
- 議会だよりとの対応（bq・bulletin）は置かない。議会だよりが質疑をどう載せているかを、まだ確認していないため
- 討論と採決は記録しない。審議の記録の討論（kind が debate の stance）と、gian.json の議案の結果（result・method）を、テーマのノートのデータの bills（§13 の debates・result・method）でそのまま示す。審議の記録の採決（kind が vote）にも result・method があり、lock 1af9baa の版では、gian.json の結果のある議案1,066のうち989で採決があり、値はすべて同じだった。77は審議の記録に採決が無い

### 15.8 施設の記録 `records/shisetsu.tsv`

施設ごとに、種類・運営・役割・状態・規模について、資料が何と書いたかを記録する（DESIGN.md ADR-23・ADR-32）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| facility | 施設（§2 の fa。ref/shisetsu.tsv にあるもの） | `fa:nishioji-yo` |
| aspect | 種類・運営・役割・状態・規模 のどれか | `状態` |
| value | 資料の表記のまま（短く。引用の中の語） | `休園` |
| source | 資料（§2 の sp・bq・doc・pt・gi） | `doc:koho-no788-05/1` |
| source_date | 資料の日付（§15.1） | `2026-03` |
| quote | 引用（§15.1） | `【休園する幼稚園】日野町立西大路幼稚園日野町立南比都佐幼稚園` |
| target | 対象の時期（資料の表記のまま。無ければ空） | `令和８年４月１日（水）～令和９年３月31日（水）` |
| kind | 済んだこと・いまのこと・予定・変更 のどれか（§15.3 と同じ決め方） | `予定` |
| prev | 変更のとき、前の値（資料の表記のまま） | |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (facility, aspect, source, quote)
- 種類は、幼稚園・保育所・認定こども園・小規模保育施設など、資料の表記による。運営は、直営・民営など、資料の表記による
- 役割は、資料に書かれたものだけを記録する（例 指定避難所）。推定で足さない
- 状態は、開設・休園・閉園・移行・跡地の使い方など、施設の状態の変わり方を書いた資料の文を記録する
- 規模は、延床面積・建築年度・構造・耐震・棟数など、施設の大きさや造りを書いた資料の値を記録する（value は資料の表記のまま。例 `1,278㎡`、`H8`。DESIGN.md ADR-32）
- 1つの引用が2つ以上の施設を書いているときは、施設ごとに行を分ける（引用は同じ）
- 議員の発言（sp）も資料にしてよい。町の資料と議員の発言の区別は、source のキーと、審議の記録の役職で分かる
- テーマの定義の kind 施設で選んだ施設について記録する

参照表 `ref/shisetsu.tsv`（系譜表・別名辞書と同じ参照表。人が根拠つきで決める。エージェントが自分の判断で行を足したり変えたりしない）：

| 列 | 内容 | 例 |
| --- | --- | --- |
| key | `fa:<英小文字・数字・ハイフン>` | `fa:kaneka` |
| name | いまの名前（資料の表記） | `みらいしゃくなげ保育園` |
| aliases | 前の名前と、その時期（「名前（時期）」を「;」で区切る。時期は資料の表記） | `日野幼稚園鎌掛分園（平成10年〜）;保育所あおぞら園鎌掛分園（平成28年〜）` |
| district | 地区（地区の参照表 §12.1 の name のどれか。日野・東桜谷・西桜谷・西大路・鎌掛・南比都佐・必佐） | `鎌掛` |
| source | 根拠（入力のどこを見て決めたか） | `doc:jigyo-shinkodomoen-kousou/14 の施設概況の表` |
| reviewer・date・note | 決めた人の GitHub ユーザー名・決めた日・注記 | |

- 行は key の文字コード順
- 1つの建物（場所）を1つの施設とする。名前や運営が変わっても key は変えず、使い回さない

### 15.9 記録しない文 `records/nozoki.tsv`

発言の取りこぼしの検査（§11）で、やりとりの記録か質疑の記録か審査報告の記録の行と重ならない文のうち、記録しないと決めた文と、その理由を記録する（DESIGN.md ADR-24）。

2026-11-16 から、この台帳には新しい行を作らない（DESIGN.md ADR-39 の2）。いまある行は残す。問いと事項の対応（§15.12）には、発言の取りこぼしの検査を掛けない（§11）。

| 列 | 内容 | 例 |
| --- | --- | --- |
| question | 問い（§2 の iq）か、質疑のまとまり（§2 の sq）か、審査報告（§2 の rp） | `iq:0000008489_20250613_0023` |
| n | 問いの番号（§15.2・§15.7 の n）。question が rp のときは空 | `2` |
| sid | 文のある発言（§2 の sp） | `sp:0000008489_20250613_0031` |
| quote | 文の全体を原文のまま。200字を超える文は頭から200字 | |
| reason | 記録しない理由 | `答えの前置き` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (question, n, sid, quote)
- 質疑の記録と審査報告の記録の取りこぼしは、テーマの語を含む文だけを見る（§11。DESIGN.md ADR-34 の7）
- 生成AIは理由の下書き（candidate）だけを作る。confirmed は、人が記録しないと決めた文。rejected は、人が記録すると決めた文で、やりとりの記録か質疑の記録（question が rp のときは審査報告の記録）に行を足し、この行の note に足した行を書く
- 同じ理由の文をまとめて見せてよいが、判定は文ごとに行う（§15.1）
- 検査のための台帳で、テーマのノートのデータ（§13）と MCP の道具（§14）には入れない

### 15.10 審査報告の記録 `records/hokoku.tsv`

本会議での委員会の審査報告（審議の記録の kind が report の区切り。委員長の報告）を、質疑の記録（§15.7）と同じ型で行に切って記録する（DESIGN.md ADR-34 の7）。この台帳の全行は、委員長が委員会での議論をまとめた要約からの記録である。審査報告は、委員会での議論のうち公開の会議録に残る唯一の要約であり、委員会の議論そのものの代わりではない。委員長の要約であることは、この定義に書き、行ごとの note には書かない（同じことを2か所に写さない）。

2026-11-16 から、この台帳には新しい行を作らない（DESIGN.md ADR-39 の2）。いまある行は残し、問い×事項にまとめ直した対応は §15.12 に置く。

| 列 | 内容 | 例 |
| --- | --- | --- |
| question | 審査報告（§2 の rp） | `rp:0000008942_20260323_0012` |
| row | 報告の中の行の番号（1から） | `1` |
| bill | その行が述べる議案（§2 の gi。1つ）。報告の本文の「議第〇号、…については」の形の見出しから機械が候補を作る。審議の記録のその区切りの bills は候補にだけ使い、空でも止めない | `gi:0000008942/議第115号` |
| side | 問い・答え | `問い` |
| sid | 引用した発言（§2 の sp） | |
| quote | 報告の発言の本文からの引用 | |
| speaker | 問いは「委員」。答えは報告の字のまま（字の揺れは残す） | `総務課主任より` |
| kind | §15.2 と同じ値。要約の字で読める範囲で付け、読めないときは「その他」 | |
| answers | 答えの行だけ：§15.2 と同じ | |
| target | §15.2 と同じ | |
| target_text | §15.2 と同じ | |
| point | §15.2 と同じ | |
| origin | 要約の元の発言（委員会の会議録の sp）。委員会の会議録が入るまで空（§2 のまだ無い資料） | |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (question, row)
- n・round・stage は置かない。委員長の要約で、問いの回と区分は原典に無いため
- 1文に問いと答えが入る（「委員より、…との質問に、総務課主任より、…と答弁」）ので、引用は文の途中（「との質問に」の前）で切ってよい。§11 の引用の前後の一覧には出すが、止めない
- 要約の元の発言は照合できないので、引用は報告の発言の本文で照合する（§15.1）
- テーマの定義の kind 報告で選んだ報告について記録する。質疑の記録と同じく、テーマにかかわる部分だけを記録し、note にそう書く
- bill が見出しから決まらない報告（請願・継続審査など）は記録しない
- 見出しに議案の番号が無い報告でも、見出しの会計の名前と報告の年度から、提案の会議の議案の一覧（gian.json）で議案が1つに決まるときは、その議案を bill にして記録する。1つに決まらないときは記録しない（2026-11-15、依頼者の決定）
- 答えた人の字が報告に無いとき（「答弁として」「などの回答がありました」の形）は、speaker を空にして、note に「報告に答えた人の字が無い」と書く（2026-11-15、依頼者の決定。§11 の記録の台帳の検査で見る）
- 問いが項目の名前の並びで書かれた報告（「…、…などについて、3人が質問」）は、項目1つを1行の問いにし、引用はその項目の字とする（2026-11-15、依頼者の決定）
- 委員長の要約の字は、読点で機械的に分けない。1つの問いとして読めるものは1行にする（例：令和5年12月1日の報告の「介護現場にデジタル機器、シニア世代の活用は。」。2026-11-15、依頼者の決定）
- 特別会計の決算の報告では、その会計の質疑の部分の文を全部、行か記録しない文（§15.9）のどちらかに入れる。進行の文の中に問いの中身が続くときは、問いの中身だけを引用して行にし、その文は記録しない文に書かない（2026-11-15、依頼者の決定）
- 判定の出どころは、根拠の行として CLAUDE.md 不変の制約11 の (4) による（DESIGN.md ADR-34 の11）

### 15.11 提案理由の記録 `records/teian.tsv`

補正予算の概要の○の行について、議会の本会議で町が提案理由として説明した歳入の文のうち、その行の財源を言う文を記録する（DESIGN.md ADR-35）。記録できるのは本会議の会議録に残る範囲だけで、議員全員協議会や委員会での説明は公開の会議録に無いので、その中身を推し量って書かない。

| 列 | 内容 | 例 |
| --- | --- | --- |
| maru | 記録する○の行（§2 の hj のうち key の頭が m の行。1つ） | `hj:r6-ippan-05/m007` |
| bill | maru の回の議案（§2 の gi。1つ） | `gi:0000008116/議第59号` |
| sid | 提案理由の発言（§2 の sp） | `sp:0000008116_20240902_0006` |
| quote | 発言の本文からの引用（下の切り方による） | `次に、第22款・町債につきましては、道路維持補修事業の財源の一部として緊急自然災害防止対策事業債を増額補正しております。` |
| status・reviewer・date・note | §15.1 | |

- 1行は「○の行 × 提案理由の歳入の説明の文」。行のキーは (maru, sid, quote)
- 1つの○の行に財源の行が2つ以上あってよい（歳入は款ごとに文が分かれ、国と県の科目が別の文で言われることがある。例 r6-ippan-08/m007）。1つの文が2つ以上の○の行の財源を言うときは、行ごとに1行を作る（例 r6-ippan-06/m001・m002）
- 面の列（事情・財源）は置かない。記録する面が財源の1つだけのため（DESIGN.md ADR-35 の経過）
- まず令和6年度の一般会計の○の行を対象にする。特別会計・企業会計の主な内容の行（t）と、ほかの年度は、あとで決める
- maru は記録する○の行そのもので、§15.2 の target（発言が名指しした対象。target_text と組になる）とは意味が違うので、名前を分ける（2026-11-09、取りまとめ役の決定）。bill・sid・quote は、ほかの記録の台帳と同じ名前の列で、bill・sid の形と検査は同じにする。quote の照合は、下の「…」の決まりのほかは §15.1 と同じ
- bill は maru の回の議案で、議案と回の台帳（`links/gian-yosan.tsv`）の confirmed の行で対応する。sid は町長の提案理由の説明の発言で、議員の発言は対象にしない

記録する範囲（2026-11-09、依頼者の決定。DESIGN.md ADR-35 の経過）：

- 行ごとの補正の事情は記録しない。構造化の層の概要の説明（hino-town-docs `hosei-maru.tsv` の desc。hino-town-docs で検収の済んだもの）を使い、このリポジトリに写さない。提案理由の歳出の説明は事情の単位で書かれ、1つの文に複数の○の行が並ぶ。○の行ごとに切ると、概要の説明とほぼ同じ字になり、概要の説明のほうが正確な行もある
- 提案理由にしか無いのは、歳入の説明の「（使い道）に伴い、（財源の科目）を…」という文である。財源の科目の名と町の支出の事業名（○の行の名）が違っていても、使い道の字が科目と○の行の橋渡しになる。この台帳は、その橋渡しを持つ
- 同じ文で説明された行の組、同じ名前の○の行の並び、額が差し引きの行の印は、この台帳では扱わない（要るときに別に決める）
- 補正予算の議案の質疑でどの行が問われたかは、質疑の記録の target（§15.7）で受け、この台帳には入れない

財源の行を作る決まり：

- 歳入の説明の文が、使い道の字（「〜に伴い」「〜することから」「〜の財源の一部として」など）で、その○の行の取り組みを言っているときに作る。専決の選挙のように、歳入と歳出が同じ経費として同じ額で言われるときも作る（例 r6-ippan-06/m001・m002）
- 科目の名と○の行の名の字の一致は、条件にしない。補助金の科目は国・県の事業名で立つので、町の支出の事業名と違って当然である（2026-11-09、依頼者の指摘。例 r6-ippan-04/m001 の「物価高騰対応重点支援地方創生臨時交付金」と○の行の「物価高騰対応重点支援事業（調整給付）」、r6-ippan-07/m010 の「基幹水利施設管理事業費補助金」と「日野川基幹水利施設管理事業」）
- 回の全体の財源（財政調整基金の繰入れ、科目を並べただけの文など）を各行に配らない
- 補助金・助成金の性格（制度の建て付け）を知らないと、その○の行の財源と言えるかを決められない行は、候補にせず、保留の一覧に出す（判定の材料に置き、台帳には書かない）。令和6年度の保留の行と理由は DESIGN.md ADR-35 にある
- 機械は候補まで。道具（`tools/gen_teian.py`）は、歳入の段の文と○の行の概要の説明の字の重なりで、候補の文を出してよい。確定は依頼者が1行ずつ行う（CLAUDE.md 不変の制約11 の (1)）

引用の切り方：

- quote は、その○の行の財源を言う部分にする。会議録の字は変えない（誤字も会議録の字のまま。原本で確かめたときは note に書く）
- 1つの文がほかの○の行の財源や回の全体のことも言うときは、その行の部分を残し、文の途中を省いたところ、文の頭や終わりを省いたところは「…」（U+2026 を1つ）で示す。例（r6-ippan-10/m003。款の全体の減額補正の字を省く）：「次に、15ページからの第16款・県支出金につきましても、…17ページの畜産・酪農収益力強化整備等特別対策事業費補助金におきまして、国の補正予算による財源措置に伴い、新規計上しております。」
- 「〜とともに、」「〜するほか、」で終わる形のままにしない（文の終わりまで含めるか、「…」で終える）。令和6年度の r6-ippan-07/m003・m010 は、はじめ「〜を増額補正するほか、」で終わる字で確定していたが、2026-11-09 に依頼者の決定で、文の終わりまで含める形に切り直した
- 200字まで（不変の制約9。「…」も1字に数える）
- 当て方：quote を「…」で分け、頭と終わりの空の部分を除いた各部分を §4 で正規化する。発言の本文（§4 の正規化のあと）を、§11 の引用の前後と同じ区切り（「。」「？」「！」の直後）で文に分け、各部分が、その文の中に、この順で、重ならずにある文を探す（文の中では、前から順に、前の部分の終わりより後で最初に出る位置に当てる）。当てはまる文がちょうど1つのとき、その文を、その行の「もとの文」とする。当てはまる文が無ければ、引用が本文に無い（§15.1 と同じ扱い）。2つ以上あれば、当て方が1つに決まらないとして誤りにする（部分を長くして直す）。引用は1つの文の中から取り、2つの文にまたがらない（またがる引用が要るときは、この決まりを先に改める）

予算書のページ：

- 提案理由は、予算書のページを言う（「７ページの歳入」「17ページの畜産・酪農収益力強化整備等特別対策事業費補助金」など）。この字は quote の中にある。予算書（歳入歳出補正予算事項別明細書）を入力に取り込んだときに、提案理由の財源の文と予算書の歳入の科目をつなぐ結節点になる。キーは足さない（予算書のキー bk は §2 と DESIGN.md ADR-34 の8 の予約のまま）。事業ごとの財源の額は予算書にしか無い

概要の説明と並べる：

- build の一覧（§11 の teian_segment.tsv）と、次の段で作る画面・MCP の出力では、提案理由の引用に、その○の行の概要の説明を必ず並べる。概要の字は構造化の層から読み、台帳に写さない。表記の違いは、それぞれの原典の字のままとし、そろえない

判定：

- 判定の出どころは CLAUDE.md 不変の制約11 の (1)（依頼者が確認ページか判定シートで1行ずつ判定）。下書きと見直しの手順（(4)）は使わない（DESIGN.md ADR-35 の経過。○の行ごとの引用を生成AIが下書きし、抜き取りで確かめる形では、精度が出なかったため）。note の頭の「下書き：」は §15.1 による。候補の行を生成AIが書いたときは、そのモデルを書く
- 判定は `tools/apply_decisions.py --ledger teian` で台帳に書き写す。判定の一覧の列は maru・sid・quote・status・reviewer・date・note、範囲の一覧（--keys）の列は maru・sid・quote。書き写すのは candidate の行の status・reviewer・date と note（confirmed は台帳の note の後ろに「。」と判定の一覧の note を足し、その中に「判定：」が要る。rejected は「。却下：」と理由を足す）。quote を直すときは、その行を rejected にして、直した quote の行を作り直す（行のキーが変わるため）

### 15.12 問いと事項の対応 `records/taio.tsv`

題材に選んだ一般質問の問い・議案質疑・委員長の報告（問い・質疑・報告）が、どの事項（論点）に当たるかと、その事項に当たるのが発言のどの段落か（範囲）を記録する（DESIGN.md ADR-39 の1）。1行は、問い・質疑・報告 × 事項。引用を持たず、原文は、範囲を会議録の本文に当てて出す。2026-11-16 に置いた。

| 列 | 内容 | 例 |
| --- | --- | --- |
| question | 問い・質疑・報告（§2 の iq・sq・rp） | `iq:0000008116_20240917_0003` |
| point | 事項（論点）の名前。question をテーマの定義の kind 問い・質疑・報告に持つテーマの、kind 事柄か記載の値のどれか | `総合的な支援体制の構築` |
| hani | 範囲。その事項に当たる段落の並び。§2 の段落の位置を「,」で区切ったもの（下の書き方） | `sp:0000008691_20251201_0008/66,sp:0000008691_20251201_0008/69` |
| bills | 議案質疑と委員長の報告で、その範囲が審議している議案（§2 の gi。2つ以上は「,」で区切る）。一般質問は空 | `gi:0000008942/議第115号` |
| bq | 一般質問だけ：その問いが載っている議会だよりの問い（§2 の bq。DESIGN.md ADR-28）。無ければ空。議案質疑と委員長の報告は空 | `bq:36/中西佳子/2` |
| status・reviewer・date・note | §15.1 | |

- 行のキーは (question, point)。行は question → point の文字コード順（§1）
- 持たない列：quote・side・speaker・round・stage・kind・answers・target・target_text（DESIGN.md ADR-39 の1）。問いか答えか、回、区分、種類、質疑の対象は記録しない。議員の名前の列も置かない（§15.1）
- 会議録の全文を持たない（CLAUDE.md 不変の制約9）：この台帳は範囲（発言の sid と段落の番号）だけを持ち、本文の字を持たないので、会議録の全文や発言索引の複製に当たらない
- 位置への依存：hani の sid と段落の番号は、発言の位置と、hino-council-search の段落の区切り（§2）に依存する。この台帳は引用を持たないので、§15.1 の引用の照合は掛からない。lock の hino-council-search を上げるときは、`python3 -B tools/check_records.py --prev <前の SHA>` で、範囲に書いた発言の本文（段落の区切りを含む）が前の版と同じかを比べ、変わった発言を範囲に持つ行を `build/records/taio_changed.tsv` に出す。出た行は、範囲を確かめ直すまで candidate に戻す（CLAUDE.md 不変の制約5。質疑の対象の `target_changed.tsv` と同じ進め方）。`--prev` には、hino-town-docs の SHA を渡したときと同じ形で hino-council-search の SHA を渡す（道具が、渡した SHA がどちらのリポジトリのコミットかで比べる相手を決める。2つの入力を同時に上げたときは、SHA を替えて2回動かす。§11）
- テーマへの帰属は、ほかの記録の台帳と同じく、point の事項（テーマの定義の kind 事柄・記載の行）で決める（DESIGN.md ADR-31 の2）。題材に選んだ問い・質疑・報告に対応が付いているかは、question で見る（§11 の対応の無い問いの一覧）

hani の書き方：

- 1つの範囲は、`sp:<sid>/<段落>` か、同じ発言の続いた段落の `sp:<sid>/<始め>-<終わり>`（§2）。範囲は「,」（半角。前後に空白を置かない）で区切る
- 範囲は、発言の順（sid の順）に並べ、同じ発言の中は段落の順とする。同じ発言の続いた段落は1つの範囲にまとめ、離れた段落は範囲を分けて同じ sid を繰り返す。同じ段落を2回書かない。この書き方で、同じ段落の集まりの書き方は1通りになる
- 問いの発言と答えの発言の両方の段落を入れる
- 範囲の発言は、question の区切り（審議の記録の区切り。§11）の中の発言とする。2026-11-16 の台帳で、やりとり・質疑・審査報告の記録の行（1,188行）の sid は、すべて question の区切りの中にあった
- 例（いまの台帳からまとめ直した形）：
  - `iq:0000008116_20240917_0003` × 総合的な支援体制の構築：`sp:0000008116_20240917_0015/5-7,sp:0000008116_20240917_0017/2-4,sp:0000008116_20240917_0019/2-4,sp:0000008116_20240917_0021/2,sp:0000008116_20240917_0021/5-6,sp:0000008116_20240917_0023/2,sp:0000008116_20240917_0025/2`
  - `rp:0000008691_20251201_0008` × 介護給付費準備基金：`sp:0000008691_20251201_0008/66,sp:0000008691_20251201_0008/69`

いまの台帳からのまとめ直し（DESIGN.md ADR-39 の2。§5 の N2）：

- もとにするのは、やりとりの記録（§15.2）・質疑の記録（§15.7）・審査報告の記録（§15.10）の行。記録しない文（§15.9）は使わない。いまの台帳は消さない
- point が空の行と、status が rejected の行は使わない
- (question, point) が同じ行を、1つの組（この台帳の1行）にまとめる。question の接頭辞で台帳が決まるので、1つの組のもとの行は1つの台帳にある
- hani：もとの行ごとに、引用（quote）が、その行の sid の発言の本文のどの段落にあるかを道具で決める（§4 の正規化のあとで比べる。段落は §2 の数え方）。引用が1つの段落の中にあれば、その段落とする。段落をまたぐ引用は、またいだ段落を全部入れる（正規化した段落をつないだ字の中で、引用の位置に重なる段落）。引用が同じ発言の2つ以上の段落にあるときは、そのどの段落も同じ組のほかの行で決まった段落に入っていれば止めず（組の hani が変わらないため）、そうでなければ段落が1つに決まらないので、まとめ直しを止めて行を示す。引用が本文に無い行があれば止める。組の hani は、組の行の段落を合わせ、上の書き方にしたもの
- bills：質疑の記録の行は bills を、審査報告の記録の行は bill を、組の行の分を合わせ、row の順に初めて出た順で、重ねずに並べる。一般質問の組は空
- bq：一般質問の組は、同じ question のやりとりの記録の行（point が空の行を含む。rejected を除く）の bq のうち空でないもの。違う値が2つ以上あれば止める。議案質疑と委員長の報告の組は空
- status：組のもとの行がすべて confirmed なら confirmed、candidate が1つでもあれば candidate（DESIGN.md ADR-39 の2）
- reviewer：confirmed の組は、もとの行の reviewer（違う値が2つ以上あれば止める）。candidate の組は空
- date：confirmed の組は、もとの行の date のうち、いちばん新しい日。candidate の組は空
- 判定を書き写した行（2026-11-16、依頼者の決定）：まとめ直した candidate の組も、これから作る行と同じく判定し、`--ledger taio` で書き写す。書き写した判定は、いまの台帳（やりとり・質疑・審査報告の記録）には写さず、書き写したあとは、その組はこの台帳が正になる。書き写しは、note の頭の「まとめ直し：…（もと：…）」を残し、その後ろに「。」と判定の出どころ（§15.1 の形。confirmed は「判定：…」、rejected は「却下：<理由>」）を足す。道具は、note が「まとめ直し：」で始まり、「（もと：…）」の後ろが空でも「。判定：もとの行の判定（」で始まるのでもない行を、判定を書き写した行として見分ける（そのため、書き写す判定の note は「判定：もとの行の判定」で始めない）
- 判定を書き写した行は、まとめ直しの道具（`tools/gen_taio.py`）が作り直さず、そのまま残す。もとの行が変わっていても止めない。その行と同じ (question, point) の組が、まとめ直しで別の中身（hani・bills・bq のどれか）になるか無くなるときは、件数と該当の組を、道具の標準出力と check.md に出す（§11 のまとめ直しの確かめ）
- 判定で hani や bills を直してよいこと（下の「これから作る行」）は、まとめ直した行にも当てはまる。直したときは note に書く
- note：「まとめ直し：<まとめ直した日>（もと：records/<台帳>.tsv の row <番号>,<番号>,…）」で始める。confirmed の組は、続けて「。判定：もとの行の判定（<もとの行の note の「判定：」（最初のもの）の次の字から、括弧（全角の「（」「）」）の外にある最初の「。」の前までの字（括弧の中の「。」では切らない。括弧の外に「。」が無ければ note の終わりまで。「判定：」の字は含めない）を、重ねずに「・」で並べたもの。どの行にも無ければ「もとの行の note に判定の出どころの記載なし」>）」と書く（§15.1 の 2026-11-04 以前の行の扱いと同じく、判定の出どころの無い行も止めない）
- 2026-11-16 の台帳（main ca856e9）で数えた数：組は124（confirmed 96・candidate 28。confirmed と candidate のまじった組は0）。confirmed の組のもとの行の reviewer は、どの組も1つ。date は、84組で1つ、12組で2つ。point が空でない行の引用は、1つの段落に入るものが1,066行、段落をまたぐものが6行、本文に無いものが0行。同じ発言の2つ以上の段落に当たる行は1行（`rp:0000006923_20221201_0009` の row 2「充足状況」。段落59と61で、どちらも同じ組のほかの行で決まった段落なので、止めない）。bq は、bq のある13問のどれも1つ。テーマごとの組の数は §11 のまとめ直しの確かめ

これから作る行（DESIGN.md ADR-39 の11）：

- 下書き（生成AI）→ 道具の検査（§11）→ 下書きを見ていない別の文脈の生成AIの見直し → 二者の判断が分かれた組・下書きが迷いを付けた組・残りからの抜き取りを依頼者が判定、の順に作る。抜き取りに誤りが無かった判定シートの残りの組を confirmed にする。抜き取りで誤りが出た判定シートは、組ごとの判定に戻す（CLAUDE.md 不変の制約11 の (4)）
- note は §15.1 の形とする（「下書き：<日付>・<モデルの名前>（<プロンプトの版>）。見直し：<モデルの名前>。判定：二者一致・抜き取り（判定シート X）」か「判定：行ごと（判定シート X）」）
- 判定で hani や bills を直したときは、note に書く（§15.1）。行のキーは (question, point) なので、hani を直しても行を作り直さない
- 題材に選んだ問い・質疑・報告に、当たる事項が無いとき（下書きと見直しのどちらも、テーマの事項のどれにも当たらないとしたとき）は、行を作らず、依頼者に伝える。事項を足すか、その問い・質疑・報告をテーマの定義から外すかは、依頼者が決める（CLAUDE.md 不変の制約11）。point が空の行は作らない
- 判定の書き写しは `python3 -B tools/apply_decisions.py --ledger taio --keys <範囲> <判定>`（§11 の判定の範囲）。確かめは `python3 -B tools/check_records.py`

## 16. テーマのノートの画面 `build/pages/<theme>-<見方の名前>.html`

DESIGN.md ADR-25・ADR-31 による。見方（§2 の見方のキー）ごとの画面。見方の名前は、見方のキーの最後の部分（事業は e008 など、期の計画は計画の id、施設は fa の key、地区は dist の key、組織は org の key）。枠組みの要素は、枠組みの id と要素の番号を「-」でつないだもの（`waku:kaigo-hokenryo/6` は kaigo-hokenryo-6）。テーマ自体は `<theme>-theme.html`。公開しない（DESIGN.md ADR-13）。人に見せるときは非公開のアーティファクトにする。

- 作り方：`python3 -B tools/build_pages.py <theme> <見方のキー>`（例 `hoiku node:jisshi/e008` で build/pages/hoiku-e008.html）。build/theme/<theme>.json（§13）だけを読み、ひな形 `tools/pages/note.html` にデータを入れて書く。lock の版の入力は読まない。手で直さない（CLAUDE.md 不変の制約8）
- 形：外から何も読み込まない1つの HTML の文書。データは `<script type="application/json">` に、JSON の `</` を `<\/` に替えて入れる。同じデータからは同じファイルができる
- 文：画面の文は、決まった文（16.4）とデータの項目だけで作る。テーマや事業に固有の語をひな形に書かない。資料の文は引用のまま示し、要約や言い換えをしない
- 層：layer の違う項目をまぜない（§13）。記録（未確認）の行には「未確認」の印を付ける。論点の候補は「照合結果（未確認）」の欄にまとめる。語の一致は「キーワード検索の結果（参考）」として閉じた欄に置く
- 序列化しない：議員ごとの件数や順位を示さない（不変の制約6）。議会だよりと会議録の違いを、誤りや欠けとして読ませる言葉を使わない（DESIGN.md ADR-12）

### 16.1 メニューと欄

| メニュー | 説明の文 | 欄 | もとの項目 |
| --- | --- | --- | --- |
| （全体） | | 見方の名前と要点（§14 の overview と同じ。見方が事業のときは事業名・事業の説明・事業の要点（概算事業費・当初予算額・担当課・総合計画の分野と基本施策）。地区のときは地区の名前とその地区の施設、組織のときは組織の名前とほかの表記） | programs・budget・policies・names |
| 概要 | 事業の現状と経過を把握する | 主な事項（16.2） | records.kotogara・records.kisai・suji |
| | | 経過（検討の段階・議決・一般質問・予定の変更を日付順） | records.katei・bills・exchanges・records.kotogara |
| | | <枠組みの名前>と、資料の記載状況（テーマに枠組みがあるときだけ。要素ごとに、該当する事項・資料別の記載年・議会での質問・答弁の記録数。DESIGN.md ADR-37 の7） | waku |
| | | 施設の再編（施設ごとに種別・運営・役割・状況） | records.shisetsu・names.facilities |
| | | 資料（参照資料・関連計画） | docs・plans |
| | | 資料の種類と根拠法令（テーマに資料の種類の行があるときだけ。作成者・根拠法令・提出先・公表・対応状況を確認できる資料） | shiryo |
| 論点整理 | 質問・答弁の作成の準備 | 論点の地図（テーマに kind 体系があるときだけ。分類の体系の要素と事項を縦に、年度を横に置き、町の資料の記載の行と議会の記録の行の数、経過、見た範囲を示す。DESIGN.md ADR-38。§16.5） | chizu |
| | | 事項ごとの質問・答弁（質問・答弁と町の資料（事柄の記録と記載の行）を日付順） | records.yaritori・records.shitsugi・records.hokoku・records.kotogara・records.kisai・suji・theme_questions |
| | | 照合結果（未確認） | issues |
| | | 一般質問と議案（関連する一般質問・関係議案と議決結果・キーワード検索の結果（参考）） | exchanges・bills・hits |
| 事業の運営 | 目的と手段、予算と議会の節目 | 目的と手段（総合計画のめざす姿・計画に掲げる課題・目的と手段の関係） | sheets・records.tsunagari |
| | | 年度ごとの節目（検討の段階・議会・予定の記載。要素に資料の種類が当たる枠組みがあるときは、資料の年度ごとの<枠組みの名前>） | records.katei・bills・exchanges・records.shitsugi・records.kotogara・budget・waku・suji |
| | | <資料の種類>（枠組みの要素に当たらない資料の種類で、項目のあるものだけ。資料ごとに項目の段落） | suji・shiryo・names |

- 論点整理の「事項ごとの質問・答弁」の決まり（この表の行と、下の審査報告の記録の行・一般質問の数の言い分けの決まり）は、N4（DESIGN.md §5）で §16.6 の事項のページに置き換える。それまでは、いまの決まりのまま（DESIGN.md ADR-39 の7）
- 主な事項・施設の再編・事項ごとの質問・答弁は「選ぶ→全幅で開く」で示す
- 資料の名前と施設の名前は names から示す
- 参照資料のうち archived のあるものは、資料名の下に「町のサイトに載らなくなったため、Webアーカイブの保存版（<保存日>保存）を開きます。町の元の url：<url>」と書く（DESIGN.md ADR-29）
- 関連する一般質問の議会だよりの見出しは、問番号を付けて「問2「新こども園の大きさは」」と示し、2つ以上は「、」で並べる。titles_chosen が false で見出しが2つ以上のときは、後ろに「（どの問いに当たるかは確かめていない）」と書く（DESIGN.md ADR-28）
- 欄に項目が無いときは「未記録」と示す（資料に無いのか、まだ記録していないのかを分けられないため。§13.1）
- 計画に掲げる課題は、計画ごとに分けて示す（計画の名前と、その計画の出典のページ）。課題が1つの計画だけなら箱の見出しを「<計画の名前>に掲げる課題」、複数の計画にわたるなら「計画に掲げる課題」として計画ごとの小見出しを付ける（判定シート K5-1、2026-11-05）
- 構造にしていない記載の行（§15.6）は、照合結果の比べた記載に出るほか、about の事項の欄（主な事項の開いた欄と、事項ごとの質問・答弁の欄）に、その事項の事柄の記録の行と一緒に資料の日付の順に出る（DESIGN.md ADR-37 の7。事項の欄の無い点の行と、about が空の行は、事項の欄には出ない）。その行には、記載の種類（kind）を印で、対象の時期（target）を「対象の時期：」で添える（種類と対象の時期が空なら添えない。DESIGN.md ADR-36）
- 事項の欄（主な事項の開いた欄と、事項ごとの質問・答弁の欄）では、資料の種類の参照表（§12.4）に当たる資料の行のうち項目のある行（suji が空でない事柄の記録と記載の行）を、(資料, suji) ごとに1行にまとめる。その行には、その事項の行の文を、記載の種類の印（事柄の記録の行は「事実」）を付けて項目の中の順に並べ（同じ文は1回）、閉じた欄「項目の全文（N文）」を置く。N は項目の文（§13.3 の suji の bun）の数。開くと、項目の段落（下の決まり）と、項目の置き場所（年度ごとの節目の<枠組みの名前>のその年度か、<資料の種類>の節のその資料）への移り先を示す。行の日付は資料の日付で、ほかの行とは資料の日付の順に並べる。ほかの資料の行は、いまのとおり1行ずつ出す。カードの値と最新の記載（§16.2）は、この決まりで変えない（DESIGN.md ADR-37 の経過、2026-11-14。それまでは、項目のある行を1文ずつ出し、行ごとに「同じ項目の記載（N件）」を置いていた。欄の名前は2026-11-14 の2つめに「項目の全文」に改めた）
- 項目の段落：項目の文（§13.3 の suji の bun）を、資料の本文の中の位置の順に、1つの段落に続けて書く。文の頭に記載の種類の印（事柄の記録の行は「事実」）、文の後ろに対応づけた事項（論点）の名前の札を付ける（事項の無い行は札を付けない）。同じ文を2つ以上の行に記録したときは、文を1回だけ出して札を行の数だけ付け、記載の種類が文の印と違う行の札には「（<記載の種類>）」を添える。記録（未確認）の文には「未確認」と示す。印と札で示し、色に意味を持たせない
- 年度ごとの節目の<枠組みの名前>：要素に資料の種類が当たる枠組み（§12.4 の waku）があるときは、年度ごとの節目の表のあとに、資料の年度（§13.4 の waku の nendo）ごとに見出し「<枠組みの名前>（<年度>）」を置き、要素を番号の順に全部並べる。要素ごとに、番号・名前と、要素の出典（source。空なら書かない）を示す。要素に当たる資料があれば、資料の名前と資料の日付のあとに、その資料の項目を項目の段落で並べ、suji が空の記録の行があればその件数を §16.4 の文で示す。要素に当たる資料の種類はあるが、その年度の資料が無い要素は「未記録」とする。要素に当たる資料の種類も議案も無い要素（例 決算の認定までの流れの1と6）は §16.4 の決まった文とする。議案を置く枠組みの要素（ref/waku.tsv の n。§13.4 の waku の nendo の議案）は、下の「議案を置く枠組みの要素」の決まりで示す。表の年度は出来事の日付の年度、この見出しの年度は資料の年度（決算の認定までの流れでは決算の年度）で、数え方が違う
- 議案を置く枠組みの要素（DESIGN.md ADR-37 の経過、2026-11-14 の2つめ）：決算の認定までの流れの枠組みの要素（ref/waku.tsv の n）3・4・5 には、テーマの定義（ref/themes.tsv）の kind 議案 の行のうち、その年度の決算の議案（bills の kessan）を置く。その年度の議案が無いときは、3・4・5 のどれにも §16.4 の決まった文を出す。3（意見を付けて、議会の認定に付す）：提出の会議の名前、議案の番号と題、提案の説明の日付と役職（名前は出さない）。提案の説明の発言に記録の行があるとき（bills の kessan の proposals の paras）は、その行の下に、発言の段落ごとに、項目の段落と同じ形（文の頭に記載の種類の印、文の後ろに事項（論点）の札）で出す（2026-11-15）。提案の説明が無いときは §16.4 の決まった文。4（議会の審議）：質疑（日付、議席と議員の名前、「N議案について」）、委員長の報告（日付、委員会の名前、「N議案」）、討論（日付、議席と議員の名前、賛否は入力に値があるときだけ）を、日付と会議録の順に並べる。ある種類だけを出し、無い種類を1つずつは書かない。質疑に記録の行があるとき（steps の rows）は、その行の下に、発言ごとに見出し（問いは「問い　<議席と議員の名前>」、回が再質問のときは「再質問N　<議席と議員の名前>」、答えは「答え　<役職>」）を置き、その発言の行の引用を、字のまま row の順に1つの段落に続けて出す。事項（論点）の札は、同じ事項が続く間は付けず、事項が変わる所の前と、段落の終わりに付ける（事項の無い行は札なし）（2026-11-15）。委員長の報告に記録の行があるとき（steps の rows。2026-11-15 の5つめ）は、その行の下に、§16.4 の文（委員長の報告の記録の頭）を1回置き、続けて、行の p（§13.4。2026-11-15 の6つめ）が同じ行の続く間を1つのまとまり（段落）として、まとまりごとに見出し（問いは「問い　委員」、答えは「答え　<speaker の字から終わりの「より」を除いた字>」。speaker が空なら「答え」だけとし、話した人を推定で埋めない）を置き、その行の引用を、字のまま row の順に1つの段落に続けて出す。事項（論点）の札の付け方は質疑と同じで、段落が変わったら付け直す。回の番号（再質問N）は出さない（委員長の要約で、回は原典に無い。§15.10）。行は bill がその議案のものだけで、同じ報告の一般会計の決算の行は、題材の議案でないので流れには出ない（事項の欄には出る）。どれも無いときは §16.4 の決まった文。最後に常に「委員会の会議録はありません。」と書く。5（認定の議決）：結果、採決の方法、採決の日付、議決の会議の名前。討論がどの事項（論点）に触れているかは示さない（討論は記録しない。§15.7）。議員を件数で並べたり比べたりしない（CLAUDE.md 不変の制約6）。区切りのデータに無いものは無いと書き、入力側は補正しない（CLAUDE.md 不変の制約4）
- 審査報告の記録の行（§15.10。2026-11-15 の5つめ）は、事項ごとの質問・答弁の欄に、やりとりの記録・質疑の記録の行と同じ形で、日付（報告の発言の日）の順に出す。印は質問・答弁、話した人は、問いは「委員」、答えは speaker の字から終わりの「より」を除いた字（空なら出さない）。出典の欄を「<会議の名前>（委員長の報告）」とし（議案質疑の「（議案質疑）」と同じ形）、委員長の報告からの記録と分かるようにする。出典の欄のあとに「議案：<議案の名前> <議案の題>」を添える（議案の名前は §13.4、題は names.bills。題が無ければ名前だけ。2026-11-15 の MCP の確かめ。何の会計の何年度の決算かが分からなかったため）。一般会計の決算の報告の行（題材の kind 議案に無い議案の行）も、事項があればここに出る。欄の下の文は、テーマに審査報告の記録があるときは「質問・答弁を項目ごとに記録したのは、題材に選んだ一般質問N問のうちN問と、議案質疑N件、委員長の報告N件です。」とする（N は報告の数）。審査報告の記録が無いテーマは「、委員長の報告N件」を書かない
- 一般質問の数の言い分け（2026-11-15 の MCP の確かめ。§14）：事項ごとの質問・答弁の欄の下の文の一般質問の数は、題材に選んだ問い（theme_questions）なので「題材に選んだ一般質問N問」と書く（それまでは「関連する一般質問N問」と書き、一般質問と議案の欄の「関連する一般質問（N件）」（exchanges の数）と同じ言葉で違う数を示していた）。一般質問と議案の欄の「関連する一般質問」の表の上に「系列の計画への言及を含む問いA件と、題材に選んだ問いB件を、重ねずに並べています。」と書く（A・B は §14 の言い分けと同じ）
- <資料の種類>の節：枠組みの要素に当たらない資料の種類（§12.4 の waku が空）の項目は、年度ごとの節目のあとに、資料の種類ごとに節「<資料の種類>」を置き、資料ごとに、資料の名前と資料の日付の見出しのあとに、項目を項目の段落で置く。資料の並びは資料の日付の順。資料の種類の参照表に当たらない資料の項目は、§16.3 の資料の区分の言葉（町の資料など）を資料の種類として、同じ形で置く。決算の認定までの流れと定期監査の報告は、作成者（監査委員）が同じでも、同じ見出しの下にまとめない
- 事項の欄の行の資料の種類は、資料の種類の参照表（§12.4）に当たる資料なら shurui（例「定期監査の報告」）、当たらなければいまのとおり「会議録」「町の資料」と示す。記録（未確認）の行には「未確認」と示す
- 枠組みの表は、見出しを「<枠組みの名前>と、資料の記載状況」とし、番号・要素・該当する事項（無ければ「該当する事項なし」）・資料別の記載年（無ければ「未記録」）・議会での質問・答弁の記録数（該当する事項が無ければ「—」）の列とする。表の上に出典（資料の名前とページ。法令を出典とする枠組みは source の字）を、表の下に決まった文（§16.4）を置く。要素の間の関係（矢印）は示さない。参照表の note は出さない（§12.3）
- 資料の種類と根拠法令の表は、資料の種類・作成者・根拠法令・提出先・公表・対応状況を確認できる資料の列とし、表の下に「<資料の種類>の出典：<source>」を置く。参照表の note は出さない（§12.4）
- 画面・持ち込み用の資料・MCP に出す語は、原典が使っている語、法令や行政の実務の語、すでに画面にある語の順に取る。取れないときは語を作らない（CLAUDE.md 進め方。DESIGN.md ADR-37 の経過）

### 16.2 主な事項

- 並び：その見方の事柄（point の views にその見方がある）を先に、テーマ全体の事柄を後にする。それぞれ、町の資料（会議録の発言でない資料）の最新の記載の資料の日付が新しい順とし、同じ日付は事柄の記録の行の数が多い順（それも同じならテーマの定義の順）、町の資料の記載が無い事柄は最後
- カードの値：町の資料の行のうち資料の日付が最新のものから、value か target のある行を選ぶ（種類が変更の行より、変更でない行を先に選ぶ）。value があれば value、無ければ target を示す。カードには種類を付けない。最新の日付に value か target のある行が複数あるときは、その全部を「／」でつないで示す（変更でない行を先に、同じなら行の順。1つの点が複数の事業にまたがるとき、見方が事業でも行を事業で絞らない。判定シート K5-1、2026-11-05）
- 開いた欄：値（種類が予定なら「（予定）」を付ける）、その行の引用、資料の名前と資料の日付、変更の行があれば「当初：<prev>　→　<資料の日付>に変更」と変更理由、そのあとに記載の推移（会議録と町の資料を日付順）。最新の日付の行が複数あるときは、値と引用を行ごとに並べる
- 経過の過程の段階：過程の記録は step の順に置く。from の無い段階は、1つ前の段階の直後（最初の段階なら先頭）に置き、日付の欄に「日付なし」と示す。議決・一般質問・予定の変更は、日付の順に段階の間に入れる。年度ごとの節目の表では、from の無い段階を「年度不明」の行に集めて末尾に置く（判定シート K5-1、2026-11-05）
- 町の資料の行が無い事柄：カードと開いた欄に「町の資料に記載なし」と示し、会議録の発言を日付順に並べる
- 記載の行：開いた欄の記載の推移には、about がその事柄の名前の構造にしていない記載の行（§15.6）も、資料の日付の順に入れる（DESIGN.md ADR-37 の7）。資料の種類の参照表に当たる資料の、項目のある行は、§16.1 の決まりで (資料, suji) ごとに1行にまとめる。カードの値と最新の記載は、いまのとおり事柄の記録の行だけで決める

### 16.3 表示の言葉

| データ | 画面 |
| --- | --- |
| 会議の名前 | §13.4 の会議の名前 |
| 日付 YYYY-MM-DD・YYYY-MM | 2025年3月10日・2025年3月 |
| やりとりの記録の side 問い・答え | 質問・答弁 |
| 答えの種類 留保 | 答弁（今後検討）（印）、今後検討（種類） |
| 答えの種類 考えていない | 予定なし |
| 種類 事実・数字／数字・見込み／方針・考え／提案への考え | 事実・数値／数値・見込み／方針・考え方／提案への見解 |
| 種類 事実の確認／住民意見・手続き／時期・手順／要望／その他 | そのまま |
| 区分 投入・結果 | 投入（予算・人員）・結果（施設・定員等）（最初に出る所だけ） |
| 施設の記録の aspect 種類・状態 | 種別・状況 |
| 資料の区分 koho／shingi／jigyo／yosan／kessan／kofukin／bosai | 広報ひの／懇話会・審議会／事業資料／予算／決算／交付金／防災 |
| 資料が会議録の発言（sp）／それ以外 | 会議録／町の資料 |
| layer 論点の候補（未確認） | 照合結果（未確認） |
| layer 語の一致（未確認） | キーワード検索の結果（参考） |

### 16.4 決まった文

画面の説明の文と注記は、ひな形に置く。判定シート S5-1（2026-10-28）と、試作の9回目までの直しで決めた文とする。主なもの：

- 一番下：資料の文は原文のまま引用しています。「未確認」の表示がある項目は、機械による照合の結果で、人による確認が済んでいません。議員ごとの件数や順位は示していません。
- 概要：公開資料（計画・予算・会議録・議会だより・広報ひの等）から本事業に関する記載を抜き出し、出典付きで整理したものです。評価や判断は加えていません。
- 論点整理：一般質問や答弁を作成する際の準備に使います。事項ごとに、これまでの質問・答弁と町の資料の記載を日付順に並べ、過去の答弁との整合や、まだ取り上げられていない事項を確認できます。
- 事業の運営：事業担当課が、事業の目的と手段を整理し、予算要求や議会での説明に備えるために使います。
- 目的と手段：資料に記載された関係のみを示し、記載のない関係は加えていません。ロジックモデル（課題・投入・活動・結果・成果）への位置付けは、担当課が判断します。
- 照合結果（未確認）：資料を機械的に照合した結果で、人による確認は済んでいません。
- キーワード検索の結果（参考）：「<テーマの定義の語を3つまで>」等のキーワードが一致した会議録・議会だより・町の資料です。本事業に関するものとは限りません。
- 分かることの限り（DESIGN.md ADR-34 の10）：事業ごとの予算は、附表と補正予算の概要に載る「主な事業」に限ります。款の単位では、当初予算から最終の補正後、決算までをたどれます。委員会での審査の中身は公開の会議録に無く、本会議での委員長の報告だけが残っています。
- 経過の日付の欄：from の無い過程の段階は「日付なし」、ほかの日付の無い行は「日付不明」。年度ごとの節目の表の末尾の行は「年度不明」
- 記載の種類（主な事項と事項ごとの質問・答弁の欄の頭。記載の種類のある行があるときだけ）：記載の種類：事実・見通し・評価・要望　評価・要望・見通しの区分は、資料の作成者（監査委員など）が記した内容の種類です。論点ノートによる評価ではありません。
- 枠組みの表の下：要素の名前は出典の語のままです。要素間の関係は、出典の図をご覧ください。「資料別の記載年」は資料の日付の年で、未確認の記録を含みます。「議会での質問・答弁の記録数」は、その事項について記録した一般質問・議案質疑・委員長の報告の、確定した行の数です。
- 資料の種類と根拠法令の表の下：「<資料の種類>の出典：」と、ref/shiryo.tsv の source の字
- 年度ごとの節目の<枠組みの名前>の頭（DESIGN.md ADR-37 の経過、2026-11-14）：<出典の法令の条>の手続きの順に、資料と議案を示します。資料の記載は項目ごとの段落です。年度は資料の年度です。文の頭の印は記載の種類、文の後ろの札は対応づけた事項（論点）です。（あとに記載の種類の文を続ける）（2026-11-14 の3つめに改めた。スキーマ上の名前は変えていない）。<出典の法令の条> は、ref/waku.tsv の n が0の行の source（法令の条項。§12.3）から、法令の名前と条を取って「地方自治法233条」の形にしたもの。画面の「手続き」は、枠組みの要素（ref/waku.tsv の n）を指す。出典が法令でない枠組み（doc か pt のページのキー）では、最初の文を「<枠組みの名前>の要素の順に、資料と議案を示します。」とする（「要素」は枠組みの表の列の名前）
- <資料の種類>の節の頭：（見出しの添え書き）資料ごとに、記録した項目を段落で示します。（頭の文）<konkyo の法令の条>による<資料の種類>です。<枠組みの名前>とは別のものです。（2026-11-14 の3つめに改めた。スキーマ上の名前は変えていない）。<konkyo の法令の条> は、資料の種類の参照表（ref/shiryo.tsv）のその行の konkyo の最初の条項から、法令の名前と条を取って「地方自治法199条」の形にしたもの、<資料の種類> は同じ行の shurui。konkyo から法令の名前と条が取れないとき（資料の種類の参照表に当たらない資料の項目を含む）は、最初の文を書かない。2つめの文は、要素に資料の種類が当たる枠組みがあるときだけ書く。例「地方自治法199条による定期監査の報告です。決算の認定までの流れとは別のものです。」文の頭の印は記載の種類、文の後ろの札は対応づけた事項（論点）です。（あとに記載の種類の文を続ける）
- 資料の種類が当たらず、議案も置かない枠組みの要素：資料は、まだ記録していません。（2026-11-14 の2つめに改めた）
- 議案を置く枠組みの要素で、その年度の決算の議案がテーマの定義（ref/themes.tsv）の kind 議案 の行に無いとき：この年度の決算の議案は、まだ記録していません。
- 枠組みの要素3で、提案の説明（bills の kessan の proposals）が空のとき：提案の説明は、この会議の会議録にあります。発言ごとの出典は、まだ示していません。（2026-11-14 の4つめに改めた。proposals は入力の proceedings.json の kind が proposal の行から機械的に出すもので、空になるのは入力にその行が無いとき。説明そのものが無いのではない。スキーマ上の名前は変えていない）
- 枠組みの要素4で、質疑・委員長の報告・討論（bills の kessan の steps）が空のとき：質疑・委員長の報告・討論は、まだ記録していません。（2026-11-14 の3つめに改めた。スキーマ上の名前は変えていない）
- 枠組みの要素4で、委員長の報告に記録の行があるときの、行のまとまりの頭（1回）：委員長の報告（委員会の審査の要約）からの記録です。（2026-11-15 の5つめ。§15.10 の定義と ADR-34 の7 の語から作った。2026-11-15 の8つめに、この文（案A）に決まった）
- 枠組みの要素4の終わり（常に）：委員会の会議録はありません。
- suji が空の記録の行がある資料（N は waku の nendo の nosuji）：この資料には、ここに出していない記載が N件あります（事項の欄に出ます）。持ち込み用の資料は「事項の所に出ます」。MCP は「この資料には、ここに出していない記載がN件」（2026-11-14 の3つめに改めた。スキーマ上の名前は変えていない）
- 事項の欄の移り先：「<枠組みの名前>（<年度>）の所へ」か「<資料の種類>の所へ」
- 「本事業」は、見方の種類で言い換える（事業：本事業、期の計画：本計画、施設：本施設、地区：本地区、組織：本組織、枠組みの要素：本要素、テーマ自体：本テーマ）。目的と手段の図で、その見方に属する記載に付ける印も同じ言葉とし、テーマ自体の見方では付けない。画面の帯の名前は「日野町　論点ノート（試作・非公開）」で、見方に依らない

### 16.5 論点の地図

DESIGN.md ADR-38 による。論点整理のメニューの頭（説明の文の次、「事項ごとの質問・答弁」の前）に、節「論点の地図」を置く。テーマに kind 体系が無ければ（chizu が空なら）置かない。

- 表の形（見本 2026-11-15 の形）：列は「分類の体系（原典の見出し）と事項（論点）」、years の年度ごとに「令和N年度」、「年度の無いもの」。行は、頭に「経過（過程の記録の段階）」（katei の段階の名前）と「見た範囲（題材に選んだ問い・質疑・報告のうち、記録が済んだ数）」（mita。「一般質問 NのうちM」「議案質疑 NのうちM」「委員長の報告 NのうちM」）、続けて要素を n の順に、要素の下にその要素の事項を1行ずつ置く。要素の名前は階層の深さで字下げする。最後に「体系の外」（soto）の事項を置く。体系の外の事項が無ければ「体系の外の事項なし」と書く
- マス：「資N」は町の資料の記載の行の数、「議N」は議会の記録の行の数。議会の記録が無いマスは、gikai の状態で「議 無」（記録した範囲に無い）・「議 未」（まだ見ていない）・「議 ・」（題材の問いが無い）と示す。記録はあるが、その年度にまだ見ていないものも残るマスは「議N＋未」と示す。年度の無いもののマスは状態を分けない。マスの地の濃さは、資と議の合計（0・1〜4・5〜19・20以上）で4段に分ける。色だけに意味を持たせず、数を字で示す
- 要素の行：points がある要素は、その要素の counts をマスに出す。points が無く、下の要素に事項がある要素は、見出しの行（マスを分けない）にする。points も下の要素の事項も無い要素は、名前の後ろに「事項なし」と書き、マスに状態だけを出す。列 waku のある要素は、その下に枠組みの要素（waku.elements）を番号の順に1行ずつ置き、その枠組みの要素の事項をその下に置く。事項の無い枠組みの要素は「事項なし」と書く
- 事項の行：事項の名前を押すと、「事項ごとの質問・答弁」のその事項の欄が開く（いまの事項の欄と同じ形。質問・答弁の記録が無い事項も、町の資料の記載の行を出す）。事項の名前の後ろに、枠組みの要素の印（「枠組み：<枠組みの名前> 要素N」）と、体系の要素への対応が案のときは印「案」を付ける
- 表の前に読み方を書く：「縦は分類の体系（<体系の名前>の見出しの字のまま）、横は年度（4月〜翌3月）です。町の資料の記載は資料の日付、議会の記録は発言の日の年度で数えています。数は記録の行の数で、却下の行を除き、未確認の行を含みます。」と、マスの印の意味、「町の資料は、資料の中を全部読んだかを持っていないので、状態を分けていません。」、印「案」の意味（「体系の要素への対応が、依頼者の判定の前の案であることを示します。」）
- 表の後に、体系の出典（taikei の name と、出典の url）を書く
- N4 で、マスの「議N」を、記録の行の数から問い・質疑・報告の件数に改める（§13.4 の chizu の数の改め。DESIGN.md ADR-39 の9）。表の前の読み方の「数は記録の行の数で」の文も、そのときに改める

### 16.6 題材の入口・事項のページ・年度のページ（N4 で作る）

DESIGN.md ADR-39 の7 による。画面の入口を、事項のページと年度のページの2つとし、題材の入口に論点の一覧と題材の要点を出す。ここでは並びだけを決まりとする。表の列、畳み方、文言などの細部は、N4 で見本を依頼者に見せて決める（DESIGN.md §5 の N4 の注）。§16 の頭の決まり（文・層・序列化しない）と §16.3 の表示の言葉は、この3つにも当てる。

- 題材の入口：論点の一覧（分類の体系（§12.5）に沿った事項と、事項ごとの問いの単位の件数。§13）と、題材の要点（§13 の youten：正式な名前、検討の段階、最近変わった記載）を出す。体系の無い題材は、事項の一覧に件数を付ける
- 事項のページ：次の順に置く。(1) いまの町の説明（町の資料のいちばん新しい記載の原文と出典）。(2) これまでの記載と答弁の値（日付順）。(3) 問い・質疑・報告ごとに、議会だよりの見出し（無ければ通告の題・議案の題）と、範囲の段落（§15.12 の hani の段落を、会議録の本文のまま）
- 年度のページ：予算・決算の対象の年度ごとに、節目（当初予算、補正予算、年度の間の一般質問と定期監査、決算の提出と説明、決算審査の意見書、質疑、委員長の報告と討論、認定、次の当初予算。§13.4 の nendo）の順に、議案・資料と、当たる事項を並べる。対象の年度と、出来事のあった日を、分けて示す
- 印：問いと事項の対応と、町の資料の記載の、candidate の行に「未確認」の印を付ける。印が指すのは対応や分類で、引いた原文ではないことを、印の説明に書く（CLAUDE.md 不変の制約2）
- 対応の無いこと：題材に選んだ問い・質疑・報告のうち、問いと事項の対応の行が無いものは「事項との対応を付けていない」と示し、「取り上げていない」と区別する（DESIGN.md ADR-39 の3。§14.1 と同じ言い分け）

## 17. 持ち込み用の資料 `build/rag/<theme>-<見方の名前>-honpen.md`・`-kiroku.md`（と同じ名前の .docx）

DESIGN.md ADR-26 による。議員や職員が、各自の生成AI（LoGoAIアシスタントの RAG、ファイルを添えられる生成AI）に持ち込むための文書。公開しない（DESIGN.md ADR-13）。ADR-39 の形への直しは、DESIGN.md 判断事項59 で決める。それまでは、いまの決まりのまま。

- 作り方：`python3 -B tools/build_rag.py <theme> <見方のキー>`（例 `hoiku node:jisshi/e008`）。build/theme/<theme>.json（§13）だけを読み、lock の版の入力は読まない。手で直さない（CLAUDE.md 不変の制約8）。標準ライブラリだけで作る（DOCX は zipfile と XML で書く）。同じデータからは同じファイルができる（DOCX の中の日時は固定する）
- 添えるもの：prompts/shisaku1-common-v2.md の「---」より後（共通の指示と、場面ごとの依頼文の例）を、build/rag/<theme>-<見方の名前>-prompt.md に写す

### 17.1 共通の決まり

- 頭に「この資料の読み方」を置く（テーマに kind 体系があるときは、読み方の箇条に「本編の章「論点の地図」に、分類の体系と年度を骨にして、事項（論点）ごとの記録の行の数を、段落と箇条で書いています」を本編と記録編の両方に足す。DESIGN.md ADR-38）：何の資料か（事業名・テーマ名・本編か記録編か）、作ったデータの版（データの sha256 と lock の版）、取り込んだ資料の時点、記載の書き方（下の形）と欄「資料の種類」「回」「記載の種類」「項目」の意味（記載の種類の事実・見通し・評価・要望は、資料の作成者が記した内容の種類で、評価・要望・見通しの区分は論点ノートによる評価ではないこと。DESIGN.md ADR-36 の7・ADR-37）、【未確認】の意味、評価や判断を加えていないこと、議員ごとの件数や順位を示していないこと
- 見出しは階層を付け（Markdown の「#」、DOCX の見出し1〜3）、章と節の見出しに見方の名前を入れる（RAG で切られても、どの見方のどの章かが分かるように）。見方の名前は §16 と同じ
- 記載は1つごとに1段落とし、形は「［資料の日付］資料の名前：「引用」（出典：url）」とする。事柄の値・施設の面・答弁の種類などの欄は、引用の前に「欄の名前：値。」で書く。資料の名前は names（§13）、日付と会議の名前・表示の言葉は §13.4・§16.3 による
- 過程の記録（§15.5）の行は、資料の日付の列が無いので［ ］を付けず、「検討の段階：段階：<段階の名前>。期間：<期間>。資料：<sources の1つめの資料の名前>（<その資料の日付>）。資料の種類：<その資料の種類>。回：<回>。「引用」（出典：url）」とする。資料の種類と回は、sources の1つめの資料で決める（下の2つの決まり。回は会議録の発言のときだけ書く）。資料の日付は、資料のキーから分かるときだけ書く：sp は発言の日（sid の日付）、doc は町の公開資料の台帳（hino-town-docs data/sources.tsv）の date。台帳の date が空の doc と、pt・gi は書かない（2026-10-31。期間の始まりを資料の日付と読み違える例が、版 2 の確かめで Sonnet 5.5 と Haiku 5.5 にあった）。並びは期間の始まりの順。期間の始まりを［ ］に書くと、資料の日付と読み違えられるため（2026-10-29 の生成AIの出力の確認で、2026年4月に始まる予算の段階を「2026年4月の予算」と書いた例があった）
- 記録（未確認）の行は、段落の頭に「【未確認】」を付ける。照合結果（論点の候補）は節を分けて「照合結果（未確認）」とし、比べた記載を出典つきで並べる。ただし、比べ方「問われていない点」は、比べた記載を並べず、それが記録編のどの節にあるか（節の名前と件数）を書く（同じ引用を本編と記録編に重ねて置かないため。記録の行に当たらない比べた記載は、そのまま並べる）
- 照合結果の文（statement）の後ろには、比べた記載（refs）の出典の url を「（比べた記載の出典：url、url）」の形で付ける。並びは比べた記載の資料の日付の順（記録の行に当たらず日付の分からないものは、最後に refs の順で）とし、同じ url は1回だけ書く。比べ方「問われていない点」は付けず、上のとおり記録編の節と件数を書く。照合結果の一覧だけを示すところ（MCP の issues で type を省いたとき）にも付ける
- 記録の行（事柄・施設・つながり・過程・構造にしていない記載）には、欄「資料の種類」を書く。資料が資料の種類の参照表（§12.4）に当たれば、その shurui（例「決算審査の意見書」）とする。当たらなければ、資料のキーが会議録の発言（sp）なら「会議録」、広報ひの（doc:koho-）なら「広報ひの」、ほかは「町の資料」とする（DESIGN.md ADR-37 の5）。過程の行は sources の1つめで決める。欄の並びは、資料の種類、回、ほかの欄の順（2026-10-31。広報ひのの記載を「町の資料」と書き、検討の段階とつながりの行には資料の種類が無かったため、生成AIが、記載が広報ひのかどうかを確かめられない例が、Claude Desktop での試しにあった）
- 会議録の発言（sp）を資料とする記録の行（事柄・施設・つながり・過程・構造にしていない記載。過程は sources の1つめが sp の行）には、欄「回」を足す。その発言の sid が、やりとりの記録（§15.2）の確定した行の sid にあれば、その行の round を書く（2つ以上の round があれば「・」で並べる）。無ければ「未記録」と書く。審議の記録の turns から機械で求めた回は書かない（turns の順は回を表さないことがあり、round は人が決めるため。§15.2）。やりとりの記録と質疑の記録の行は、いまのとおり、その行の round を「回」の欄に書く（2026-10-31。過程の行は同じ日に足した。検討の段階の記載から引いた課長の答弁に回が無く、住民向けの文にかぎかっこのまま入った例が、版 3 の確かめで Sonnet 5.5 にあった）
- 計画の posted から資料の日付を求めるときは、posted の文のうち最後に出る年月（「令和8年6月」「2021年3月」など）を YYYY-MM にする。年月の無い posted と、空の posted は書かない。計画に掲げる課題（sheets の kadai）は、その計画（plans）の posted で同じように求め、「［<資料の日付>］<計画の名前> <ページ>に掲げる課題：「引用」（出典：url）」と書く。総合計画のめざす姿は、policies の posted で求め、「［<資料の日付>］総合計画のめざす姿：「引用」（出典：url）」と書く（2026-11-01。事業の要点と課題に資料の日付が無く、生成AIが、実施計画の概算事業費と計画の改正のどちらが新しいかを決められない例があった）
- 主な事項で町の資料の行が無い事柄（§16.2）は、「町の資料に記載なし（会議録の発言 N 件）」と書く。記載が無いことを言う文で、付けられる url が無いため。N はその事柄の事柄の記録のうち資料が会議録の発言（sp）の行の数
- 一般質問の行は「［日付］一般質問：<会議>　質問者：<名前> 議員　議会だよりの見出し：問<n>「<見出し>」（出典：url）」とする。見出しが2つ以上なら「、」で並べ、titles_chosen が false で見出しが2つ以上のときは「議会だよりの見出し（どの問いに当たるかは確かめていない）：」とする。見出しが無ければ、議会だよりの見出しの部分を書かない（DESIGN.md ADR-28）
- 「この資料の読み方」に、出典の url のうち web.archive.org のものは町のサイトに載らなくなった資料の Webアーカイブの保存版であることを書く。資料と関連計画の一覧で archived のある資料は、出典のあとに「。町のサイトに載らなくなったため、Webアーカイブの保存版（<保存日>保存）を示す。町の元の url：<url>」と書く。MCP の記載の書き方の説明にも、web.archive.org の url のことを書く（DESIGN.md ADR-29）
- キーワード検索の結果（hits）は入れない（DESIGN.md ADR-26）
- やりとりの記録と質疑の記録の行には、対象の字（target_text。§15.2）を、引用の前の欄として発言の字のまま書く（DESIGN.md ADR-34 の10）
- 構造にしていない記載の行（§15.6）には、欄「見出し」のあとに、欄「記載の種類」（kind）と「対象の時期」（target）を書く。空なら書かない（事柄の記録の「対象の時期」と同じ。DESIGN.md ADR-36）
- 項目のある事柄の記録と記載の行（suji が空でない行）には、欄の最後に欄「項目」を「<資料の名前>の項目<suji>（N件のうちK件目。suji:<資料の id>/<suji>）」の形で書く。N は項目の行の数、K はその行の書かれた順（§13.4）。項目の段落は、本編の年度ごとの節目の<枠組みの名前>か、<資料の種類>の節にある（§17.2。DESIGN.md ADR-37 の7 と経過、2026-11-14）
- 項目の段落（§16.1）は、1つの項目を1つの箇条とし、「［<資料の日付>］<資料の名前>の項目<suji>（suji:<資料の id>/<suji>）：［<記載の種類>］「<文>」（事項：<事項の名前>、…）［<記載の種類>］「<文>」…（出典：url）」と書く。事項の無い文は（事項：…）を書かない。同じ文を2つ以上の行に記録したときは、文を1回だけ書き、事項を「、」で並べる（記載の種類が文と違う行の事項は「<事項の名前>（<記載の種類>）」）。記録（未確認）の文は、［<記載の種類>］の前に【未確認】を付ける
- 枠組みの表（§16.1）は、表を使わず、枠組みごとに節「<枠組みの名前>と、資料の記載状況」を置き、「枠組み：<枠組みの名前>。出典：…（出典：url）」の段落と、要素ごとに「要素<n>：<名前>。該当する事項：<事項>（無ければ「該当する事項なし」）。資料別の記載年：<資料の種類>：<年>・…（無ければ「未記録」）。議会での質問・答弁の記録数：<数>（該当する事項が無ければ書かない）」の箇条で書き、最後に §16.4 の枠組みの表の下の文を書く。要素の note は書かない。資料の種類の表も、節「資料の種類と根拠法令」に、種類ごとに「資料の種類：<shurui>。作成者：…。根拠法令：…。提出先・公表：…。対応状況を確認できる資料：…。出典：…」の箇条で書く
- 審査報告の記録（§15.10）は、質疑の記録と同じ形で書き、委員長の報告からの記録であることを欄の名前で示す（DESIGN.md ADR-34 の10）
- 審査報告の記録の行の書き方（2026-11-15 の5つめ）：「［<報告の日付>］<会議の名前>の委員長の報告：発言：質問か答弁。発言者：<話した人>。議案：<議案の名前>。種類：<種類>。「引用」（出典：url）」。話した人は §16.1 と同じ（問いは「委員」、答えは speaker の字から終わりの「より」を除いた字。空なら欄を書かない）。議案の名前は §13.4 の議案の名前（「<会議の名前>の<番号>」）で、そのあとに空白を1つ置いて議案の題（names.bills の字のまま。無ければ書かない）を書く（2026-11-15 の MCP の確かめ）。回と区分は書かない（§15.10）。事項ごとの質問・答弁の節には、やりとりの記録・質疑の記録の行と同じく日付の順に入れ、同じ日付の中では報告ごとに row の順とする（委員長の要約の問いと答えの順を保つため。ほかの行の並びは変えない）
- 決算の認定までの流れの要素4 の委員長の報告の箇条に記録の行があるとき（steps の rows）は、その箇条のすぐあとに、箇条「委員長の報告の記載：<§16.4 の委員長の報告の記録の頭の文>」を1つ置き、続けて、行の段落の番号 p（§13.4）が同じ行の続く間ごとに箇条「<見出し>：「<文>」「<文>」…（事項：<事項の名前>）」を置く（画面の段落と同じ単位。2026-11-15 の7つめ。それまでは side と speaker が同じ行の続く間を1つの箇条にしていたため、答えの無い委員の意見と別の委員の問いが1つの箇条に入った）。事項は箇条が変わったら書き直す。見出しと事項の書き方は §16.1 と質疑の箇条と同じ。MCP も同じ文を出す
- 議案を置く枠組みの要素の箇条のうち、提案の説明の箇条に記録の行があるとき（bills の kessan の proposals の paras）は、その箇条のすぐあとに、段落ごとに箇条「提案の説明の記載（<役職>。段落<p>）：［<記載の種類>］「<文>」（事項：<事項の名前>）［<記載の種類>］「<文>」…」を置く。質疑の箇条に記録の行があるとき（steps の rows）は、その箇条のすぐあとに、発言ごとに箇条「<見出し>：「<文>」「<文>」…（事項：<事項の名前>）」を置く。見出しと事項の札の付け方は §16.1 と同じ。事項の無い文は（事項：…）を書かない。MCP も同じ文を出す（2026-11-15。DESIGN.md ADR-37 の経過）
- 文は、決まった文（見出し・読み方・節の説明）とデータの項目だけで作る。生成AIの補足を入れない（DESIGN.md ADR-17）。評価や結論を書かない
- 序列化しない（CLAUDE.md 不変の制約6）。議員の名前は、問いの単位で「質問者」として書く（§13.3）
- 表は使わない（RAG で表が崩れるのを避ける）。並べるものは段落か箇条にする
- DOCX は Markdown と同じ中身で、見出しは Word の見出しスタイル、出典の URL は文字のまま書く

### 17.2 本編の章（画面 §16 と同じ範囲）

0. 論点の地図（DESIGN.md ADR-38。テーマに kind 体系があるときだけ。chizu が空なら置かない）：「この資料の読み方」の次に、章「<見方の名前>（本編）：論点の地図」を置く。MCP の overview の節「論点の地図」（§14）と同じ文とする。表は使わず、段落と箇条で、次の決まった文で書く
   - 段落1：「分類の体系：<体系の名前>（出典：<資料の名前>（<source>）（出典：<url>））。縦に体系の要素（原典の見出しの字のまま）、横に年度（4月〜翌3月）を置き、事項（論点）ごとに記録の行の数を示します。」
   - 段落2（読み方）：数の「資料」と「議会」の意味（町の資料の記載の行と資料の日付の年度、議会の記録（一般質問・議案質疑・委員長の報告）の行と発言の日の年度）、却下の行を除き未確認の行を含むこと、議会の記録の行が無い年度の3つの状態（記録した範囲に無い・まだ見ていない・題材の問いが無い）の意味、町の資料は資料の中を全部読んだかを持っていないので状態を分けていないこと、「対応は案」の意味（体系の要素への対応が、まだ確かめていない案であること）
   - 箇条「見た範囲（題材に選んだ問い・質疑・報告のうち、記録が済んだ数）：<年度> 一般質問 NのうちM・議案質疑 NのうちM・委員長の報告 NのうちM、…」（mita のある年度だけ。無ければ「見た範囲：題材に選んだ問い・質疑・報告なし」）
   - 箇条「年度ごとの議会の側の状態：<年度> <状態>、…」（years の全部の年度）
   - 箇条「経過（過程の記録の段階）：<年度> <段階の名前>・<段階の名前>、…、年度の無いもの <段階の名前>」（無ければ「経過：過程の記録なし」）
   - 要素は n の順に、階層の深さで字下げした箇条（Markdown の入れ子の箇条。深さ1は「- 」、深さが1つ増えるごとに半角の空白2つを前に足す）で書く。要素の名前は原典の見出しの字だけを書き、親の名前を重ねない。points がある要素は「<要素の名前>：事項 N。計：<数>」、points が無く下の要素に事項がある要素は「<要素の名前>」だけ（見出しの箇条）。続けて、その要素の事項ごとに、1段深い箇条「事項「<名前>」<印>：<数>」。points も下の要素の事項も無い要素は、同じ親の下（いちばん上の要素はいちばん上）でまとめて、1つの箇条「事項なし：<要素の名前>、<要素の名前>、…」にし、その親の子の箇条の最後に置く。列 waku のある要素は、その下に、事項のある枠組みの要素ごとに箇条「枠組み「<枠組みの名前>」の要素<n> <要素の名前>」を置き、その下にその枠組みの要素の事項の箇条を置く。事項の無い枠組みの要素は、まとめて1つの箇条「事項なし（枠組み「<枠組みの名前>」の要素）：要素<n> <要素の名前>、…」にする。どの枠組みの要素にも対応づかない事項は、そのあとに要素の直下の事項として置く（2026-11-15 の直し。字数を減らすため）
   - 最後に箇条「体系の外：事項 N」（無ければ「体系の外：事項なし」）と、その下に1段深い箇条で、体系の外の事項ごとに「事項「<名前>」<印>：<数>」
   - <印> は、枠組みの要素に対応づいた事項に「（枠組み：<枠組みの名前> 要素<n>）」（2つ以上は並べる）、対応が案の事項に「（対応は案）」。どちらも無ければ書かない
   - <数> は、counts のある年度ごとに「<年度> 資料N・議会M」を「、」で並べたもの（年度の無いものは最後に「年度の無いもの …」）。N か M が0のときは、その側を書かない（「令和5年度 資料3」「令和6年度 議会2」）。年度ごとの議会の側の状態は、箇条「年度ごとの議会の側の状態」に1回だけ書き、事項・要素の箇条では繰り返さない。counts が無ければ「記録なし」。年度は「令和N年度」（令和元年度は「令和元年度」、令和より前は「平成N年度」）。DOCX では、箇条の字下げを全角の空白で示す
1. 見方の要点（§14 の overview と同じ。見方が事業のときは事業の要点）：事業名・事業の説明・概算事業費と実施年度・当初予算額と担当課・総合計画の分野と基本施策（どれも出典つき）。実施計画と総合計画の段落には、計画の posted から分かる資料の日付を［ ］で書く（下の決まり）。当初予算額は「令和N年度当初予算の附表」と書き、資料の日付は書かない（附表の資料の日付が台帳に無いため）
2. 概要：主な事項（§16.2 の並びと値。事柄ごとに最新の記載（最新の日付の行が複数なら全部）と、記載の推移を日付の順に。記載の推移には about がその事柄の記載の行を含む）、枠組みの表と資料の種類と根拠法令（テーマにあるときだけ。§17.1）、経過（検討の段階・議決・一般質問・予定の変更を日付の順に。検討の段階の並びは §16.2 のとおり step の順で、from の無い段階は1つ前の段階の直後。年度ごとの節目では from の無い段階を「年度不明」に集める）、施設の再編（施設ごとに種別・運営・役割・状況の記載を日付の順に）、資料と関連計画の一覧
3. 論点整理：事項ごとの質問・答弁（問いと答えと町の資料の記載（事柄の記録と記載の行）を日付の順に。答弁の種類と区分を欄として書く）、照合結果（未確認）（比べ方ごとに、文と比べた記載）、関連する一般質問と関係議案の一覧。事項ごとの質問・答弁の頭の文と、関連する一般質問の一覧の頭の文は、画面と同じ言い分け（§16.1 の一般質問の数の言い分け。一覧の頭は「関連する一般質問（日付順。系列の計画への言及を含む問いA問と、題材に選んだ問いB問を、重ねずに並べています）：」）
4. 事業の運営：目的と手段の関係（つながりの記録の行ごとに、上位・下位の記載と、その関係を書いた引用）、総合計画のめざす姿と計画に掲げる課題、年度ごとの節目。年度ごとの節目のあとに、要素に資料の種類が当たる枠組みがあれば、資料の年度ごとの節「<枠組みの名前>（<年度>）」に要素を番号の順に箇条で（要素<n>：<名前>（<出典>）。のあとに、要素に当たる資料の項目の段落か、議案（§16.1 の「議案を置く枠組みの要素」。提案の説明・質疑・委員長の報告・討論・議決を、それぞれ「［日付］<種類>：…（出典：url）」の箇条で）か、§16.4 の決まった文）。枠組みの要素に当たらない資料の種類の項目は、節「<資料の種類>」に資料ごとに項目の段落で（§16.1。DESIGN.md ADR-37 の経過、2026-11-14）

### 17.3 記録編の章

- 記録の台帳（records）の全行を、台帳ごとの章に置く：事柄（事柄ごと）・施設（施設ごと）・やりとり（問いごと）・質疑（質疑のまとまりごと）・審査報告（委員長の報告。報告ごと。2026-11-15 の5つめ）・つながり・過程・構造にしていない記載（記載の見出しごと）。章の中は資料の日付の順。審査報告の章は、テーマに審査報告の記録があるときだけ置く（ほかのテーマの記録編は変えない）。章の中は報告ごとに、行を row の順に並べ、行の後ろに「　事項：<事項の名前>」を付ける（質疑の章と同じ）
- 記録編には章「同じ項目の記載」を置かない。項目の段落は、本編の年度ごとの節目の<枠組みの名前>と<資料の種類>の節にある（§17.2。DESIGN.md ADR-37 の経過、2026-11-14。それまでは、記録編の最後に、項目ごとの行を書かれた順に並べた章を置いていた）
- テーマの単位の台帳（つながり・過程・構造にしていない記載など）は、どの見方の記録編にも同じものを置く
