# Kxuejie-Case-Review

K 学姐的 Case Interview 点评复盘 skill。

把 Case mock 的录音转文字文稿丢进去，它会自动识别面试官和面试者，判断题型，并生成一份完整复盘：真实水平、关键问题、框架漏点、下一步怎么练，都直接说清楚。全部内容完成后，还可以生成一份离线可打开、方便保存和打印的专属 HTML 报告。

可在 Claude Code、Codex、Cursor、Trae Solo 等任意支持 skill / system prompt 的 Agent 上使用。

KS = K Xuejie Skill。`KS-case-review` 是 K 学姐咨询 skill 系列的第一个工具。

作者：K 学姐（[小红书](https://xhslink.com/m/4evgCZqfNRR)｜全网同名「K 学姐」，可自行搜索）

所有内容开放，可以直接安装使用，也可以只取 `SKILL.md` 和参考库，放进你自己的 Agent 工作台。

---

## 这个 skill 做什么

`KS-case-review` 用来复盘战略咨询 Case Interview 的一问一答文稿。

它不是泛泛地说“表达不错”“框架还行”，而是按真实 Case 面试标准，逐段看候选人的动作：

- clarify 有没有问对
- 框架有没有说清楚
- 表达是不是结论前置
- 有没有强观点和 brainstorm 支撑
- 计算流程是否规范
- 行业认知是否够用
- 有没有主动推进 case
- 最后 recommendation 是否站得住

输出会直接引用文稿里的具体原话，让学员知道自己到底哪句话、哪个动作出了问题。

---

## 输入什么

输入一段 Case mock 的录音转文字文稿即可。

可以是：

- 直接粘贴在对话里
- 本地 `.txt` / `.md` 文稿路径
- 带有 `面试官 / 学员`、`Q / A`、`SPEAKER_00 / SPEAKER_01` 等标签的原始转录文本

即使文稿只有 `SPEAKER_00`、`SPEAKER_01` 这种标签，skill 也会先根据内容自动判断谁是面试官、谁是面试者。

---

## 输出包含哪些部分

### 1. 六维打分

从 6 个维度给出 10 分制评分：

- Clarify 质量
- 框架介绍方式
- 表达凝练度 / 结论前置
- 观点强度、佐证与主动推进
- 计算流程
- 行业认知

每个维度都会写：

- 分数
- 一句话判断
- 文稿证据
- 具体改进动作

### 2. 框架质量诊断

单独判断候选人的框架本身是否对齐 case 核心问题。

这里会区分两件事：

- “框架有没有讲清楚”
- “框架本身是不是好”

很多候选人能说出一个框架，但漏掉最关键的 branch。这个部分专门抓这种问题。

### 3. Case 拆解关键漏点

对照内置标准框架库，挑出 2-4 个真正影响结论的漏点。

不会把标准答案整篇倒出来，只抓最关键的地方：

- 漏了什么
- 为什么重要
- 如果没漏，结论会怎么变

### 4. 一句话总结

用一句话戳中本场最大的核心问题。

例如：

> 你不是不会拆 M&A，你是把 PE 收购做成了普通公司买资产：看了市场和标的，却没回答 PE 到底靠什么赚钱。

### 5. 重大问题清单

从整场表现里挑 2-4 个最严重的问题，按严重程度排序。

每个问题都会写：

- 问题是什么
- 文稿证据是什么
- 真实面试里会造成什么后果

### 6. 重点提升方向和练习建议

不会给空泛建议，比如“加强商业思维”。

它会判断学员现在最该补的是：

- 基础动作：clarify、框架、计算、表达
- 还是进阶能力：行业认知、观点强度、brainstorm、case leadership

然后给 3-5 个具体练习动作，以及下一道 case 就能马上用的快招。

### 7. 可选专属 HTML 报告

复盘和可选的商业认知速览都处理完后，skill 会在最后一步询问是否生成 HTML。

生成的报告：

- 收录本次完整复盘；做过商业认知速览时也会一并收录
- 使用 KS Skill 的浅米白、近黑蓝、低饱和蓝紫“问题杂志”视觉体系
- 单文件、UTF-8、无外部依赖，可以离线打开
- 适配桌面和手机阅读，并支持打印或另存为 PDF
- 不包含课程、价格或产品广告

---

## 商业认知速览

做完“你刚才表现如何”的复盘后，skill 还可以继续做一份「商业认知速览」。

这部分不是继续点评表现，而是用内置标准框架库分析这道 case 本身，接近一份轻量版标准答案。

它会补上：

- 这道 case 的关键行业认知
- 标准框架应该怎么搭
- 文稿里哪些点已经给了，哪些点应该继续 brainstorm
- 候选人的弱表达应该怎么改成“假设 + 判断”
- 1-2 条顾问视角的建议
- 这道 case 的精炼结论

它解决的是另一个问题：不只知道“我哪里做错了”，还知道“这道题本来应该怎么想”。

---

## 如何安装

### 通用安装方式（适用于 Codex / Claude Code）

如果你使用支持 skills 的 Agent，可以把这个仓库 clone 到你的 skills 目录。

示例：

```powershell
git clone https://github.com/Kxuejie/Kxuejie-Case-Review.git "$env:USERPROFILE\.agents\skills\ks-case-review"
```

目录结构应类似：

```text
ks-case-review/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── case-review-report-template.html
└── reference/
    ├── Case框架库-精简版.md
    ├── 常见问题与练习库.md
    └── HTML报告生成规范.md
```

### 手动安装

也可以下载这个仓库，把整个文件夹放到你的 skill 目录里。

至少需要保留：

- `SKILL.md`
- `reference/Case框架库-精简版.md`
- `reference/常见问题与练习库.md`

如果需要生成专属 HTML 报告，还要保留：

- `reference/HTML报告生成规范.md`
- `assets/case-review-report-template.html`

---

## 如何使用

在对话里触发：

```text
KS-case-review
```

或者直接说：

```text
用 KS-case-review 帮我复盘这段 case 面试录音文稿。

<粘贴文稿>
```

也可以说：

```text
这段 case 录音转文字帮我看看，指出学员真实水平和下一步怎么练。
```

复盘与可选速览结束后，按最后一步提示选择“生成 HTML 报告”即可得到文件。

---

## 内置内容

这个 skill 由四部分组成：

### 1. 复盘工作流

定义完整复盘流程：

- 识别角色
- 识别题型
- 调用标准框架
- 六维打分
- 框架诊断
- 问题清单
- 练习建议
- 可选商业认知速览

### 2. Case 框架库

内置 9 类常见 Case 框架骨架：

- Market Sizing
- Profitability
- Growth Strategy
- Market Entry
- Pricing
- M&A
- Operations
- New Product Launch
- Opportunity Assessment

### 3. 常见问题与练习库

整理 Case 面试里高频出现的问题，包括：

- clarify 漏目标
- 框架层级没说清
- brainstorm 不足
- 推进太被动
- 计算流程不完整
- 风险和下一步缺失
- 行业认知薄

并配套具体练习方法。

### 4. HTML 报告母版

内置响应式单文件 HTML 母版和生成规范，把本次复盘完整转换为方便保存、浏览和打印的专属报告。

---

## About K 学姐

K 学姐是 Ex-MBB 咨询顾问，长期分享战略咨询面试、Case 训练和商业思维内容。

这个 skill 基于 K 学姐日常做 Case 复盘的标准流程整理而成，目标是让每一次 mock 后的反馈更具体、更严格，也更能落到下一步练习。

小红书：[K 学姐](https://xhslink.com/m/4evgCZqfNRR)  
全网同名「K 学姐」，可自行搜索。
