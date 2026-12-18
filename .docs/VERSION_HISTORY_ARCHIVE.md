# VERSION_HISTORY_ARCHIVE


## 2026-10-31 独自ドメイン market.youpapatools.com
- sns-tools-market.vercel.app → https://market.youpapatools.com に差し替え（Vercel に domain 追加・Value Domain に A market 76.76.21.21）。旧 URL も Vercel で開ける

## 2026-12-18 XTP3 の古い金額を今の値段に（ブランチ fix/xtp3-price-2026-12）
- `scripts/gen_section_keyvisuals.py`: アドオンの値段の指示文を今の値段に（AI生成・エンゲージメント・コミュニティ ¥4,000→¥6,000／マルチアカウント ¥5,000→¥7,000／Amazon在庫復活 ¥6,000→¥8,000）。スクリプトは実行していない
- `scripts/gen_compare_table.py`: 価格の行を ¥2,980〜／¥19,800 → ¥10,000〜／¥30,000（Market の比較表と同じ）
- `assets/images/items/addons_01〜05_*.png／.webp`（どこからも参照されていない古い絵）: Market（11_Market）の同じ名前の新しい値段の絵で上書き
- 触っていない: `assets/images/addons_keyvisual.*`・`pricing_keyvisual.*`・`xtp3-rich-lp/assets/images/plan_compare.png`（古い値段入り・新しい絵が無い・どこからも参照されていない）

## 2026-12-18 古い値段の絵 3 種を作り直した（ブランチ fix/keyvisual-price-2026-12）
- `assets/images/addons_keyvisual.png／.webp`（1536×1024）: アドオンの値段を ¥6,000／¥6,000／¥7,000／¥6,000／¥8,000 に（gpt-image-2.6-sunburst の編集・文字だけ。PNG 1,355,484 → 1,345,934 B・webp 82,788 → 85,484 B）
- `assets/images/pricing_keyvisual.png／.webp`（1536×1024）: 真ん中 ¥2,980〜 → ¥10,000〜・「アドオン1つ同梱」→「アドオン1つプレゼント」、右 ¥19,800 → ¥30,000・「単品計¥23,000相当」→「個別にそろえると¥35,000〜」・「¥3,200お得」→「¥5,000〜¥7,000お得」（同じ作り方。PNG 1,426,802 → 1,395,040 B・webp 91,312 → 95,044 B）
- `xtp3-rich-lp/assets/images/plan_compare.png`（1800×1080）: HTML → Playwright で組み直した（画像モデルは使っていない）。表の中身は Market の比較表と同じ 10 行（価格 ¥0／¥10,000〜／¥30,000・アドオン「1つプレゼント＋追加可」・サポートを「導入サポート（ビデオ通話）60分」「チャットの質問 無期限」の 2 行に）。注記は表の下に置き、最後の行に重ねない（133,236 → 152,201 B）
- 作った道具と元の HTML は ClaudeCompany の `scripts/blog_assets/gen_xtp3_keyvisual_price_up_gpt.py`・`scripts/blog_assets/xtp3_plan_compare/`。webp は PNG から quality 86・method 6
- `scripts/gen_compare_table.py` ver1.2: 「アドオン」の行を「1つプレゼント＋追加可」に（実行していない）
- 3 つの絵はどこからも参照されていない（URL を直に打つと開ける古い絵の置き換え）
