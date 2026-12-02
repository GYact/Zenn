---
title: "Claude Code の「API換算コスト」を自分のログから出す | セッションJSONLの集計スクリプトを30行で書く"
emoji: "🧮"
type: "tech"
topics: ["claudecode", "python", "llm", "コスト管理", "anthropic"]
published: true
---

## 「今月いくら使ったか」に即答できますか

Claude Code を毎日回していると、こう聞かれて詰まる瞬間があります。

- 従量課金(API)で使っていたら、月いくらだったのか
- どのプロジェクト、どのモデルが重いのか
- キャッシュは効いているのか

答えは手元にあります。Claude Code はセッションの全やり取りをローカルに JSONL で保存していて、そこにトークン使用量が入っています。この記事では、そのログを集計して**日別・プロジェクト別・モデル別のトークン量とAPI換算コスト**を出すスクリプトを、手を動かしながら作ります。

なお、ここで出る金額はサブスク定額で使っている場合の請求額ではありません。「同じ使い方をAPI従量で払ったらこうなる」という換算値です。

## 前提と注意

- ログの置き場所は `~/.claude/projects/<プロジェクト名>/<セッションID>.jsonl` です。`CLAUDE_CONFIG_DIR` を設定している場合は、その配下の `projects/` を見ます。
- このログ形式は公式に仕様が保証されたものではありません。バージョンによって変わる可能性があるので、手順1で必ず自分の環境の中身を確認してください。
- 単価は変わります。スクリプトに価格をハードコードせず、`prices.json` に自分で公式の価格表から転記する設計にします。

## 手順1: ログの形を確認する

まず jq で `usage` を持つ行を覗きます。

```bash
f=$(ls -t ~/.claude/projects/*/*.jsonl | head -1)
jq -c 'select(.message.usage != null)
  | {type, ts: .timestamp, model: .message.model,
     id: .message.id, req: .requestId, usage: .message.usage}' "$f" | head -3
```

次のようなフィールドが見えれば、そのまま使えます。

```json
{"type":"assistant","ts":"2026-12-01T03:12:45.123Z","model":"claude-...","id":"msg_...","req":"req_...",
 "usage":{"input_tokens":6,"cache_creation_input_tokens":1200,"cache_read_input_tokens":30000,"output_tokens":420}}
```

ここで落とし穴が1つあります。**同じ `message.id` の行が、ストリーミング途中の状態で複数回書かれることがあります**。単純に全行を足すと二重計上になります。`(message.id, requestId)` をキーにして、最後の行だけを採用します。

## 手順2: 価格表を用意する

`prices.json` を作ります。単位は100万トークンあたりのUSDです。値は [Anthropic の公式価格ページ](https://www.anthropic.com/pricing) を見て自分で埋めてください。以下の 0 は意図的なプレースホルダです。

```json
{
  "opus":   {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0},
  "sonnet": {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0},
  "haiku":  {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0}
}
```

キーはモデル名の部分一致で引きます。`claude-xxx-opus-...` なら `opus` にマッチします。

## 手順3: 集計スクリプト

標準ライブラリだけで書けます。`cc_cost.py` として保存します。

```python
#!/usr/bin/env python3
import json, os, sys
from collections import defaultdict
from datetime import datetime
from pathlib import Path

root = Path(os.environ.get("CLAUDE_CONFIG_DIR", Path.home() / ".claude")) / "projects"
prices = json.loads(Path("prices.json").read_text())
since = sys.argv[1] if len(sys.argv) > 1 else "0000-00-00"  # 例: 2026-12-01

def price_of(model: str) -> dict:
    for key, p in prices.items():
        if key in (model or ""):
            return p
    return {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0}

# 1) 重複排除: (message.id, requestId) の最後の行を採用
latest = {}
for f in root.glob("*/*.jsonl"):
    project = f.parent.name
    for line in f.open(encoding="utf-8", errors="ignore"):
        try:
            d = json.loads(line)
        except json.JSONDecodeError:
            continue
        m = d.get("message") or {}
        u = m.get("usage")
        if not u or not d.get("timestamp"):
            continue
        key = (m.get("id"), d.get("requestId"))
        latest[key] = (project, d["timestamp"], m.get("model"), u)

# 2) 集計
agg = defaultdict(lambda: defaultdict(float))
for project, ts, model, u in latest.values():
    day = datetime.fromisoformat(ts.replace("Z", "+00:00")).astimezone().strftime("%Y-%m-%d")
    if day < since:
        continue
    p = price_of(model)
    inp = u.get("input_tokens", 0)
    out = u.get("output_tokens", 0)
    cw = u.get("cache_creation_input_tokens", 0)
    cr = u.get("cache_read_input_tokens", 0)
    cost = (inp * p["input"] + out * p["output"]
            + cw * p["cache_write"] + cr * p["cache_read"]) / 1_000_000
    for k in ((day,), (project,), (model or "unknown",)):
        a = agg[k]
        a["in"] += inp; a["out"] += out; a["cw"] += cw; a["cr"] += cr; a["usd"] += cost

def show(title, keys):
    print(f"\n## {title}")
    print(f"{'key':48} {'in':>10} {'out':>10} {'c_write':>10} {'c_read':>12} {'USD':>8}")
    for k in sorted(keys, key=lambda k: -agg[k]["usd"]):
        a = agg[k]
        print(f"{k[0][:48]:48} {a['in']:>10.0f} {a['out']:>10.0f} {a['cw']:>10.0f} {a['cr']:>12.0f} {a['usd']:>8.2f}")

all_keys = list(agg)
show("model", [k for k in all_keys if k[0].startswith("claude")])
show("project", [k for k in all_keys if k[0].startswith("-")])
show("day", [k for k in all_keys if k[0][:2] == "20"])
```

実行します。

```bash
python3 cc_cost.py 2026-12-01
```

キーの種別を文字列の先頭で判別しているのは手抜きです。気になる方は `agg[("day", day)]` のようにタプルの先頭に種別を持たせてください。

## 手順4: 数字の読み方

出力を見るポイントは3つです。

**1. `c_read` が桁違いに大きいのは正常**
Claude Code は毎ターン、会話全体をキャッシュ経由で再送します。入力側の大半が `c_read` になります。見るべきは `c_read / (in + c_write + c_read)` のキャッシュヒット率です。極端に低いなら、CLAUDE.md や MCP ツール定義が頻繁に変わってキャッシュが失効している可能性があります。

**2. 日別の山を見て、長寿セッションを疑う**
コンテキストが肥大した1セッションを延々と続けると、1ターンごとの `c_read` が増え続けます。コストが跳ねた日のセッションIDを特定し、`/clear` や新規セッションへの切り替えで抑えられたかを確認します。

```bash
# 指定日で行数(≒ターン数)が多いセッションを探す
wc -l ~/.claude/projects/*/*.jsonl | sort -nr | head -5
```

**3. モデル別の比率を見て、振り分けを決める**
Opus 級の `out` が大半なら、調査や定型の編集を軽いモデルに回す余地があります。コスト感覚を持ってから切り替えを判断すると、感覚頼みにならずに済みます。

## 手順5: 月次で自動出力する(任意)

cron や launchd で月初に前月分を保存しておけば、推移が追えます。

```bash
# 毎月1日 9:00 に前月分以降を保存
0 9 1 * * cd ~/tools/cc-cost && python3 cc_cost.py $(date -d "1 month ago" +\%Y-\%m-01) > reports/$(date +\%Y-\%m).txt
```

macOS の `date` は `-d` が使えないので、`date -v-1m +%Y-%m-01` に置き換えてください。

## 実運用でハマる点

| 症状 | 原因と対処 |
|---|---|
| 金額が実感の倍になる | 重複排除の漏れ。`(id, requestId)` のキーを確認する |
| 合計が公式ダッシュボードと合わない | サブエージェントや別アカウントのログが別ディレクトリにある。`CLAUDE_CONFIG_DIR` を切り替えて合算する |
| 古い日のデータがない | ログは自動で削除される場合がある。月次保存で逃がす |
| モデルが `unknown` になる | `<synthetic>` などの内部メッセージ。価格0扱いで無視してよい |

## まとめ

- Claude Code のローカルログから、トークン量とAPI換算コストを自前で集計できます。
- ストリーミングの重複行は `(message.id, requestId)` で最後の行だけ採用します。
- 単価は設定ファイルに外出しし、公式の価格表から自分で更新します。
- 見るのは、キャッシュヒット率、コストが跳ねた日の長寿セッション、モデル別の比率の3点です。

「なんとなく高そう」を数字に変えるだけで、`/clear` のタイミングやモデルの使い分けが具体的に決まります。まずは手順1の jq で、自分のログに `usage` が入っているか確かめてみてください。