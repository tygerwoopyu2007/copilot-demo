# 調査日: 2026-07-18

## テーマ
Copilot(Microsoft 365 Copilot / Excel内蔵Copilot)で、関数・マクロの専門知識がなくてもExcelを高度に使いこなす方法

## 出典一覧
- [COPILOT 関数 | Microsoft Support](https://support.microsoft.com/ja-jp/excel/functions/copilot-function)
- [Copilot 関数って何？Excel の関数で"お願い"する新しい方法 | 情シスレスキュー隊](https://www.softcreate.co.jp/rescue/microsoft/yamaguchi/502)
- [Copilot in Excelとは？できることや使い方・活用例・COPILOT関数まで解説 | JAPAN AI ラボ](https://japan-ai.co.jp/media/6060/)
- [Excel Copilotの使い方ガイド | AI経営総合研究所](https://ai-keiei.shift-ai.co.jp/excel-copilot-how-to-use/)
- [Copilot登場で何が変わる？Excel自動化の最前線 | EXCEL女子](https://exceljoshi.cocoo.co.jp/media/excel-copilot-automation-2025)
- [【実演】CopilotでExcel業務を自動化！ | ひなたコンサルティング](https://www.hinataconsult.com/copilot-excel-automation/)
- [Copilot for Microsoft365でExcelのマクロ作成を効率化 | QESブログ](https://www.qes.co.jp/media/microsoft/Microsoft_365/a374)
- [Copilot×Excelを検証:時短にはなるがスキルは必要 | 株式会社unite](https://unite-365.co.jp/information/blog/copilot-excel/)

## 要点まとめ

### Copilot関数(COPILOT関数)の基本
- 構文は `=COPILOT(prompt_part1, [context1], ...)`。セルに日本語の「お願い文」を書くだけでAIが応答するセル関数(出典: Microsoft Support)
- 2026年1月時点では先行提供段階。Microsoft 365 Copilotライセンスが必要で、当時はWeb版Excel限定という情報あり(出典: Coo Kai)。※現時点(2026年7月)でデスクトップ版に展開されているかは未確認。記事執筆時に最新の対応状況を再確認すること

### 関数・マクロの知識がなくてもできること(複数媒体で共通して言及)
- 「営業担当者ごとに売上を集計して」と指示するだけで、SUMIFSやピボットテーブルなど適切な方法をAIが選んで数式を生成 → 関数名を覚える必要がない
- 「このデータの売上トレンドを分析して」→ 月別推移・前年比変化率の算出と文章での解説
- 「日付フォーマットを統一して」「住所から都道府県だけ抽出して」など、関数を書かないデータクレンジング
- チャット画面のCopilotにVBAコードを生成させることは可能。ただしExcel上でそのコードを自動実行する機能自体は別(コピペしてマクロに貼る一手間が必要)

### 注意点(要チェック・誇張しないための材料)
- 「Copilot×Excelを検証:時短にはなるがスキルは必要」(unite社)という記事もあり、"知識ゼロで何でも解決"は言い過ぎになりうる。記事では「時短効果はあるが、最低限のExcelの前提知識や、AIの回答が正しいか確認する目線は必要」という論調(要約。原文の詳細は未取得、URLのみ確認)
- Copilotの回答は決定論的な精度が必要ない用途向け、と公式サポートも明記 → 「絶対に正しい」という書き方は避けるべき

## 読者ペルソナ仮説(CLAUDE.mdのペルソナに対応)
- 「関数を覚える」という参入障壁そのものが、Copilotの日本語指示によって大きく下がる、という切り口は本ペルソナに刺さりやすい
- ただし「万能」「知識ゼロで完璧」という誇張は事実に反するリスクがあるため、「関数を暗記していなくても、日本語で頼めば近いことができる」という誠実な書き方にする
