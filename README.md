# AI VISUAL WORKS

生成AIによるシネマティック・キャラクターアートのポートフォリオサイト。
「Dark Cinematic Gallery」デザイン言語に基づく、ほぼ無彩色のダークベース＋一点のメタリックアクセント。依存パッケージなしの単一 HTML ファイルで動作します。

## 特長

- **ベントーギャラリー** — CSS Grid（`grid-template-areas`）による非対称レイアウト。作品ごとにインデックス番号・ホバー時のタイトル/統計オーバーレイ・スロースームを実装。
- **4テーマ切り替え** — GOLD / CYAN / VIOLET / COPPER。右下のピルから選択、`localStorage` に永続化し再訪時に復元。
- **画像最適化** — 全画像 `loading="lazy"` / `decoding="async"` による遅延読み込み。
- **SEO / OGP** — 適切な `<title>` / description、Open Graph、Twitter Card、`theme-color`、インライン SVG favicon。
- **控えめなモーション** — スクロールでのフェードイン、ホバーのグロー。`prefers-reduced-motion` を尊重。
- **依存ゼロ** — 外部 CSS/JS/フォント/CDN 不使用。すべてインライン。

## ファイル構成

```
ai-visual-works-v2/
├── index.html                  # サイト本体（インライン CSS + JS）
├── README.md
├── .nojekyll                   # GitHub Pages 用
├── .gitignore
├── design_prompt.yaml          # デザイン言語（抽象定義）
├── design_tokens.yaml          # 配色トークン（4テーマ）
└── Photo/
    ├── *.jpg                   # オリジナル（SNS UI付き / git 管理外）
    └── clean/                  # UI・透かし除去済みの掲載用画像（7点）
```

## ローカルプレビュー

```bash
cd ai-visual-works-v2
python -m http.server 8899
# ブラウザで http://127.0.0.1:8899/ を開く
```

## デプロイ

静的ファイルのみのため、GitHub Pages / Netlify / Cloudflare Pages 等にそのまま配置可能。
`Photo/clean/` の画像は必ず一緒に公開してください（`.gitignore` で clean のみ追跡対象にしています）。
