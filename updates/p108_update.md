# p.108 n8n の AI Workflow Builder について

**種別**: `update` ／ **最終更新**: 2026-12-29

[← 一覧に戻る](README.md)

## 本書の記述

> なお、クラウド版限定の機能ですが、自然言語でワークフローの内容を記述すると AI がワークフローを自動生成する AI Workflow Builder 機能も利用できます。ただし、月あたりの実行回数に上限があります。
>
> — 3.2.2 n8n（p.108）

## 更新内容

　2026年7月9日に **n8n Assistant** が公開され、AI Workflow Builder に代わる機能として位置づけられています。AI Workflow Builder はワークフローの生成までを担う機能でしたが、n8n Assistant は、生成したワークフローを実行して失敗を検知し、修正するところまで行います。なお、AI Workflow Builder の提供終了日は、公式には案内されていません（2026年12月時点）。

　本書の記述からの主な変更点は次の2つです。

- **セルフホスト版でも利用できます。** この場合は、自分で用意したモデルの API キーなどを設定します。
- クラウド版の上限は、実行回数ではなく、**トークン量に基づくクレジット**で管理されます。

## 参考

- [n8n Assistant - n8n Docs](https://docs.n8n.io/build/ways-of-building-workflows/n8n-assistant)（2026-12-29 参照）
- [Assistant credits - n8n Docs](https://docs.n8n.io/deploy/use-n8n-cloud/assistant-credits)（2026-12-29 参照）
- [Changelog - n8n Docs](https://docs.n8n.io/changelog)（2026-12-29 参照）
