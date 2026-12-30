# p.184 A2UI v1.0 の正式リリースについて

**種別**: `update` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

## 本書の記述

> なお、本書では、2026 年 7 月時点で v1.0 がリリース候補の段階にあるため、安定版である v0.9 系に基づいて説明します。
>
> — 5.3.3 A2UI（p.184）

## 更新内容

　2026年11月11日に **A2UI v1.0 が正式にリリースされました。** v0.9 系は1つ前のバージョンという位置づけになり、現在の公式ドキュメントは v1.0 を中心に説明しています。本書で説明した、カタログや隣接リストモデルといった基本的な考え方は v1.0 でも変わりません。

　ただし、クライアント側のライブラリには v1.0 に未対応のものもあります。お使いのライブラリの対応バージョンをご確認ください。

### リスト5.6（p.186）を v1.0 に対応させる

　リスト5.6 のコードは v0.9 系の記述例で、v1.0 では次の2点の変更が必要です。

1. `version` の値を `"v0.9"` から `"1.0"` にする（先頭の `v` は付けません）
2. コンポーネントの ID にハイフンが使えなくなったため、アンダースコアなどに置き換える

```json
{
  "version": "1.0",
  "updateComponents": {
    "surfaceId": "main",
    "components": [
      {
        "id": "root",
        "component": "Column",
        "children": ["greeting", "ok_btn"]
      },
      { "id": "greeting", "component": "Text", "text": "Hello" },
      {
        "id": "ok_btn",
        "component": "Button",
        "child": "ok_text",
        "action": { "event": { "name": "ok" } }
      },
      { "id": "ok_text", "component": "Text", "text": "OK" }
    ]
  }
}
```

　このほか、データの参照や関数呼び出しの書き方、カタログの形式などにも変更点があります。v0.9 系で開発したものを移行する場合は、公式の移行ガイドをご確認ください。

### 参照先の URL

　公式サイトの再構成により、本書に掲載した2つの URL は別のページへ転送されるようになりました。このうち p.185 の「Data Flow」の転送先は、処理の流れではなく、データモデルとデータバインディング（データとコンポーネントの結びつけ方）を説明するページです。A2UI の概要と処理の流れは、次のページをご覧ください。

- [A2UI - Overview](https://a2ui.org/concepts/overview/)（2026-12-29 参照）

　p.184〜185 で紹介した4つのステップ（Generation、Transport、Resolution、Rendering）も、現在の公式リポジトリの README には掲載されていませんが、処理の流れを理解するうえでは引き続き有効です。

## 参考

- [A2UI 1.0 - Google Developers Blog](https://developers.googleblog.com/en/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)
- [v0.9 から v1.0 への移行ガイド - GitHub](https://github.com/a2ui-project/a2ui/blob/main/specification/v1_0/docs/evolution_guide.md)（2026-12-29 参照）
- [A2UI v0.9.1 仕様](https://a2ui.org/specification/v0.9.1-a2ui/)
