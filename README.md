# SOLCAT

> "推理，是一件很酷的事。"

## 关于我

专注 **专家系统与规则引擎**、**AI Agent 工具**、**纯前端零依赖应用** 的开发者。习惯把复杂逻辑做成点开就能用的东西，也喜欢在每个项目里藏一个 ASCII 署名彩蛋。

## 我在做什么

**1. 专家系统系列**
自研 SOLCAT 推理内核，完整实现产生式规则系统的核心能力：正向链 / 反向链推理、MYCIN 确信度因子（CF）合成、优先级冲突消解、解释追踪、知识库序列化。在医疗问诊、宠物健康、植物病虫害、汽车故障、菜谱搭配、职业规划、安全研判、逻辑谜题等 10 余个场景落地，并配有一体化的可视化开发工作台。

**2. AI Agent Skills**
面向 Claude Code / WorkBuddy 等 Agent CLI 的技能包，包含 143 题的海龟汤（水平思考谜题）主持人，以及摄影后期、设计成长等场景化方法论。

**3. 纯前端零依赖工具**
单文件 HTML / PWA，零构建、零依赖、离线可用：计算器、密码生成器、单位换算、番茄钟、便签本、像素画板、打字测速等 30 余个。

**4. Web 3D 与游戏**
Three.js 3D 中国文旅地图、国风水墨横版跑酷（18 个历史时代关卡）、Windows 7 网页仿真桌面、极简禅意小游戏合集。

## 代表项目

| 项目 | 一句话 |
| --- | --- |
| [qingtu-travel-v2](https://github.com/solcat1007/qingtu-travel-v2) | 3D 中国文旅地图 · Vue 3 + Vite + Three.js，零后端纯静态站点 |
| [open-problems-in-cs](https://github.com/solcat1007/open-problems-in-cs) | 计算机科学 100 个开放问题的结构化研究档案库 |
| [expert-studio](https://github.com/solcat1007/expert-studio) | 专家系统可视化工作台：图形化编辑规则、实时推理沙盒 |
| [expert-system](https://github.com/solcat1007/expert-system) | SOLCAT 专家系统内核（Python，零依赖，可教学） |
| [solcat-skills](https://github.com/solcat1007/solcat-skills) | 个人 Agent Skills 集合（9 个正式 + 1 个彩蛋） |
| [haitao-puzzle](https://github.com/solcat1007/haitao-puzzle) | 海龟汤 AI Agent 主持人技能包 · 143 道带完整汤底 |
| [win7-web](https://github.com/solcat1007/win7-web) | 纯 HTML / CSS / JS 的 Windows 7 网页仿真桌面 |
| [mini-tools](https://github.com/solcat1007/mini-tools) | 29 个纯前端实用工具集 |
| [sushixing](https://github.com/solcat1007/sushixing) | 溯世行 · 国风水墨横版跑酷（Canvas） |
| [game-minimal](https://github.com/solcat1007/game-minimal) | 极简禅意 · 6 款白底黑线单文件小游戏 |

## 专家系统矩阵

所有 `*-expert` 项目共用同一套 SOLCAT 推理内核（正向链 / 反向链 / MYCIN CF / 冲突消解 / 解释追踪）：

| 项目 | 领域 | 规则数 |
| --- | --- | --- |
| [med-expert](https://github.com/solcat1007/med-expert) | 常见症状问诊 | 20+ |
| [pet-expert](https://github.com/solcat1007/pet-expert) | 猫狗健康问诊 | 26 |
| [plant-expert](https://github.com/solcat1007/plant-expert) | 植物病虫害诊断 | — |
| [car-expert](https://github.com/solcat1007/car-expert) | 汽车故障诊断 | 32 |
| [chef-expert](https://github.com/solcat1007/chef-expert) | 菜谱搭配 | 28 |
| [career-expert](https://github.com/solcat1007/career-expert) | IT 职业规划 | 27 |
| [sec-expert](https://github.com/solcat1007/sec-expert) | 网络安全事件研判 | — |
| [logic-puzzle-expert](https://github.com/solcat1007/logic-puzzle-expert) | 逻辑推理谜题 | 21 × 3 |
| [expert-lottery](https://github.com/solcat1007/expert-lottery) | 规则驱动抽奖 | 15 |

> 以上均为科普 / 教学演示项目，不构成医疗、维修、安全或职业方面的专业建议。

## 技术栈

- **前端**：JavaScript / TypeScript · Vue 3 · Vite · Three.js · Canvas · PWA · 原生 CSS3
- **后端 / 工具**：Python（tkinter / Flask）· Node.js · Express · SQL.js
- **领域**：专家系统 · 产生式规则 · MYCIN 确信度因子 · 正向 / 反向链推理 · AI Agent Skills

---

所有仓库均带 README；纯前端项目可直接部署 GitHub Pages。
