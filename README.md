# news-daily

はてブIT・チャートなび・YouTube各チャンネルから毎朝トレンドを収集し、
GitHub Pages に公開するリポジトリ。

**公開URL: https://marukeso.github.io/news-daily/**

## 構成

| パス | 役割 |
|---|---|
| `scripts/collect_news.py` | 収集本体。`docs/YYYY-MM-DD.md` と `docs/index.md` を生成 |
| `docs/` | GitHub Pages の公開ルート（Jekyll） |
| `.github/workflows/collect.yml` | 毎朝 06:07 JST に自動実行するワークフロー |

## 収集ソース

- はてブIT（RSS・ブックマーク数上位5件）
- AIまさおう / AGIピル / IT技術屋のボヤキ / ムーザルちゃんねる / パソコン博士TAIKI / レバニキ（YouTube・24時間以内、新着順で各最大50件）
- チャートなび 急上昇ワード（上位5件）
- チャートなび 話題の銘柄ランキング（1〜5位）
- ニュースアーカイブ / テレ東ビズ / ANNニュース（YouTube・24時間以内）

YouTubeの各動画には、動画の長さ（分:秒または時:分:秒）と再生回数を、取得できた項目だけ表示する。

## 自動実行

GitHub Actions が毎朝 06:07 JST（`7 21 * * *` UTC）に `collect.yml` を実行し、
生成結果を `docs/` にコミットする。Pages が自動で再ビルドされて公開される。

手動で走らせたい場合は Actions タブの "Collect news" → Run workflow、
または `gh workflow run collect.yml`。

## 手動実行（ローカル）

```bash
python3 scripts/collect_news.py
```

Python標準ライブラリのみで動作（外部依存なし）。YouTubeはチャンネルページの
`ytInitialData` をパースするため OAuth 認証は不要。

## 出自

`news-system/collect_obsidian_news.py`（Obsidian出力版）を GitHub Pages 出力に
移植したもの。収集ロジックは同一。
