---
title: "同一个模型、同一个提示词，升个小版本配额烧了 4 倍：一份能自己复现的 AI 工具计费审计"
date: 2026-11-30T10:00:00+08:00
tags: ["AI", "计费审计", "Prompt Caching", "Claude Code"]
author: "张国盛"
---

## 开篇：4 倍不是故事，是一道乘法题

一位 Linux 用户把 Claude Code 升到 2.1.1 之后发现：同一个项目、同样的作息，5 小时订阅限额被以 4 倍以上的速度耗尽。他把现象发到了 GitHub（[anthropics/claude-code#16856](https://github.com/anthropics/claude-code/issues/16856)），评论区有人复述了同样的经历。先把口径说清：这是订阅限额消耗速度的用户自述，不是受控 A/B 实验的美元账单，标题里的「4 倍」出自这里。

但背后的算术与订阅制无关。本文主线放在 **API 按 token 计费**的语境里——账单可以拆成四个乘数：

**账单 ≈ 请求发了几次 × 每次请求的前缀有多长 × 前缀有没有命中缓存（决定单价档位） × 输出有多长**

升一个小版本，几乎不会动价目表，却经常动乘数本身。你付的钱不是「你问了什么」的函数，是「客户端替你发了什么」的函数。全文只做一件事：给你一个跳了台阶的账单，把哪一个乘数变了量出来。

## 1 一次请求到底被怎么计费

以 Anthropic 为例（价格抓取自官方定价页，检索日 2026-11-30，随时会变），计费不是一个单价，而是五个档位：基础输入、5 分钟缓存写入（1.25×）、1 小时缓存写入（2×）、缓存读取（多数模型 0.1×，Opus 5.5 / Sonnet 5.5 等新模型低至 0.05×）、输出。Claude Sonnet 4.6 按每百万 token 计价：输入 $3、5 分钟缓存写入 $3.75、缓存读取 $0.30、输出 $15。成本公式可以直接抄：

```text
cost = 未缓存输入 × P
     + 5m 缓存写入 × 1.25P
     + 1h 缓存写入 × 2P
     + 缓存读取 × 0.1P     # Opus 5.5 / Sonnet 5.5 用 0.05P
     + 输出 × Q
```

这不是某一家特例：OpenAI 的缓存写入分 30 分钟档 1.25×、12 小时档 2.5×，读取多数模型 0.1×、最小可缓存 1,024 token；Gemini 隐式缓存默认开启，最小门槛按模型分 4,096 或 2,048 token。「读写分开计价」是行业通例。

比价目表更容易踩坑的是 usage 字段的语义。Anthropic 官方文档写明：`input_tokens` **只统计最后一个缓存断点之后的 token**，恒等式是 `总输入 = cache_read_input_tokens + cache_creation_input_tokens + input_tokens`。拿 `input_tokens` 直接乘输入单价必然算错——命中缓存的那部分根本不在里面，而且价差 10 倍。同样，thinking token（模型的中间思考过程）按输出计费，拆分字段是 `usage.output_tokens_details.thinking_tokens`；OpenAI 侧对应 `completion_tokens_details.reasoning_tokens`，同样按输出计费。

**[为什么重要]** token 数和钱不是线性关系。同样一段 40k token 的前缀，走缓存读取是 $0.012，按基础价重算是 $0.120，差 10 倍。绝大多数「账单对不上」，第一步就错在把字段语义理解反了。

## 2 四个会被版本改掉的乘数

**乘数一：请求次数。** Claude Code 会在内部自动重试失败的 API 请求，`CLAUDE_CODE_MAX_RETRIES` 默认 10。关键是：中间每一次重试都不产生遥测事件，只有彻底放弃后才发一个 `api_error`——重试带来的额外请求，账单上看得见，事件流里看不见，只能从原始请求日志里数条数。子代理也读不到父会话的缓存，会自己再暖一份。**[为什么重要]** 你以为的一次操作，可能对应 N 次请求，而 N 由客户端内部行为决定。

**乘数二：前缀长度。** 编码 agent 每次请求都携带 system prompt、工具 JSON schema、记忆文件注入，甚至工作目录、平台、git status 快照——这些与你问什么无关的内容全在前缀里。[claude-code#48050](https://github.com/anthropics/claude-code/issues/48050) 是个实证：2.1.71 → 2.1.101，基础 system prompt 体积涨到三倍，配额消耗速度约为原来的 3 倍，报告者逐项排除了 MCP、CLAUDE.md 和插件的影响。**[为什么重要]** 前缀每请求重复计费，变长 1 万 token，每一次请求都多付 1 万 token 的钱。

**乘数三：缓存命中率。** 这是最常见也最容易被忽略的一个。prompt caching 的命中条件是**前缀逐字节一致**，没有「部分命中」；TTL 默认 5 分钟。Claude Code 官方文档列了 9 条缓存失效动作，其中一条就是「升级 Claude Code」：新版本通常会更新 system prompt 或工具定义，升级后的第一个会话要从零建缓存。最小可缓存长度还按模型分四档（512 / 1,024 / 2,048 / 4,096 token），低于门槛**不报错**，只是默默不缓存。第三方端点还有个案例（[claude-code#68900](https://github.com/anthropics/claude-code/issues/68900)）：一个每请求都变的 `cch=` 随机数被放进第一个 system block，命中率直接 0%；社区用一个小代理把它剥掉，命中率回到约 99.7%。**[为什么重要]** 命中率归零不改变 token 数，只改变每个 token 落在哪个价格档——这正是「token 几乎没变、账单翻几倍」的标准解释。

**乘数四：输出长度。** thinking 按输出计费且计入 `max_tokens`：max_tokens 不变时，思考变多等于账单变多、可见答案变少。Anthropic 的 thinking 现在是 adaptive 的，`output_config.effort` 的默认档随模型而变，客户端升级可能替你换档；旧版 `budget_tokens` 在 4.7 及以后的模型上会直接报 400。OpenAI 侧同一根杠杆叫 `reasoning.effort`，且官方把它列进「影响缓存前缀的设置」——改它同时动了两个乘数。

**还有一个不是乘数，是换了被乘数：** 默认模型或别名（`*-latest`）指向了更贵的快照。判据最简单——看请求体里的 `model` 字段是不是你以为的那个。

## 3 怎么自己复现：留证的链路 + A/B 设计

要拿每请求的原始证据，有两条路。

**路 A：官方遥测（默认推荐，无合规问题）。** Claude Code 支持 OpenTelemetry，还能把 Messages API 的原始请求/响应 JSON 落盘：

```bash
# Claude Code 官方 OTel 开关（变量名照抄官方 monitoring 文档，检索日 2026-11-30）
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
# 关键：把原始 API request/response body 落盘（事件名 api_request_body / api_response_body）
export OTEL_LOG_RAW_API_BODIES=file:/var/tmp/cc-bodies
```

指标口径要注意：`claude_code.token.usage` 的 `input` 档**不含**缓存读写，总输入要自己把三档加起来。人肉版是 `/usage` 的 Session 块，`Prompt cache (main)` 一行直接给出命中几次、未命中几次、回写多少 token（旧版叫 `/cost`）。

**路 B：mitmproxy 抓包（开不了遥测时的备选）。** 一个 addon 把每个 `/v1/messages` 请求的「前缀指纹 + usage」落成 JSONL。验证口径：写法依据 mitmproxy stable 官方 addon 文档（检索日 2026-11-30），SSE 解析与前缀指纹两个纯函数已在 Python 3 下实测通过；端到端抓包未在本文环境跑过，抄走前请自行验证。企业环境慎用：HTTPS 解密需要中间人证书，很多公司明令禁止。

```python
#!/usr/bin/env python3
"""billing_audit.py — mitmproxy addon：把每个 /v1/messages 请求的「前缀指纹 + usage」落成 JSONL。

用法：
    export HTTPS_PROXY=http://127.0.0.1:8080      # 让客户端走代理
    mitmdump -q -p 8080 -s billing_audit.py       # 起代理并加载本文件
    # 首次需信任 mitmproxy 根证书（浏览器访问 http://mitm.it），
    # Node 客户端用 NODE_EXTRA_CA_CERTS=/path/mitm.pem
输出：$BILLING_AUDIT_OUT（默认 ./billing-audit.jsonl），一行一条请求。
"""

from __future__ import annotations

import hashlib
import json
import os
import time

try:  # 装了 mitmproxy 才有；缺它也能 import 本文件，方便单测解析函数
    from mitmproxy import http
except ImportError:  # pragma: no cover
    http = None  # type: ignore[assignment]

OUT_PATH = os.environ.get("BILLING_AUDIT_OUT", "billing-audit.jsonl")
TARGET_PATH = "/v1/messages"


def _canon(obj) -> bytes:
    """不排序、不加空格：缓存前缀是按字节比对的，排序会掩盖真实差异。"""
    return json.dumps(obj, ensure_ascii=False, separators=(",", ":")).encode("utf-8")


def _merge_usage(dst: dict, src: dict) -> None:
    """流式 usage 分片合并：非零值覆盖，嵌套 dict 递归。"""
    for k, v in src.items():
        if isinstance(v, dict) and isinstance(dst.get(k), dict):
            _merge_usage(dst[k], v)
        elif v or k not in dst:
            dst[k] = v


def _usage_from_sse(body: bytes) -> dict:
    """从 SSE 里抠 message_start / message_delta 的 usage。"""
    usage: dict = {}
    for line in body.splitlines():
        if not line.startswith(b"data:"):
            continue
        try:
            ev = json.loads(line[5:].strip())
        except json.JSONDecodeError:
            continue
        if isinstance(ev, dict) and isinstance(ev.get("message"), dict):
            _merge_usage(usage, ev["message"].get("usage") or {})
        if isinstance(ev, dict) and ev.get("type") == "message_delta":
            _merge_usage(usage, ev.get("usage") or {})
    return usage


class BillingAudit:
    def __init__(self) -> None:
        self.fh = open(OUT_PATH, "a", encoding="utf-8", buffering=1)

    def done(self) -> None:
        self.fh.close()

    def response(self, flow: "http.HTTPFlow") -> None:
        if not flow.request.path.startswith(TARGET_PATH):
            return
        req, res = flow.request, flow.response
        body = req.get_text(strict=False) or ""
        try:
            payload = json.loads(body)
        except json.JSONDecodeError:
            return

        tools = payload.get("tools") or []
        system = payload.get("system")
        thinking = payload.get("thinking")
        prefix = _canon({"tools": tools, "system": system})

        raw = res.get_content(strict=False) or b""
        ctype = res.headers.get("content-type", "")
        if "text/event-stream" in ctype:
            usage = _usage_from_sse(raw)
        else:
            try:
                usage = (json.loads(raw) or {}).get("usage") or {}
            except json.JSONDecodeError:
                usage = {}

        rec = {
            # 客户端版本决定 system prompt 与工具集，升级会把它整段换掉
            "ts": round(time.time(), 3),
            "client_version": req.headers.get("x-anthropic-billing-header", "").split("cc_version=")[-1].split(";")[0]
            or req.headers.get("user-agent", ""),
            "request_id": res.headers.get("request-id", ""),
            "model": payload.get("model"),
            "max_tokens": payload.get("max_tokens"),
            "thinking": (thinking or {}).get("type"),
            "effort": (payload.get("output_config") or {}).get("effort"),
            "stream": bool(payload.get("stream")),
            "n_messages": len(payload.get("messages") or []),
            "n_tools": len(tools),
            "system_bytes": len(_canon(system)) if system is not None else 0,
            "tools_bytes": len(_canon(tools)),
            "prefix_sha256": hashlib.sha256(prefix).hexdigest(),
            "usage": {
                "input_tokens": usage.get("input_tokens", 0),
                "cache_creation_input_tokens": usage.get("cache_creation_input_tokens", 0),
                "cache_read_input_tokens": usage.get("cache_read_input_tokens", 0),
                "output_tokens": usage.get("output_tokens", 0),
                "cache_creation": usage.get("cache_creation") or {},
                "thinking_tokens": (usage.get("output_tokens_details") or {}).get("thinking_tokens", 0),
            },
        }
        self.fh.write(json.dumps(rec, ensure_ascii=False) + "\n")


addons = [BillingAudit()]
```

三个坑：其一，别开流式直通（`flow.response.stream` / `stream_large_bodies`），否则响应 body 不整体进内存，usage 会丢；其二，中断的流可能不发 usage，把四个 token 字段全 0 的行单独挑出来，别当成「免费请求」；其三，只记 `prefix_sha256` 不记正文就够判断「前缀有没有被动过」。

**A/B 设计**是结论含金量的来源：请求体里 `model` 用完整快照 ID，不用别名；同一仓库、同一 commit、同一工作目录；effort、thinking、MCP 与插件集合都不动（任何一项都是独立的缓存失效原因）；每组 N ≥ 20，比中位数和 p95，不比单次；冷热分开统计——第一条请求必然是缓存写入（1.25× 或 2×），别把它算成「升级导致变贵」；指标用 **cost per task** 而不是 cost per request，新版可能把同一个任务拆成更多步，单请求更便宜、总量更贵。**[为什么重要]** 没有这套控制，你测到的差异可能来自 git status 变了一行，而不是版本本身。

**算账**：把 JSONL 按（客户端版本、模型）分组，对四个 token 字段求和，乘上档位单价。单请求的极简核算（Python 3 可运行，价格为 2026-11-30 检索值，口径：40k 前缀 + 2k 未缓存尾部 + 1k 输出，Sonnet 4.6）：

```python
P, READ, OUT = 3.00, 0.30, 15.00  # 基础输入 / 缓存读取 / 输出，$ per 百万 token
prefix, tail, output = 40_000, 2_000, 1_000

warm = (prefix * READ + tail * P + output * OUT) / 1e6   # 前缀全部命中缓存
cold = ((prefix + tail) * P + output * OUT) / 1e6        # 前缀全部按基础价重算

print(f"warm=${warm:.5f} cold=${cold:.5f} ratio={cold / warm:.2f}x")
# 输出：warm=$0.03300 cold=$0.14100 ratio=4.27x
```

分组汇总脚本在合成数据上的实测输出（两组 token 量级相同，只有缓存命中率不同；数据用于验证脚本，不是真实案例）：

```text
| 客户端版本 | 模型              | 请求数 | 每请求中位$ | p95$   | 缓存读取占比 | 冷请求 |
| 2.1.280   | claude-sonnet-4-6 | 20    | 0.0297     | 0.0309 | 98.1%       | 0     |
| 2.1.288   | claude-sonnet-4-6 | 20    | 0.1746     | 0.1758 | 0.0%        | 20    |
```

每请求中位成本 0.0297 → 0.1746，**5.9 倍**——token 量一样，变的只有命中率。这就是「token 没变、账单翻几倍」的算术本体。

## 4 判据表：四个候选，一眼定位

| 症状 | 嫌疑乘数 | 去日志里看什么 | 处置 |
|---|---|---|---|
| token 数几乎没变，账单翻几倍 | 缓存命中率归零 | `cache_read_input_tokens` 是否掉到 0（OpenAI 侧：`prompt_tokens_details.cached_tokens`；官方判据：读写两字段同时为 0 即没缓存上） | 比对升级前后的 `prefix_sha256`；动态内容挪出前缀 |
| 同一个操作用量翻倍 | 请求扇出（重试/并行/子代理） | 一个用户 turn 对应几条请求；相邻请求的间隔是否像重试 | 从原始请求流数条数，别信事件流 |
| 请求数不变，输入 token 翻倍 | 前缀变长（工具 schema / 记忆注入） | 请求体 system 段与 tools 段的字节数 | 查新版 system prompt、工具定义的变更 |
| 输出 token 翻倍 | thinking / max_tokens | `output_tokens_details.thinking_tokens`、`reasoning_tokens`、输出长度分布 | 查 effort 默认档位是否被换 |
| 全部正常但钱变多 | 单价档位换了 | body 里的 `model` 字段是不是你以为的那个 | 锁完整快照 ID |

第一行的症状为什么几乎只能是缓存？因为另外三个乘数都会在 token 数上留下痕迹：请求变多则条数变多，前缀变长则输入变大，输出变长则输出变大；唯独命中率变化，token 数一个不动，只是每个 token 落进的价格档从 0.1× 变成 1.0×。按 token 数怎么算都对不上账，就是它。但记住这是**筛查不是定罪**：多个原因可以叠加，要按表逐项排除。

**[为什么重要]** 不用等任何人承认问题，拿自己的日志就能把账单归因到具体乘数。

## 5 把它变成每月例行：5 条规矩

1. **升级前后各跑一次基线**：同一 prompt，每组 N ≥ 20，落成 JSONL（第 3 节）。
2. **全链路留原始请求日志**：只落哈希、计数与 usage，不落正文（第 3 节）。
3. **锁模型快照，不用别名**：request body 里的 `model` 写完整快照 ID（第 2 节「被乘数」条）。
4. **动态内容放 prompt 尾部**：时间戳、随机 id、git status 这类每请求都变的东西，别出现在前缀头部（第 2 节乘数三）。
5. **按 cost per task 做预算，每月与供应商账单对账**（第 3 节 A/B 设计、第 4 节判据表）。

订阅制的「配额」和 API 的「token」是两种货币，官方没有公开的换算公式，本文不编一个。但机制共通——升级改掉的往往不是你用了多少，而是尺子怎么量。把尺子量出来，「4 倍」就只是一道乘法题。

## 参考

1. Anthropic 官方定价（五档价目，检索日 2026-11-30）：<https://platform.claude.com/docs/en/about-claude/pricing>
2. Anthropic prompt caching（前缀逐字节一致、最小长度分档、TTL、usage 字段语义）：<https://platform.claude.com/docs/en/build-with-claude/prompt-caching>
3. Anthropic extended thinking（budget_tokens 渲染进 prompt、改 budget 失效缓存）：<https://platform.claude.com/docs/en/build-with-claude/extended-thinking>
4. Anthropic thinking 计费（thinking 按输出计费、effort 默认档）：<https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost>
5. Claude Code prompt caching（9 条失效动作含「升级 Claude Code」、环境指纹进前缀、子代理独立缓存）：<https://code.claude.com/docs/en/prompt-caching>
6. Claude Code OTel 监控（环境变量、指标名、raw API bodies、重试默认 10 次且中间无事件）：<https://code.claude.com/docs/en/monitoring-usage>
7. Claude Code 成本管理（`/usage` 的 Prompt cache 面板）：<https://code.claude.com/docs/en/costs>
8. Claude Code CHANGELOG：<https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md>
9. OpenAI prompt caching（最小 1,024、写读倍率、整个渲染前缀必须匹配）：<https://developers.openai.com/api/docs/guides/prompt-caching>
10. OpenAI Chat Completions usage 字段定义：<https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/retrieve>
11. OpenAI reasoning（effort 与 reasoning tokens 计费）：<https://developers.openai.com/api/docs/guides/reasoning>
12. Gemini API context caching（最小门槛、total_cached_tokens）：<https://aistudio.google.com/docs/caching>
13. Vertex context caching 概览（折扣分档、存储与 TTL）：<https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/context-cache/context-cache-overview>
14. claude-code #16856（2.1.1 版 5h 配额 4x+ 速度耗尽，标题「4 倍」的公开锚点）：<https://github.com/anthropics/claude-code/issues/16856>
15. claude-code #48050（2.1.71→2.1.101 system prompt 三倍、配额约 3x）：<https://github.com/anthropics/claude-code/issues/48050>
16. claude-code #99096（1h 热缓存 1.6 分钟后全丢，cache_read=0）：<https://github.com/anthropics/claude-code/issues/99096>
17. claude-code #68900（cch= 随机数污染前缀，命中率 0%→99.7%）：<https://github.com/anthropics/claude-code/issues/68900>
18. cline #5671（Cline 3.25 升级后 API 成本突增的同类报告）：<https://github.com/cline/cline/issues/5671>
19. mitmproxy addon 事件模型（request/response、-s 加载）：<https://docs.mitmproxy.org/stable/addons-overview>
