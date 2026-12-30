# p.90 ADK のサンプルコードで使用しているモデルについて

**種別**: `update` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

## 本書の記述

> `model="gemini-3.5-flash",`
>
> — リスト3.2 ADK における AI エージェントの実装例（p.90）

## 更新内容

　Gemini API では、2026年10月8日に `gemini-3.5-flash` が非推奨になりました。このモデルを指定したリクエストは、現在**自動的に `gemini-3.6-flash` へ転送されます。** 停止日は発表されていないため、リスト3.2 のコードはそのままでも動作する見込みですが、実際に応答するモデルは本書の記載と異なります。

　リスト3.2 のコードを試す場合は、`model` の指定を次のように書き換えることをおすすめします。

```python
model="gemini-3.6-flash",
```

　なお、`gemini-3.6-flash` では `temperature` や `top_p` の指定が無視されるなど、動作が一部異なります。リスト3.2 には影響しませんが、これらを指定しているコードでは注意が必要です。

　また、Google Cloud 経由で利用する場合の扱いは異なり、`gemini-3.5-flash` は少なくとも2027年5月19日まで提供される予定です。

## 参考

- [Gemini API - Deprecations](https://aistudio.google.com/docs/deprecations)（2026-12-29 参照）
- [Google Cloud - Model versions](https://docs.cloud.google.com/gemini/platform/models/model-versions)（2026-12-29 参照）
