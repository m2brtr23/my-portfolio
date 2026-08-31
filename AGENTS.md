# AI Web Creator ポートフォリオサイト

Codex がこのリポジトリを編集するためのガイドです。

## プロジェクト概要

- **用途**: 松原 透（AI Web Creator）のサービス紹介・LP サイト
- **公開 URL**: https://ai-web-creator.jp
- **リポジトリ**: https://github.com/m2brtr23/my-portfolio
- **言語**: サイト本文は日本語。Codex からの説明・コミットメッセージも日本語で行う

## 技術スタック

- 静的 HTML（ビルド不要）
- Tailwind CSS（CDN + `tailwind.config` を `<script>` 内で定義）
- Font Awesome 6（CDN）
- Google Fonts: Noto Sans JP
- フォーム: Formspree（`https://formspree.io/f/mjkneokj`）
- 計測: Google Analytics（`G-97SJLVEHL0`）
- Search Console: `<meta name="google-site-verification">` を `index.html` に設置済み

## ファイル構成

| ファイル | 役割 |
|----------|------|
| `index.html` | メイン LP（料金・プラン、比較表、プロフィール、問い合わせ） |
| `law.html` | 特定商取引法に基づく表記（`noindex`） |
| `favicon.png` / `favicon.svg` | ファビコン |
| `AGENTS.md` | 本ファイル（Codex 向け指示） |

## ローカル確認

ビルドは不要。リポジトリルートで静的サーバーを起動して確認する。

```bash
python3 -m http.server 8080
# または
npx --yes serve .
```

ブラウザで `http://localhost:8080/index.html` を開く。

## 編集ルール

### 必ず守ること

- **変更は最小限に**: 依頼された箇所だけ直す。無関係なリファクタリングはしない
- **既存デザインを維持**: カラー・フォント・Tailwind クラスの命名規則に合わせる
- **1 ファイル完結**: 新規 CSS/JS ファイルは作らず、`index.html` / `law.html` 内に記述する
- **外部連携を壊さない**: gtag、Formspree、LINE URL（`LINE_URL` 定数）、Search Console メタタグは削除・変更しない（明示的な依頼がある場合を除く）
- **コミットは依頼時のみ**: ユーザーから指示がない限り git commit / push しない

### デザイントークン（Tailwind config）

```
navy: #0F172A
brandBlue: #2563EB
brandGold: #F59E0B
cta: #EA580C
line: #06C755
alert: #EF4444
```

### 主要セクション（index.html）

- `#services` — 料金・プラン（LP / 3ページ HP / 広告運用 + オプション・セット）
- `#comparison` — 5年間コスト比較表
- `#contact` — 問い合わせフォーム + LINE 誘導
- モーダル: `lp-modal`, `hp-modal`, `ad-modal`, `line-modal`

### 料金の現状（2026年時点）

| プラン | 価格 |
|--------|------|
| LP制作 | 30,000円（数量限定）/ 通常 60,000円 |
| 3ページ HP制作 | 100,000円 |
| 広告運用 | 30,000円/月 |
| Google MEO 登録代行 | 10,000円 |
| LINE 構築代行 | 10,000円 |
| 集客スタートセット | 39,800円 |
| 店舗DXフルセット | 49,800円 |

料金変更時は、料金カード・比較表・構造化データ（`ld+json` の `priceRange`）も整合させる。

### 表現上の注意

- 「家賃」「持ち家」の比喩は使わない（削除済み）
- 「毎月5社限定」などの受付枠制限表記は使わない（削除済み）
- 掲載プラン以外も応相談可能である旨をオプション欄に記載済み

## law.html について

- `index.html` と同じ Tailwind config・カラーを使用
- `<meta name="robots" content="noindex">` を維持
- フッターから `law.html` へリンク

## デプロイ

GitHub Pages 等で `main` ブランチから公開。カスタムドメイン `ai-web-creator.jp` を使用。

```bash
git add .
git commit -m "変更内容の要約"
git push origin main
```

push はユーザーが明示的に依頼した場合のみ実行する。

## よくある変更パターン

1. **文言修正** → 該当セクションの HTML テキストのみ変更
2. **料金変更** → 料金カード + 比較表 + モーダル + `ld+json` を確認
3. **プラン追加** → `#services` のグリッドにカード追加、必要ならモーダルも追加
4. **SEO 更新** → `<title>`, `<meta name="description">`, OG タグ, 構造化データをセットで更新
