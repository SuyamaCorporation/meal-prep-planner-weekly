# ミールプレップ 週間プランナー (510)

7日×3食=21食を主菜・副菜・主食の3枠で計画し、食材を自動集約してカテゴリ別買い出しリストへ落とすシングルページMVP。

## 機能
- 21食の主菜・副菜・主食・食材（カンマ区切り）・kcalを表編集
- 食材を6カテゴリ（肉/魚/野菜/穀物/調味料/その他）にキーワード辞書で自動分類
- 重複統合してカテゴリ別買い出しリスト（出現回数付き）
- 週合計kcal・日平均kcal・入力済食数・食/日平均を即時算出
- 最大12週分の localStorage 保存（タブ切替・週名: 2026-W24 形式）
- 買い出しリスト Markdown コピー + CSV エクスポート（category, name, count）

## 技術
- 単一HTML+Tailwind CDN、Vanilla JS（IIFE）
- localStorage prefix `mealprep_`（weeks / current）
- 上限超過時は古い週から自動削除（最大12週分）

## a11y/レスポンシブ
- `<html lang="ja">`、入力要素は `aria-label` 付与
- 表は横スクロール（`overflow-x-auto`）
- ボタン群は `flex-wrap` でモバイル折返し

## 制約遵守
- 外部API不使用、商標未使用、`console.error` 出力なし
- 個人情報は localStorage のみで外部送信なし

## 入力例
- 食材: `鶏もも,玉ねぎ,塩,ご飯` → 肉/野菜/調味料/穀物 へ自動振分け
