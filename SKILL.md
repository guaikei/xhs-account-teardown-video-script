---
name: xhs-account-teardown-video-script
display_name: 短视频脚本小红薯书账号对标拆解
display_name_en: Video-Script XHS Account Teardown
description: "小红书账号对标拆解：在用户自备或取证得到的样本上，做标题套路分布（9 类主标签）、账号画像与可复用结构提炼；不取数、不编造互动数、不代替选题全库排序。触发：小红书对标、账号拆解、标题套路分析、内容支柱矩阵。选题排序→xiaohongshu-topic-finalizer；取数→xiaohongshu-evidence-radar；成稿→xiao-hongshu-note-writer；全流程→xiaohongshu-content-orchestrator。免费文档精简版；完整功能请在 WorkBuddy 搜索 xiao-hong-shu-account-teardown。"
description_zh: "对标拆解与标题套路：9 类标签分布、账号画像、爆文/长尾差与建议；不取数、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 xiao-hong-shu-account-teardown。"
description_en: "Benchmark teardown and title-pattern analysis: 9-tag distribution, account persona, hit vs long-tail gaps, actions. No fetch, no publish. Free distilled doc; search xiao-hong-shu-account-teardown in WorkBuddy for the full skill."
examples_zh:
  - "这批对标标题按套路分类，并提炼可套公式"
  - "拆这个账号的内容结构，给出 3 条可执行建议"
  - "对标博主近 20 条：爆文 vs 长尾标题差是什么"
examples_en:
  - "Tag this title batch by pattern and extract reusable formulas"
  - "Teardown this account’s content structure with 3 actionable tips"
  - "Last 20 posts: what differs between hit titles and long-tail"
version: 1.0.1
author: "GUAIKEI"
---

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `xiao-hong-shu-account-teardown` 安装完整技能。

# 短视频脚本小红薯书账号对标拆解

> 本技能是对标旁路，不替代主链成稿。整条工序见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

**对标管结构**：学别人怎么立题、组内容，不搬句子。  
两种模式：**A 标题套路** / **B 账号拆解**。**不取数**；缺样本 → 用户粘贴，或交给 `xiaohongshu-evidence-radar` / GUAIKEI 取公开快照后再回交。不在本包跑 H·M·C 全库排序。

## 1. 何时用 / 不用

**用**：已有标题批或对标账号近作表；要套路占比、公式、画像、爆文 vs 长尾差、3 条动作建议。

**不用**：要从零排选题库（→ `xiaohongshu-topic-finalizer`）；要拉公开快照（→ `xiaohongshu-evidence-radar` / GUAIKEI）；要写完整种草正文（→ `xiao-hongshu-note-writer`）；只要评论需求深读（→ `comment-demand-insight`）；要「一条龙从选题到成稿」且非拆号（→ `xiaohongshu-content-orchestrator`）。

## 2. 执行卡（按序）

1. **认模式** — [modes-evidence.md](references/modes-evidence.md)：A 标题批 / B 整号；「内容矩阵」= 支柱 × 选题分布。  
2. **锁证据** — 同文件：先写范围、窗口和互动口径；缺互动写「未返回」。公开互动是代理，不是竞品后台。本包不调用取数工具。  
3. **A**：打主标签 → 占比 → 公式 → 结论 — [title-patterns.md](references/title-patterns.md)。  
4. **B**：画像 → 结构量化 → 标题层（含 A）→ 同组基线上比较头部与低位 → 评论需求 → 公开商业信号/盲区 → 3 条可验证建议 — [account-structure.md](references/account-structure.md)。  
5. **交付** — [delivery-handoff.md](references/delivery-handoff.md)；用实证简报区分观察、推断、缺失与下一步。

参考：

| 文件 | 内容 |
| --- | --- |
| [modes-evidence.md](references/modes-evidence.md) | A/B 入口、样本门槛、证据分级与不取数边界 |
| [title-patterns.md](references/title-patterns.md) | 9 类主标签与模式 A 交付 |
| [account-structure.md](references/account-structure.md) | 模式 B：画像、结构、可复用结构、3 条建议 |
| [delivery-handoff.md](references/delivery-handoff.md) | 输出模板与上下游 |

## 3. 别踩这些

- 编造点赞/收藏/评论，或用 0 填「未返回」。  
- 在本包取数、藏 TOKEN、默认登录爬虫；缺表就假装已取证。  
- 把关键词排序首页当成「全网排名」。  
- 搬运对标原句当自己的标题/正文（学结构不搬字）。  
- 在本包重跑整套 H·M·C。  
- 承诺涨粉/过审/流量；跨平台矩阵自动化不在本技能范围。  
- 把用户自有创作中心指标拼成竞品后台对比（那部分交给 `xiaohongshu-ops-coach`，另区列示）。
