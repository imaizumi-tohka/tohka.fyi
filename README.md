# tohka.fyi

今泉冬花の個人ブログ。Astro で作った静的サイトを Netlify で配信している。

- サイト: https://tohka.fyi/
- 記事は Obsidian で書き、`main` に push すると Netlify が自動でビルドする

## 開発

```sh
npm run dev        # 開発サーバー
npm run build      # ビルド
npm run postbuild  # 検索インデックス（pagefind）の生成
npm run preview    # ビルド結果のプレビュー
```

## 構成

- 記事: `src/content/posts/`
- サイト設定: `src/site.config.ts`
- スタイル: `src/styles/global.css`
- 配色: `src/site.config.ts` の `themes.palette`（日中 / 夕方 / 夜）

## ライセンス

元になったテーマ [MultiTerm](https://github.com/stelcodes/multiterm-astro) は MIT ライセンス。詳細は `LICENSE.txt` を参照。
