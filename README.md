# hino-ronten（日野町 論点ノート）

滋賀県日野町の計画・予算・議会の公開資料を、事業や地域課題ごとに整理し、出典とあわせて示すための仕組み（非公式）。評価や結論は記載せず、資料を比較して確認すべき点を示すところまでを扱う。

## いまの状態（2026-11-18 に作業を閉じた）

このリポジトリでの作業は 2026-11-18 に閉じた。論点ノートは新しいリポジトリ [hino-context](https://github.com/kken78/hino-context) で作り直している（決定の記録は CLAUDE.md「現在の状態」の最後の項目と、hino-context の docs/hoshin.md §8）。このリポジトリは、経過と確定済みの台帳の保存先として残し、新しい記録は足さない。

- hino-context は、このリポジトリを inputs.lock.json でコミット 1c34ba0 に固定して読む。読むのは ref/themes.tsv・ref/shisetsu.tsv・ref/lineage.tsv・ref/taikei.tsv・records/kotogara.tsv・records/katei.tsv・records/taio.tsv・records/shisetsu.tsv・records/tsunagari.tsv・records/kisai.tsv・links/fuhyo-years.tsv の11表で、records の表は status が confirmed の行だけを使う。
- 閉じた時点の台帳の行の数（status ごと）：records/ は confirmed 2,544・candidate 616・rejected 17、links/ は confirmed 2,485・candidate 289・rejected 148。
- 未確認（candidate）のまま閉じた行：records/ の 616 行（yaritori 291・nozoki 297・taio 28。介護の一般質問5問で、判定シート K9 は取り下げた）、links/ の 289 行（mention 39・hosei-fuhyo 159・gian-yosan 91）。このうち hosei-fuhyo の 159 行と gian-yosan の 91 行は、扱いが文書に書かれていない。

照合の道具は tools/、人が判定したリンクの台帳は links/、記録の台帳は records/ にある。

| 文書 | 内容 |
| --- | --- |
| [DESIGN.md](DESIGN.md) | 設計判断（ADR）、入力の状況、工程とゲート、判断事項 |
| [LINK_SCHEMA.md](LINK_SCHEMA.md) | 参照表とリンク台帳の列・キー・状態・正規化・照合の規則 |
| [CLAUDE.md](CLAUDE.md) | 作業の手順と制約 |
| [docs/proposal-2026-10-09.md](docs/proposal-2026-10-09.md) | 元の設計案（履歴） |

## 入力（読み取りのみ）

| リポジトリ | 内容 |
| --- | --- |
| [council-dashboard](https://github.com/kken78/council-dashboard) | 議会だよりの一般質問 |
| [hino-council-search](https://github.com/kken78/hino-council-search) | 会議録の発言、審議構造 |
| [shiga-hino-plans](https://github.com/kken78/shiga-hino-plans) | 町の計画 |
| [hino-town-docs](https://github.com/kken78/hino-town-docs) | 町の公開資料（DESIGN.md ADR-14） |

## ライセンス

対象ごとに扱いが異なる。詳しくは [LICENSE-DATA.md](LICENSE-DATA.md) を参照。

- プログラム（tools/）：GNU Affero General Public License v3.0 以降（AGPL-3.0-or-later、[LICENSE](LICENSE)）
- データの構造（ref/ の系譜表・別名辞書、links/ の判定と注記、LINK_SCHEMA.md のキーの形）：CC BY 4.0
- 教材・プロンプト（prompts/ など）：CC BY-SA 4.0
- 会議録・議会だより・計画から転記した部分（links/ の evidence・context・to_label、ref/lineage.tsv の name・start_fy・end_fy、note のうち原典から写した計画の名称・期間と「」で引いた文言）：このリポジトリのライセンスの対象外（著作権は日野町議会、日野町など各発行者にある）

プログラムは、コミット a15ccfb までの版を MIT License で公開していた。その版は、引き続き MIT License の条件で使える。

Copyright (C) 2026 Kenjiro HIGASHI

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.
