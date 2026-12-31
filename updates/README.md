# 本書刊行後の更新、補足

『AIエージェント知識地図』（技術評論社）の刊行後に判明した誤りの訂正、状況の変化に伴う更新、および読者の方からいただいたご質問やご指摘に対する補足をまとめています。

**本書の記述は、特記のないかぎり 2026年7月時点の情報に基づいています。** AIエージェント周辺は変化が速いため、本ディレクトリで随時追記していきます。

**最終更新: 2026-12-31**

## 記載の種別

| 種別     | 意味                       |
| -------- | -------------------------- |
| `update` | 出版後の仕様・サービス変更 |
| `note`   | 追加説明・追加情報         |
| `errata` | 書籍内容の誤り             |

## 更新、補足の一覧

本書のページ順に並べています。

| ページ                                                                         | 種別     | 概要                                                                   | 更新日     |
| ------------------------------------------------------------------------------ | -------- | ---------------------------------------------------------------------- | ---------- |
| [p.90](p090_update.md)                                                         | `update` | ADK のサンプルコード（リスト3.2）で使用しているモデルの非推奨化        | 2026-12-31 |
| [p.92](p092_update.md)                                                         | `update` | Gemini Enterprise Agent Platform の名称変更                            | 2026-12-31 |
| [p.93](p093_update.md)                                                         | `update` | strands-agents-tools の提供終了とリスト3.3 の対処方法                  | 2026-12-31 |
| [p.94](p094_note.md#microsoft-agent-framework-と-microsoftextensionsai-の関係) | `note`   | Microsoft Agent Framework と Microsoft.Extensions.AI の関係            | 2026-09-16 |
| [p.94](p094_note.md#go-版の提供形態について)                                   | `note`   | Microsoft Agent Framework の Go 版の提供形態                           | 2026-12-31 |
| [p.94](p094_update.md)                                                         | `update` | AutoGen の開発終了                                                     | 2026-12-31 |
| [p.97](p097_update.md)                                                         | `update` | Mastra の Memory Gateway の提供終了                                    | 2026-12-31 |
| [p.98](p098_update.md)                                                         | `update` | Mastra のサンプルコード（リスト3.5）で使用しているモデルの提供終了     | 2026-12-31 |
| [p.102](p092_update.md)                                                        | `update` | Gemini Enterprise Agent Platform の名称変更（p.92 と同じ項目）         | 2026-12-31 |
| [p.102](p102_note.md)                                                          | `note`   | Java / Kotlin に対応したフレームワークについて                         | 2026-09-16 |
| [p.108](p108_update.md)                                                        | `update` | n8n の AI Workflow Builder の後継機能                                  | 2026-12-31 |
| [p.109](p109_update.md#opal-の提供終了)                                        | `update` | Opal の提供終了（p.109〜111）                                          | 2026-12-31 |
| [p.109](p109_update.md#n8n-の-microsoft-agent-365-トリガーノード)              | `update` | n8n の Microsoft Agent 365 トリガーノードの正式提供                    | 2026-12-31 |
| [p.164](p164_update.md)                                                        | `update` | Strands Agents ドキュメントの URL 変更                                 | 2026-12-31 |
| [p.168](p168_note.md)                                                          | `note`   | ADK の SequentialAgent と ParallelAgent の非推奨化                     | 2026-12-31 |
| [p.169](p168_note.md)                                                          | `note`   | ADK の SequentialAgent と ParallelAgent の非推奨化（p.168 と同じ項目） | 2026-12-31 |
| [p.169](p169_update.md)                                                        | `update` | A2A の運営団体の変更                                                   | 2026-12-31 |
| [p.174](p174_note.md)                                                          | `note`   | MCP 仕様（2026-07-28）のその他の変更点                                 | 2026-12-31 |
| [p.182](p182_errata.md)                                                        | `errata` | MCP Apps の UI リソースの参照に関する記述の訂正                        | 2026-12-31 |
| [p.184](p184_update.md)                                                        | `update` | A2UI v1.0 の正式リリースとリスト5.6 の対応方法                         | 2026-12-31 |
| [p.187](p187_update.md)                                                        | `update` | AG-UI 1.0 のリリース                                                   | 2026-12-31 |
| [p.193](p193_note.md)                                                          | `note`   | UCP（Universal Commerce Protocol）について                             | 2026-12-31 |
| [p.196](p196_update.md)                                                        | `update` | ChatGPT での購入機能と ACP の現状                                      | 2026-12-31 |
| [p.197](p197_note.md)                                                          | `note`   | x402 の課金モデルの補足                                                | 2026-12-31 |
| [p.200](p200_update.md)                                                        | `update` | Agent Skills の運営団体の変更                                          | 2026-12-31 |
| [p.240](p240_update.md)                                                        | `update` | Claude Console の API キー作成画面の変更                               | 2026-12-31 |

## ファイルの命名規則

```
p<書籍の対象ページ（0埋め3桁）>_<種別>.md
```

例: `p090_update.md`、`p102_note.md`、`p245_errata.md`

- 種別は `update` / `note` / `errata` の3種類です（`update` の綴りにご注意ください）。
- 同じページ・同じ種別で複数の項目がある場合は、1つのファイル内に見出しを分けて記載します。ファイル名に連番は付けません。一覧には項目ごとに行を分け、それぞれの見出しにリンクします。
- 複数のページにまたがる項目は、主たるページのファイルに記載します。一覧では、関係する各ページから同じファイルを参照します。
- 特定のページに紐づかない項目（サンプルコードのリポジトリ更新、本書全体に関わる注記など）は `p000_<種別>.md` に記載します。

## 誤りのご指摘・ご質問

本リポジトリの [Issues](../../issues) からお知らせください。内容を確認のうえ、本ディレクトリに反映します。
