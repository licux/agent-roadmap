# p.168 ADK の SequentialAgent と ParallelAgent について

**種別**: `note` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

## 本書の記述

> Google ADK の SequentialAgent や ParallelAgent クラスのように、主要なフレームワークではこれらを専用の仕組みとして提供しており、（後略）
>
> — 5.1.4 その他のパターン（p.168）

　p.169 のコラムでも、この2つのクラスに触れています。

## 補足

　2026年12月時点の最新の ADK では、`SequentialAgent` と `ParallelAgent` は**非推奨**となっています（Python、TypeScript、Go、Kotlin）。後継は、p.91 で紹介したワークフローエンジンを使う仕組みで、Python 版では `Workflow` クラスにあたります。

　これらのクラスを使って実装したコードは、引き続き動作します。ただし、Python 版と TypeScript 版では実行時に警告が表示され、将来のバージョンで削除される予定です（削除日は発表されていません）。**新しく開発する場合は、後継の仕組みの利用をおすすめします。** なお、現時点の Python 版と TypeScript 版では、`Workflow` を `LlmAgent` のサブエージェントとして使うことはできませんので、注意が必要です。

　Sequential や Parallel という設計パターンの考え方は、本書の説明のとおりです。

## 参考

- [Template agent workflows - ADK](https://adk.dev/agents/workflow-agents/)（2026-12-29 参照）
- [Graph-based workflows - ADK](https://adk.dev/graphs/)（2026-12-29 参照）
