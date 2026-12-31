# p.196 ChatGPT での購入機能と ACP の現状について

**種別**: `update` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

## 本書の記述

> その後、OpenAI 社は、購入の処理を販売者側のアプリやサイトに委ね、ChatGPT 自身は商品の発見（product discovery）に注力する方針へと軸足を移しています。一方で、ACP の仕様そのものは存続し、機能拡張が続いています。
>
> — 5.4.2 ACP（Agentic Commerce Protocol）（p.196）

## 更新内容

### ChatGPT に新しい購入機能が加わった

　2026年11月13日、OpenAI 社は **ChatGPT Wallet** を発表しました。ユーザーが ChatGPT 上で購入を承認すると、AI エージェントが販売者の既存の購入画面で手続きを進めます。カード番号の代わりに、決済ネットワークが発行するトークンが使われます。

　決済を処理するのが販売者側である点は本書の記述と変わりませんが、ChatGPT の役割は商品の発見にとどまらなくなっています。発表時点の対象は、米国の ChatGPT Pro ユーザー（18歳以上）で、米国で発行された対象カードを持つ人に限られます。

### ACP の更新は止まっている

　ACP の仕様は2026年4月17日版が最新で、現在もベータ版です。公開リポジトリは2026年7月を最後に更新されていません。

　また、本書で「ACP - OpenAI Commerce（OpenAI 実装）」として紹介したページは、2026年11月中旬に販売者向けの総合的なガイドへ変わり、**ACP についての記載がなくなりました。** ACP の仕様は、公式サイトまたは GitHub リポジトリをご覧ください。

　なお、ACP の廃止や OpenAI 社の対応終了を示す公式の発表は、2026年12月29日時点で確認できていません。

## 参考

- [Introducing ChatGPT Wallet - OpenAI](https://openai.com/index/introducing-chatgpt-wallet/)
- [Commerce - OpenAI Developers](https://developers.openai.com/commerce)（2026-12-29 参照）
- [Agentic Commerce Protocol 公式サイト](https://www.agenticcommerce.dev/)（2026-12-29 参照）
- [agentic-commerce-protocol - GitHub](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)（2026-12-29 参照）
