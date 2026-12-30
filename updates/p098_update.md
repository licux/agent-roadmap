# p.98 Mastra のサンプルコードで使用しているモデルについて

**種別**: `update` ／ **最終更新**: 2026-12-29

[← 一覧に戻る](README.md)

## 本書の記述

> `model: 'openai/gpt-5',`
>
> — リスト3.5 Mastra における AI エージェントの実装例（p.98）

　同ページの本文でも、モデルの指定例として「openai/gpt-5」を挙げています。

## 更新内容

　OpenAI API の `gpt-5` は、**2026年12月11日に提供を終了しました。** リスト3.5 のコードを試す場合は、OpenAI 社が後継として案内しているモデルに置き換えてください。

```typescript
model: 'openai/gpt-6.2-sol',
```

　「プロバイダー名/モデル名」の文字列で指定する方法に変更はありません。

## 参考

- [Deprecations - OpenAI API](https://developers.openai.com/api/docs/deprecations)（2026-12-29 参照）
- [OpenAI models - Mastra](https://mastra.ai/models/providers/openai)（2026-12-29 参照）
