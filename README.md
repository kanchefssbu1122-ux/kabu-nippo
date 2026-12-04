# 株価インパクト日報（自分用 iPhone アプリ）

GitHub Pages で配信するホーム画面アプリ（PWA）です。
毎朝の予定タスクが `data/briefs.json` を更新します（直近1か月分のみ保持）。

- `index.html` 画面
- `manifest.webmanifest` / `icons/` アプリ名とアイコン
- `sw.js` オフラインでも直近の号を読めるようにするキャッシュ
- `data/briefs.json` 毎朝更新されるデータ
