# M

## ファイル構成

```
M/
├── index.html           # トップページ
├── letter.html          # レターページ
├── manifest.json        # PWAマニフェスト
├── sw.js                # Service Worker
├── offline.html         # オフラインフォールバック
├── icon-192.svg         # PWAアイコン (192x192)
├── icon-512.svg         # PWAアイコン (512x512)
├── .gitignore
├── pic/                 # トップページ用画像
└── memory/              # 年別思い出ページ + 写真
```

## デプロイ

`main` に push すると GitHub Actions（`.github/workflows/static.yml`）で GitHub Pages に公開されます。
