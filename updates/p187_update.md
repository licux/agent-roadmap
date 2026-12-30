# p.187 AG-UI 1.0 のリリースについて

**種別**: `update` ／ **最終更新**: 2026-12-29

[← 一覧に戻る](README.md)

## 本書の記述

> AI エージェントが発行するイベントには、さまざまなイベントタイプが公式仕様で定義されています。主要なイベントタイプを表 5.7 に示します。
>
> — 5.3.4 AG-UI（p.187）

> さらに、その内容に対してユーザーが承認や修正をすると、結果が状態を通じて AI エージェントに伝わり、その後の動作に反映されます。
>
> — 5.3.4 AG-UI（p.189）

## 更新内容

　2026年9月17日に **AG-UI 1.0** がリリースされ、正式な仕様書が公開されました（公式ブログでの発表は9月30日）。表5.7 に挙げたイベントタイプは、1.0 の仕様でも同じ名前で定義されています。

　本書の説明に関わる主な変更点は次の2つです。

- **ユーザーの承認を待つための標準的な仕組みが加わりました。** AI エージェントは `RUN_FINISHED` イベントで「中断」を伝え、ユーザーの応答を受け取ってから処理を再開できます。本書で紹介した状態の共有による方法も使えますが、承認フローを新しく設計する場合は、まずこちらをご検討ください。
- **標準の通信方式が定められました。** 1.0 で標準化されたのは、HTTP 上の SSE と Protocol Buffers です。WebSocket などは独自の通信方式として利用できます。

## 参考

- [AG-UI 1.0 - Key Changes](https://docs.ag-ui.com/spec/1.0/changelog)
- [Interrupt–resume pattern - AG-UI](https://docs.ag-ui.com/spec/1.0/basic/patterns/interrupt-resume)
- [Transports - AG-UI](https://docs.ag-ui.com/spec/1.0/basic/transports)
- [AG-UI 1.0 - CopilotKit Blog](https://www.copilotkit.ai/blog/ag-ui-1.0)
