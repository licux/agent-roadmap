# p.182 MCP Apps の UI リソースの参照について

**種別**: `errata` ／ **最終更新**: 2026-12-29

[← 一覧に戻る](README.md)

## 本書の記述

> MCP サーバーがツール結果と一緒に UI リソースの参照を返すと、MCP ホストはその参照をもとに HTML を取得して、MCP ホスト内の UI レンダラー（UI 描画を担うコンポーネント）がサンドボックス化された iframe 内に描画します。
>
> — 5.3.2 MCP Apps（p.182）

## 訂正

　UI リソースの参照は、ツールの実行結果ではなく、**ツールの定義**に含まれます。正しくは次のとおりです。

> MCP ホストは、**ツール定義に指定された UI リソースの参照**をもとに HTML を取得し、MCP ホスト内の UI レンダラー（UI 描画を担うコンポーネント）がサンドボックス化された iframe 内に描画します。**ツールの実行結果は、描画された UI にデータとして渡されます。**

　リスト5.4 と p.181 の説明（ツール定義の `_meta.ui` フィールドに URI を指定する）は、記載のとおりで正しい内容です。お詫びして訂正いたします。

## 参考

- [MCP Apps 仕様（2026-01-26）- GitHub](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)
- [MCP Apps - Model Context Protocol](https://modelcontextprotocol.io/extensions/apps/overview)（2026-12-29 参照）
