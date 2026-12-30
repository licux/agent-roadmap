# p.97 Mastra の Memory Gateway の提供終了について

**種別**: `update` ／ **最終更新**: 2026-12-29

[← 一覧に戻る](README.md)

## 本書の記述

> Mastra Platform は、主に Mastra Studio、Mastra Server、Memory Gateway の 3 つの要素から構成されています。（中略）Memory Gateway はフレームワーク非依存のメモリサービスで、Mastra 以外のフレームワークや Python からも利用できます。
>
> — 3.1.6 Mastra（p.96〜97）

## 更新内容

　**Memory Gateway は2026年12月31日で提供を終了します。** Memory Gateway の機能のうち、複数のモデルプロバイダーへの接続を中継する機能は、新しいサービスの **Mastra Gateway** に引き継がれます。一方、**本書で紹介した記憶の機能は引き継がれません。** Mastra の AI エージェントで記憶を扱う場合は、フレームワークに含まれる **Mastra Memory** を使用します。

　現在の公式ドキュメントでは、Mastra Platform の構成要素として、本書で紹介した **Mastra Studio** と **Mastra Server** に、ログやトレース、メトリクスを確認できる **Observability** を加えた3つが挙げられています。

## 参考

- [Mastra platform overview](https://mastra.ai/docs/mastra-platform/overview)（2026-12-29 参照）
- [Migrate to Gateway - Mastra](https://mastra.ai/docs/mastra-platform/gateway/migrate)（2026-12-29 参照）
- [Announcing Mastra Gateway](https://mastra.ai/blog/announcing-mastra-gateway)
