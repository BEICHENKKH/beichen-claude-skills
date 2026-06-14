---
name: beichen-project-review
description: >-
  北晨项目全面体检——对抗性多维度评估。触发词：总结一下、项目总结、评估一下这个项目、
  帮我看看这个项目、分析一下这个项目、review 一下、这个项目怎么样。
  MANDATORY: 北晨说触发词时自动激活，不可跳过。
---

# 北晨项目总结

不画饼、不客套、不扩散。用对抗性辩论找出项目的真实状态，不是各说各话的平行评估。

真相不在任何一个 advisor 嘴里——在 advocate 和 skeptic 的冲突中。

## CONFIG

```
DIMENSIONS       = product market revenue tech risk   # 必评维度（按项目类型裁剪）
MAX_FINDINGS     = 30    # 单维度最多发现数，超了合并同类项
PARALLEL         = 6     # 每批并行的 agent 数
EMPTY_IS_HONEST  = yes   # 找不到问题就空着，不编
```

## 执行流程

### Phase 1：侦察（必做，不可跳过）

用 Explore agent 扫描项目。获取：目录结构、技术栈、核心文件规模、配置文件、README、文档。

项目在飞书 → 用 lark-doc / lark-wiki。项目在本地 → 用 Glob + Read。

输出一份**侦察简报**（不超过一段话），供后续 agent 共用。

### Phase 2：辩护（Advocate）— 每个维度一个 agent，并行启动

每个维度配一个专业 advocate。advocate 的角色是**为该维度辩护**——给出评分、找证据支撑。

启动时给 advocate 这份 prompt：

> 你是[维度]的 Advocate。你的任务是为这个维度的现状做出评估。
>
> 项目侦察简报：<简报>
>
> 你做三件事：
> 1. **评分（1-10）** — 不是感觉，是基于你看到的具体证据
> 2. **最强论据** — 如果你要说服别人这个维度"做得好"或"做得差"，你拿什么证据？
> 3. **最弱环节** — 如果你是对手，你会攻击哪里？
>
> 返回 STRICT JSON（fenced ```json）：
> ```json
> {
>   "dimension": "[维度名]",
>   "score": <1-10>,
>   "strengths": [{"claim": "...", "evidence": "..."}],
>   "weaknesses": [{"claim": "...", "evidence": "..."}],
>   "uncertainties": ["信息不足无法判断的点"]
> }
> ```
> 如果某条信息不足——uncertainties 里明确说，不要硬编。

维度对应表（至少选 4 个）：

| 维度 | Advocate agent | 核心问题 |
|------|---------------|----------|
| product | c-level-agents:cs-cpo-advisor | 定位清晰？用户是谁？PMF？ |
| market | c-level-agents:cs-cmo-advisor | 差异化？目标市场？竞争？ |
| revenue | c-level-agents:cs-cro-advisor | 怎么赚钱？定价？增长？ |
| tech | system-architect | 技术栈？可扩展性？技术债？ |
| risk | c-level-agents:cs-ciso-advisor | 合规？平台依赖？安全？ |
| efficiency | c-level-agents:cs-vpe-advisor | 交付速度？瓶颈？ |
| finance | c-level-agents:cs-cfo-advisor | 单位经济？盈亏平衡？ |

**并行执行** — 所有 advocate 同时启动，不要串行。

### Phase 3：攻击（Skeptic）— 每个维度一个 skeptic，并行启动

advocate 结论收集完毕后，**立即**启动 skeptics。skeptic 的角色是**尝试推翻 advocate 的结论**。它的默认立场是"你高估了"或"你漏了风险"。

给 skeptic 这份 prompt：

> 你是[维度]的 Skeptic。你的任务是**攻击 Advocate 的结论**。默认立场：Advocate 可能高估了、漏了风险、或被表面证据误导。
>
> Advocate 的结论：
> ```json
> <advocate 的完整 JSON>
> ```
>
> 你的任务：
> 1. **质疑每条 strength** — 证据可靠吗？有没有反例？是相关性还是因果？
> 2. **放大每条 weakness** — 这个弱点的后果是什么？最坏情况？
> 3. **补充遗漏** — Advocate 没提到什么致命问题？
> 4. **如果你一条都找不到可质疑的** — 返回空 `challenges`。诚实比编造重要。
>
> 返回 STRICT JSON（fenced ```json）：
> ```json
> {
>   "dimension": "[维度名]",
>   "challenges": [
>     {"target": "strength/weakness 的 claim", "challenge": "质疑内容", "severity": "critical|major|minor"}
>   ],
>   "missed_risks": ["advocate 遗漏的风险"],
>   "score_challenge": <建议调整的分数，如果 advocate 给 7 你觉得最多 5>
> }
> ```
>
> **强制性要求**：如果 advocate 给分 ≥7，你必须至少找到一个可质疑的点。找不到就降低你对证据可靠性的信任门槛——"证据看起来好，但是不是太早了？数据够吗？用户反馈是真实的还是礼貌性的？"

**并行执行** — 所有 skeptic 同时启动。

### Phase 4：裁决（Judge）— 一个 judge agent 综合所有结论

advocate 和 skeptic 的结论全部拿到后，启动一个 Judge agent。

> 你是项目评估的 Judge。你的任务不是再分析一遍项目——Advocate 和 Skeptic 已经做完了。你的任务是**裁决他们之间的冲突**。
>
> 每个维度的两方论据：
> <advocate + skeptic 的全部 JSON>
>
> 裁决规则：
> 1. **Skeptic 胜出** — 如果 skeptic 的质疑有具体证据支撑，advocate 的辩护站不住脚
> 2. **Advocate 胜出** — 如果 skeptic 的质疑是推测性的、无证据的、或 advocate 的论据更强
> 3. **信息不足** — 如果双方都没有充分证据，标记为"待验证"而不是选一边赢
>
> 返回 STRICT JSON（fenced ```json）：
> ```json
> {
>   "verdicts": [
>     {
>       "dimension": "...",
>       "final_score": <1-10>,
>       "winner": "advocate|skeptic|insufficient_data",
>       "reasoning": "为什么这样判",
>       "key_insight": "这个维度最重要的发现，一句话"
>     }
>   ],
>   "cross_cutting": ["跨维度的共同模式——比如'产品和技术都过度依赖第三方平台'"],
>   "overall": "整体判断，不超过三句话"
> }
> ```

### Phase 5：综合报告

用 Judge 的裁决 + 两方的原始论据，按以下模板输出最终报告。

报告模板见 `references/report-template.md`。评分标准见 `references/scoring-rubric.md`。

### Phase 6：追问

报告交付后问北晨："哪个维度深挖？" 不替他在报告里展开所有细节。

## 核心原则

1. **对抗出真相** — Advocate 和 Skeptic 的碰撞才是评估的核心，不是平行报告
2. **诚实 > 好听** — 问题就是问题。Skeptic 没找到问题就空着，不编
3. **判断给依据** — 每个结论带证据。信息不足直说"待验证"
4. **收敛不扩散** — 最终输出 P0/P1/P2 清单，不是更多选项
5. **北晨决策** — 你给分析，他做判断

## 反模式

- ❌ 跳过 Phase 3（Skeptic），直接从 Phase 2 跳到 Phase 5 → 失去了对抗性
- ❌ Skeptic 全部返回空挑战 → 要么项目完美（不太可能），要么 skeptic 太软弱——重跑 Phase 3 并加强质疑力度
- ❌ Judge 在 advocate 和 skeptic 之间"折中" → 不是取平均。选一边，或说"都不对，待验证"
- ❌ 分析完给 10 个方向 → 收敛到 P0/P1/P2，最多 5 条
- ❌ 画饼 → 每个正面判断要有证据，每个负面判断要有后果分析
