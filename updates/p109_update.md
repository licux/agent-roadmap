# p.109 Opal と n8n についての更新

**種別**: `update` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

---

## Opal の提供終了

### 本書の記述

> Opal は、2025 年 7 月に Google Labs から実験的プロジェクトとして公開されたノーコードの AI アプリケーションビルダーです。当初は米国限定でしたが、現在は 160 以上の国で利用できます。
>
> — 3.2.3 Opal（p.109）

### 更新内容

　**Opal は2026年11月17日に提供を終了しました。** p.111 で紹介した Gemini アプリへの統合機能も、同日に終了しています。3.2.3（p.109〜111）で紹介した操作は、現在は試すことができません。`opal.google` や共有されたアプリの URL にアクセスすると、公式の FAQ ページへ転送されるようになっています。

　Google 社は後継として、Gemini の**スキル機能**を案内しています。Opal で作成したアプリは自動では移行されませんが、アプリに設定していたプロンプトは Google ドライブの「Opal」フォルダーに残っているため、これをコピーしてスキルを作り直すことができます。

### 参考

- [Opal - Frequently asked questions](https://developers.google.com/opal/faq)（2026-12-29 参照）
- [Automate tasks with skills - Google](https://blog.google/products-and-platforms/products/gemini/automate-tasks-with-skills/)

---

## n8n の Microsoft Agent 365 トリガーノード

### 本書の記述

> 2026 年 5 月には Microsoft Agent 365 のトリガーノードがプレビュー版として提供され、（後略）
>
> — 3.2.2 n8n（p.109）

### 更新内容

　2026年12月8日公開の n8n 3.6 でプレビューの表示が外れ、**本番環境で利用できる機能**になりました。

　また、n8n は2026年11月にメジャーバージョン 3 の安定版が公開されています。バージョン 3 のセルフホストには Docker が必要で、`npm` や `npx` によるインストールはサポートされません。

### 参考

- [Release notes - n8n Docs](https://docs.n8n.io/changelog/release-notes)（2026-12-29 参照）
- [n8n v3.0 breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes)（2026-12-29 参照）
