# News Grasp Assets

[News Grasp](https://github.com/HIDEPON-UMG/News-Grasp) (private repo) のメール HTML が外部参照する公開アセット。

## 用途

毎朝 06:00 JST に走る News Grasp Routine が、OGP 画像取得に失敗した記事の `<img>` フォールバックとして以下の URL を使う：

```
https://raw.githubusercontent.com/HIDEPON-UMG/news-grasp-assets/main/ng-thumb-{cat}.jpg          (FEATURED 568x200)
https://raw.githubusercontent.com/HIDEPON-UMG/news-grasp-assets/main/ng-thumb-common-{cat}.jpg   (sidebar 140x90)
```

`{cat}` は `fx` / `ai` / `it` / `economy` / `game` のいずれか。

## なぜ public

- 受信側メールクライアント (Gmail/Apple Mail) が `<img src>` を解決するには認証なし URL が必須
- 一方 News-Grasp 本体（記事データ・watchlist・digest）は private で守る
- ここに置くのは Claude Design v2 由来の汎用ジャンル別キービジュアルのみで、機密性ゼロ

## 更新方法

新しい画像をローカルで作成 → `git push` で即反映（ローテートには CDN キャッシュ要考慮）。
