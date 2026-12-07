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

## 背景

## 结论

## 能用在哪

## 待验证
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

# 决策：{{title}}

## 背景

## 选项

| 方案 | 好处 | 代价 |
|------|------|------|
| A |  |  |
| B |  |  |

## 选择

## 理由

## 赌注

## 复查时间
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