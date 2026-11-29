# コントリビューション

Flaxia Developer Portal へのコントリビューションを歓迎します。変更は小さくまとめ、目的と影響を Pull Request に記載してください。

## 開発環境

- Node.js 22 以上（`.nvmrc` はサブモジュール側にあります）
- git サブモジュール（`git submodule update --init --recursive`）
- このリポジトリ自体には npm 依存関係はありません

## 確認コマンド

```bash
node scripts/build.mjs   # dist/ を再生成（ビルド確認）
git diff --exit-code     # 意図しない差分がないことを確認
```

`docs.config.mjs` のパスがサブモジュール内に存在するか、生成された `dist/docs/index.json` と
`dist/llms.txt` に新しい文書が含まれるかを確認してください。個別の自動テストはまだありません。

## Issue と Pull Request

- バグ報告や機能提案は [GitHub Issues](https://github.com/TeamFlaxia/flaxia-developer-portal/issues) へお願いします。再現手順・期待される動作・実際の動作を添え、投稿前に既存の Issue を確認してください。
- ドキュメント本文の修正は元のリポジトリ（flaxia / flaxia-crowd / flaxia-auth）で行い、このリポジトリではサブモジュールのポインタを更新します。手順は [README.md](./README.md) を参照してください。
- セキュリティ上の問題は公開せず、[SECURITY.md](./SECURITY.md) の手順で報告してください。
- PR は `main` ブランチを対象に、1 つの論理的な変更ごとに作成し、目的・影響・実行した確認を記載してください。
- ライセンスは AGPL-3.0-only です。詳細は [LICENSE](./LICENSE) を参照してください。
