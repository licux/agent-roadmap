# p.93 strands-agents-tools の提供終了について

**種別**: `update` ／ **最終更新**: 2026-12-31

[← 一覧に戻る](README.md)

## 本書の記述

> `from strands_tools import calculator, current_time`
>
> — リスト3.3 Strands Agents における AI エージェントの実装例（p.93）

> コミュニティが提供する strands-agents-tools パッケージ（リスト3.3 における strands_tools）には、計算、Web 検索、HTTP リクエスト、Python 実行など、すぐに使える多様なツールが含まれています。
>
> — 3.1.4 Strands Agents（p.93）

## 更新内容

　`strands-agents-tools` は非推奨となり、リポジトリもアーカイブされました。2026年11月4日公開の v0.9.0 では各ツールが削除されており、**最新版をインストールすると、リスト3.3 のコードは `ImportError` で動作しません。**

　影響を受けるのは、p.93 のリスト3.3 のコードです。3.3節のハンズオンは `strands-agents-tools` を使用していないため、影響はありません。

### 対処方法

　**リスト3.3 のコードを変更せずに試す場合**は、v0.9 より前のバージョンを指定してください。ただし、`strands-agents-tools` は開発が終了しているため、今後、不具合や脆弱性が見つかっても修正されません。

```bash
uv add strands-agents "strands-agents-tools<0.9"
```

　**`strands-agents-tools` を使わずに実装する場合**は、必要なツールを `@tool` デコレータで定義する方法をおすすめします。リスト3.3 に相当する処理は、次のように書けます。

```python
from datetime import datetime
from zoneinfo import ZoneInfo
from strands import Agent, tool

@tool
def current_time() -> str:
    """現在の日時（日本時間）を返す"""
    return datetime.now(ZoneInfo("Asia/Tokyo")).isoformat()

@tool
def divide(a: float, b: float) -> float:
    """a を b で割った結果を返す"""
    return a / b

agent = Agent(tools=[divide, current_time])
agent("現在時刻と3111696/74088の計算結果を教えて")
```

　なお、Strands Agents 本体にも組み込みのツール（`strands.vended_tools`）がありますが、従来の `calculator` や `current_time` と同じ機能のツールは含まれていません。公式の移行ガイドでは、`current_time` の代わりに、日時などの情報をコンテキストに追加できる `ContextInjector` が、`calculator` の代わりに `shell` が案内されています。ただし、`shell` は任意のコマンドを実行できるため、利用する場合は実行環境の隔離などを検討してください。

## 参考

- [strands-agents-tools v0.9.0 - GitHub](https://github.com/strands-agents/tools/releases/tag/v0.9.0)
- [Migrating from strands-agents-tools - Strands Agents](https://strandsagents.com/docs/user-guide/migrate/strands-agents-tools/)（2026-12-29 参照）
