# atsume のシークレット管理

## ローカル開発

相場 API のキーは任意。通常の開発では設定ファイルを作らず、架空のカードと価格を使う。実際の購入明細やバックアップはリポジトリ直下の `private/` に置く。ブラウザに配信する `public/` には置かない。

実際の相場 API と接続するときだけ、リポジトリ直下で次を実行する。

```sh
cp -n .env.example .env.local
```

`.env.local` をエディタで開き、自分の `CARDMOCHI_API_KEY` を設定する。Wrangler は `.dev.vars` があると `.env` 系を読み込まないため、併用しない。テンプレートの値は空のまま管理する。

## 実装時の要件

- Worker の入口で Valibot を使って設定を検証する。ローカルでキーが未設定または空なら、外部通信を行わずサンプル価格と明示する。本番で未設定なら相場更新を停止し、架空の価格で評価額を更新しない。
- キーを参照するのは Worker だけとする。`VITE_` 接頭辞、ブラウザ向けのビルド設定、API 応答、ログにキーを含めない。
- 公開 PR のテストは架空の応答を使う。デプロイ時の認証情報は GitHub Actions Secrets、本番 API キーは Workers Secrets で管理する。
- 動作確認ではダミーのキーを使う。設定なしで外部通信が起きないこと、設定ありでもブラウザ配布物にダミー値が含まれないことを確認する。

## コミット前の確認

`git check-ignore -v .env.local .env.keys .dev.vars private/cards.csv` で除外ルールを確認する。すでに追跡済みのファイルには除外ルールが効かないため、`git diff --cached --name-only` でも対象を確認する。秘密情報を公開した場合は、まず該当キーを失効させて再発行する。

[Wrangler の環境変数の読み込み順](https://developers.cloudflare.com/workers/configuration/secrets/)
