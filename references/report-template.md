# 报告模板

Judge 裁决完成后，按此模板输出评估报告。

## 结构

```markdown
## 📊 [项目名称] 评估报告

> [Judge 的 overall 判断]

---

### 🎯 产品策略（Advocate: X/10 → Skeptic 挑战 → Judge: Y/10）
**Advocate 论据：** [最强的 strength]
**Skeptic 质疑：** [最有杀伤力的 challenge]
**裁决：** [Judge reasoning，为什么判这个分数]
**关键发现：** [key_insight]

### 📈 市场定位（Advocate: X/10 → Skeptic 挑战 → Judge: Y/10）
同上结构

### 💰 营收模型（Advocate: X/10 → Skeptic 挑战 → Judge: Y/10）
同上结构

### 🔧 技术架构（Advocate: X/10 → Skeptic 挑战 → Judge: Y/10）
同上结构

### ⚠️ 风险分析（Advocate: X/10 → Skeptic 挑战 → Judge: Y/10）
同上结构

---

### 🔍 跨维度发现
[Judge 的 cross_cutting patterns]

---

### 🔥 优先级行动清单

| 优先级 | 行动 | 依据 | 预计耗时 |
|--------|------|------|----------|
| P0 | [致命问题，不做会死] | [来自哪个维度的判断] | [粗估] |
| P1 | [重要，本月必须做] | [依据] | [粗估] |
| P2 | [锦上添花，有余力再做] | [依据] | [粗估] |

---

### ⚡ 信息缺口
[Judge 标为 insufficient_data 的维度，列出需要补充什么信息]
```

## 注意事项

- 每个维度的分数必须标注 Advocate 原始分和 Judge 最终分，显示对抗过程
- "跨维度发现"是最有价值的部分——如果一个模式在 3 个维度同时出现，那是系统性问题的信号
- P0 最多 2 条。如果 P0 超过 2 条，重新审视哪些是真致命、哪些是焦虑
- "信息缺口"不要省略。北晨需要知道哪些判断是基于不完整信息做出的
