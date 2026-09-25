# 30minTimer — Website

30minTimer の公開ページ。日英切り替え（EN/日本語）、ビルド不要の静的ページ。Three.js は CDN（jsdelivr）から読み込む。

- `index.html` — 紹介ページ（ヒーローの立体時計、タップできる24時間の3Dバー、特長・使い方・FAQ）。App Store の「サポートURL」「マーケティングURL」
- `privacy.html` — プライバシーポリシー（AdMob 対応版）。App Store の「プライバシーポリシーURL」
- `assets/icon.png` — アプリアイコン、`assets/screens/` — アプリ画面、`assets/shots/` — App Store 用スクリーンショット
- `.nojekyll` — GitHub Pages でそのまま配信する

## 公開（GitHub Pages）
1. このフォルダの中身を `30minTimer` リポジトリ（https://github.com/hideto0926/30minTimer ）のルートに置き換えて push する
2. 1分ほど待って https://hideto0926.github.io/30minTimer/ と `/privacy.html` を開く
3. App Store Connect のプライバシーポリシー URL を `https://hideto0926.github.io/30minTimer/privacy.html` に変更する
