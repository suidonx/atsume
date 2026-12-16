# ADR 0001　atsume 初版の技術選定

2026-12-16　採用。単一パッケージで Solid 2 と Hono を開発し、Cloudflare Workers に配布する。

## 決定の前提

本人がスマホと PC のブラウザで同じポケカの保有記録を管理する。初版から相場を自動取得する。個人での運用負担と維持費を抑える。公開リポジトリには架空のデータだけを置く。

以下は初版の推奨案。日本語版の未鑑定シングルを中心に、国内の週次参考価格で十分という仮定を置く。鑑定品、未開封品、日次の売買判断が中心なら、先に相場データの選定をやり直す。

## 選定と理由

| 項目 | 初版の選択 | 理由 |
| --- | --- | --- |
| 言語 | TypeScript strict、DB 定義は SQL | 画面と API で型を共有する。外部入力は実行時にも検証する |
| ランタイム | 開発・CI は Node.js 26 系 LTS、本番 API は Cloudflare Workers | 開発ツールの実行環境を揃え、API は Workers 上で検証する |
| フレームワーク | Solid 2、Vite、標準 CSS。API は Hono | Habit Garden での経験を活かす。非公開の管理画面に SSR は不要 |
| パッケージ管理 | pnpm | バージョン固定とロックファイルで環境を再現する。依存のビルドは個別に許可する |
| データベース | Cloudflare D1 | 端末間で保有記録を共有でき、SQL で購入履歴と価格を集計できる |
| インフラ | Cloudflare Workers Static Assets、D1、Cron Triggers、Access | 画面、API、定期処理、認証の運用先をまとめる。無料枠内を目標とする |
| アーキテクチャ | Vite+ に開発手順を統一。アプリは画面・サーバー・共有コードの3領域 | 相場 API の秘密情報をサーバーに閉じ、資産計算を独立してテストする |
| リポジトリ | 単一リポジトリ、単一パッケージ | 初版はリリース単位がひとつ。独立配布する CLI が必要になればワークスペース化を検討 |
| 対応環境 | iPhone Safari、Android Chrome、PC の Chrome・Edge・Safari の現行安定版 | ブラウザからオンラインで利用する。端末ごとのアプリ配布を省く |
| 多言語 | 初版は日本語、金額は整数の円、集計日は日本時間 | 国内相場に統一する。日時は UTC で保存し、価格の基準日は取得日時と分ける |
| 認証・認可 | Cloudflare Access で本人のメールのみ許可 | 資産額は非公開。全経路を保護し、API で JWT の署名、発行者、宛先、有効期限と本人を検証する |
| 意思決定記録 | docs/adr に採番した Markdown を置く | 状態、理由、採用条件を残す。変更時は後続 ADR から参照する |

## VoidZero の公式ガイドに合わせる範囲

- [Vite+ の設定ガイド](https://www.viteplus.dev/config/) に沿って、Vite、Vitest、Oxlint、Oxfmt の設定をルートの `vite.config.ts` に集約する。TypeScript の型設定は `tsconfig.json` に置く。
- [Vite+ の基本手順](https://www.viteplus.dev/guide/) に沿って、`package.json` の `packageManager` で pnpm を指定する。開発は `vp dev`、検証は `vp check`、`vp test`、`vp build` を使う。CI ではローカルに固定した CLI を `pnpm exec vp` で呼ぶ。E2E は別工程とする。

## atsume 独自の構成方針

単一パッケージの中で実行環境ごとにコードを分ける。以下は配置先の一覧で、各ディレクトリは最初の実装と一緒に追加する。

```text
atsume/
├── src/
│   ├── App.tsx
│   ├── Document.tsx
│   ├── routes/          画面の URL とページ構成
│   ├── features/        collection、market、portfolio の機能別 UI
│   └── components/      複数の機能で使う UI
├── worker/
│   ├── index.ts         Hono のルート登録と定期実行の入口
│   ├── routes/          cards、collections、prices の HTTP 処理
│   ├── services/        相場取得や評価額計算の呼び出し
│   ├── middleware/      認証・認可
│   └── db/              D1 への読み書き
├── shared/
│   ├── schemas/         入出力の検証と型推論
│   └── types/           スキーマから推論できない共有型
├── e2e/
├── migrations/
├── docs/adr/
├── AGENTS.md
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
└── wrangler.jsonc
```

- [Solid 2 の basic テンプレート](https://github.com/solidjs/templates/tree/main/solid-v2/basic) に沿ってファイルベースルーティングを使う。ページから機能別 UI を呼ぶ。
- [Cloudflare の構成例](https://github.com/cloudflare/templates/tree/main/react-starter-template) を参考に Worker を分離し、[Hono の推奨](https://hono.dev/docs/guides/best-practices) に沿ってリソース別に `app.route()` で結合する。登録時と定期更新で価格取得処理を共有する。
- `src/` と `worker/` から `shared/` を参照できる。逆方向の依存と、画面から Worker 実装の直接 import は禁止する。API キーは Worker だけで扱う。
- 評価計算は純粋な TypeScript で書く。単体テストは対象の隣に置き、Workers 固有の処理は実行環境に合わせた結合テストで確認する。

## 相場を自動更新する

1. カード名、セット、番号、版を確認して外部 ID をひも付ける。同名の別版を誤って合算しない。購入日、枚数、取得額は購入ごとに記録する。
2. 登録時に価格を取得する。以降は定期処理で公開日の変更を確認し、保有中の版だけを重複なく更新する。API キーはサーバー側のシークレット管理機能に保存する。
3. CardMochi Free は非商用で出典表示が必要。画面に「Prices from CardMochi」を表示する。毎分10回、日200回、月5,000回の範囲で分割し、検索と再試行の余裕を残す。上限時は処理位置を保存して次回に回す。
4. 版、提供元、価格基準日を組にして同じ価格の二重登録を防ぐ。取得失敗時は前回の価格と基準日を示す。未取得品は評価額の集計から外し、件数を表示する。購入記録は価格取得の成否にかかわらず保存する。
5. 評価額は参考単価と保有枚数の積を合計する。損益も価格がある品だけで計算し、買取額や売却手取りと区別する。

## 採用前の確認と再検討条件

- 手持ちを代表するカードで版の一致、円価格の有無、鮮度を確認する。例として、異なる版を含む10種のうち9種以上が正しく一致して円価格を取得できることを仮の合格基準とする。誤一致は0件とする。実データでの検証は未実施。
- 端末間で同じ保有数を確認する。未認証と別アカウントからの読み書きを拒否し、プレビュー URL からも本番データに到達できないことを確認する。
- DB のエクスポートと復元を試す。Cloudflare への依存を抑えるため価格計算は純粋な TypeScript にし、D1 の操作は保存層にまとめる。
- CI では Oxlint、Oxfmt、Vitest、[e2e](https://github.com/e2e-inc/e2e) を使う。外部 API は架空の応答で成功、欠損、上限到達を再現する。実機でも入力と表示を確認する。
- Node.js 上の Vitest で実ファイルが必要な場合は [fs-fixture](https://github.com/privatenumber/fs-fixture) を開発用依存として使う。例えば CSV 取り込みを実装する際は、正常な明細と列が欠けた明細をテストごとの一時ディレクトリに作り、失敗時も後始末する。実際の保有記録は使わない。
- 公開サービス化する前に、所有者ごとの認可、価格の再配布条件、費用を再評価する。ドメイン費用、利用上限、鑑定品の有料データは無料運用の前提に含めない。

## 参照資料

- [CardMochi の価格、更新間隔、プラン](https://cardmochi.com/api/) と [利用条件](https://cardmochi.com/legal.html)
- [Workers の静的配信](https://developers.cloudflare.com/workers/static-assets/) と [実行上限](https://developers.cloudflare.com/workers/platform/limits/)
- [D1 の料金](https://developers.cloudflare.com/d1/platform/pricing/) と [Access の JWT 検証](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)
- [Node.js のリリース](https://nodejs.org/en/about/previous-releases)
- [Workers の Node.js 互換性](https://developers.cloudflare.com/workers/runtime-apis/nodejs/) と [Vite+ 1.0](https://voidzero.dev/posts/announcing-vite-plus-1-0)
