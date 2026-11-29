# Flaxia Developer Portal

Flaxia / Flaxia Crowd / Flaxia Auth の開発者向けドキュメントを公開するサイト
（<https://flaxia-developer.pages.dev>）のソースリポジトリです。

ドキュメントの原文は各リポジトリにあり、このリポジトリは git サブモジュールで参照して
ビルド時に `dist/` へ集約します。内部向けの設計資料は公開しません。

## 構成

| パス | 内容 |
| --- | --- |
| `index.html` | 2 ペインのドキュメントビューア（Markdown をブラウザで描画） |
| `docs.config.mjs` | 公開するドキュメントの一覧（サブモジュール内のパスを指定） |
| `scripts/build.mjs` | `dist/docs/` と `dist/llms.txt` を生成するビルドスクリプト |
| `vendor/` | markdown-it / DOMPurify のローカルコピー（CDN 不使用） |
| `flaxia/`, `flaxia-crowd/`, `flaxia-auth/` | ドキュメント元の git サブモジュール |

## セットアップとビルド

Node.js 22 以上を推奨します。このリポジトリ自体には npm 依存関係はありません。

```bash
git clone --recurse-submodules https://github.com/TeamFlaxia/flaxia-developer-portal.git
cd flaxia-developer-portal

# サブモジュールが未取得の場合
git submodule update --init --recursive

# ビルド（dist/ を再生成）
node scripts/build.mjs
```

生成物は `dist/`（Git 管理外）です。ビルドは `dist/docs/index.json`（ナビゲーション用マニフェスト）と
`dist/llms.txt`（原文 Markdown の URL 一覧）も出力します。

プレビューは任意の静的ファイルサーバーで `dist/` を配信してください。本番デプロイは
`main` への push 時に GitHub Actions が行います。手動の場合:

```bash
npx wrangler pages deploy dist --project-name flaxia-developer
# CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID が必要
```

## サブモジュールの更新

ドキュメントの内容を変更する場合はまず元のリポジトリで変更をマージし、その後この
リポジトリのポインタを更新します。`docs.config.mjs` に新しい文書を追加した場合は、
ビルドが成功することも確認してください。

```bash
# 対象サブモジュールを対象コミットに合わせる（例: flaxia）
git -C flaxia fetch origin
git -C flaxia checkout origin/main   # または特定のタグ / コミット

git add flaxia docs.config.mjs       # 変更したファイルのみ
node scripts/build.mjs
git commit -m "chore: update submodule pointers to latest main"
```

全サブモジュールを一括で更新したい場合は `git submodule update --remote` も使えます。
依存ライセンス方針は [LICENSE](./LICENSE)、貢献方法は [CONTRIBUTING.md](./CONTRIBUTING.md) を参照してください。
