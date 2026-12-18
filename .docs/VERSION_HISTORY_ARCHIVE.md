# VERSION_HISTORY_ARCHIVE


## 2026-10-31 独自ドメイン market.youpapatools.com
- sns-tools-market.vercel.app → https://market.youpapatools.com に差し替え（Vercel に domain 追加・Value Domain に A market 76.76.21.21）。旧 URL も Vercel で開ける

## 2026-12-18 XTP3 の古い金額を今の値段に（ブランチ fix/xtp3-price-2026-12）
- `scripts/gen_section_keyvisuals.py`: アドオンの値段の指示文を今の値段に（AI生成・エンゲージメント・コミュニティ ¥4,000→¥6,000／マルチアカウント ¥5,000→¥7,000／Amazon在庫復活 ¥6,000→¥8,000）。スクリプトは実行していない
- `scripts/gen_compare_table.py`: 価格の行を ¥2,980〜／¥19,800 → ¥10,000〜／¥30,000（Market の比較表と同じ）
- `assets/images/items/addons_01〜05_*.png／.webp`（どこからも参照されていない古い絵）: Market（11_Market）の同じ名前の新しい値段の絵で上書き
- 触っていない: `assets/images/addons_keyvisual.*`・`pricing_keyvisual.*`・`xtp3-rich-lp/assets/images/plan_compare.png`（古い値段入り・新しい絵が無い・どこからも参照されていない）
