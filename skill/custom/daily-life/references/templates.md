# 默认模板（兜底）

当 `templates/` 目录下的模板文件不存在时，使用以下默认内容创建文件。

---

## 每日记录模板（journal）

```markdown
---
date: {{date}}
type: journal
tags: []
---

# {{date}}

## 工作

-

## 生活

-

## 想法

-

## 明日

- [ ]
```

---

## 心得模板（insight）

```markdown
---
date: {{date}}
type: insight
status: raw
tags: []
related: []
---

# {{title}}

（原话照录，只做断句，不扩写）
```

---

## 问答模板（qa）

```markdown
---
date: {{date}}
type: qa
status: raw
tags: []
---

# {{title}}

## 我问的

（问题原文）

## 答案要点

- 
```

---

## 派生综合模板（synthesis）

```markdown
---
date: {{date}}
type: synthesis
status: raw
tags: []
---

# {{title}}

> 这是派生内容，不是新的原话。

## 条目

- 

## 还悬着的地方

- 
```

---

## 决策模板（decision）

```markdown
---
date: {{date}}
type: decision
status: raw
tags: []
related: []
---

# {{title}}

（原话照录，只做断句，不扩写）
```

---

## 周回顾模板（review）

```markdown
---
date: {{date}}
type: review
tags: [回顾]
---

# {{year}} 第{{week}}周回顾

## 本周主线

## 值得记住的

-

## 卡住的地方

-

## 认知变化

## 下周一件事

-
```

---

## 月回顾模板（review）

```markdown
---
date: {{date}}
type: review
tags: [回顾]
---

# {{year}}年{{month}}月回顾

## 总览

## 最有价值的三件事

1.
2.
3.

## 反复出现的主题

## 认知变化

-

## 下月方向

（一个核心意图）
```