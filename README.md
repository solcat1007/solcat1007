<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=58A6FF&center=true&vCenter=true&random=false&width=500&lines=%F0%9F%91%8B+Hi%2C+I'm+SOLCAT;%E6%8E%A8%E7%90%86%EF%BC%8C%E6%98%AF%E4%B8%80%E4%BB%B6%E5%BE%88%E9%85%B7%E7%9A%84%E4%BA%8B%E2%9C%A8;Expert+Systems+%7C+AI+Agent+Builder" alt="Typing SVG" />
</h1>

<p align="center">
  <a href="https://solcat1007.github.io/"><img src="https://img.shields.io/badge/Portal-solcat1007.github.io-b45309?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://github.com/solcat1007"><img src="https://img.shields.io/badge/GitHub-solcat1007-181717?style=flat-square&logo=github" /></a>
  <img src="https://komarev.com/ghpvc/?username=solcat1007&style=flat-square&color=58a6ff" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/solcat1007?style=flat-square&color=236ad3&labelColor=1155ba&label=Followers" />
</p>

## 关于我

专注 **专家系统与规则引擎**、**形式化推理实验室**、**AI Agent 工具**、**纯前端零依赖应用** 的开发者。习惯把复杂逻辑做成点开就能用的东西，喜欢在每个项目里藏一个 ASCII 署名彩蛋。

- 🧭 **个人开源作品总门户与实时 MYCIN 推理演算台**：**[https://solcat1007.github.io/](https://solcat1007.github.io/)**

## 🔧 技术栈

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/Canvas_API-FF6F00?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" />
</p>

**领域专长**：专家系统 · 产生式规则 · MYCIN 确信度因子 · 贝叶斯因果推理 · Petri 网形式化验证 · 正则自动机 · 约束求解 · AI Agent Skills

## 🚀 账号工程体系（2026 大归类结构）

为保持账号结构清晰、消除多仓冗余，独立微项目与领域子系统已收敛至三大核心母版矩阵仓库，全部公开项目均配备 `README`、开源协议与自动化 CI 门禁：

### 1. 🧠 专家系统工程体系
自研 SOLCAT 推理内核，完整实现产生式规则系统的核心能力：正向链 / 反向链推理、MYCIN 确定度因子（CF）合成、优先级冲突消解、解释追踪、知识库序列化。目前已形成完整三层体系：
- **内核层**：Python 推理内核 [`expert-system`](https://github.com/solcat1007/expert-system)（支持 `pip install` 与 CLI Shell）与矩阵统一 `engine.js`
- **工作台 IDE**：浏览器端可视化规则编辑器与推理沙盒 [`expert-studio`](https://github.com/solcat1007/expert-studio) + 规则驱动抽奖 [`expert-lottery`](https://github.com/solcat1007/expert-lottery)
- **母版矩阵**：[`solcat-expert-matrix`](https://github.com/solcat1007/solcat-expert-matrix) 唯一权威仓库收拢 **41 个领域专家系统**、**1,248 条产生式规则** 与 **1,490,000 条衍生案例资料库**（41 / 41 个领域已达成 10,000 条阶段目标，12 / 41 进入 100,000 条阶段）

### 2. 🧪 形式化推理与约束求解实验室（[`solcat-labs`](https://github.com/solcat1007/solcat-labs)）
将 8 个零第三方依赖的计算机科学形式化引擎收敛于 [`solcat-labs`](https://github.com/solcat1007/solcat-labs)，统一由根目录 `run_all_tests.py` 跨 Python 3.10–3.12 回归测试：
- [`solcat-bayes-net`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-bayes-net) — 贝叶斯信念网、变量消元、Pearl `do()` 图手术干预与 Bayes-Ball 条件独立性探针
- [`solcat-petri-lab`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-petri-lab) — Petri 网并发建模、BFS 可达标识图搜索、最短死锁反例与线性 P-不变量审计
- [`solcat-automata-studio`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-automata-studio) — 递归下降正则编译、Thompson NFA、子集 DFA、Hopcroft 最小化与乘积自动机等价性证明
- [`solcat-csp-vis`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-csp-vis) — 有限域约束满足 Mackworth AC-3 弧相容传播与 MRV+LCV+MAC 求解器
- [`solcat-rete-viz`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-rete-viz) — Charles Forgy Rete 模式匹配网络编译与增量事实断言/撤回
- [`solcat-sat-lab`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-sat-lab) — 零依赖 DPLL 布尔可满足性（单元传播 + 纯文字消除 + N 皇后/图着色归约）
- [`solcat-kb-audit`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-kb-audit) — 产生式知识库 7 项形式化静态一致性审计器
- [`solcat-expert-mcp`](https://github.com/solcat1007/solcat-labs/tree/main/labs/solcat-expert-mcp) — 面向 Claude Code / AI Agent 的零依赖 MCP `stdio` JSON-RPC 2.0 推理服务端

### 3. 🛠️ 纯前端零依赖工具、Agent Skills 与多语言对拍
- [`mini-tools`](https://github.com/solcat1007/mini-tools)：收纳 **29 个开发效率工具 + 14 个独立单页工具与小游戏（`miniapps/`）**，全站 43 款应用支持 PWA 离线使用
- [`haitao-puzzle`](https://github.com/solcat1007/haitao-puzzle) & [`solcat-skills`](https://github.com/solcat1007/solcat-skills)：143 题海龟汤主持人与 9+1 场景化 Agent 技能包
- [`polyglot-tools`](https://github.com/solcat1007/polyglot-tools)：Go / C99 / C++17 / C# (.NET 8) / Rust / Java 六语言同构实现与字节级对拍 CI

### 4. 🎮 Web 3D、桌面仿真与实用 Python CLI
- [`qingtu-travel-v2`](https://github.com/solcat1007/qingtu-travel-v2)（晴途 v3 · 3D 中国文旅与全国交通地图）、[`win7-web`](https://github.com/solcat1007/win7-web)、[`open-problems-in-cs`](https://github.com/solcat1007/open-problems-in-cs)、[`sushixing`](https://github.com/solcat1007/sushixing)、[`game-minimal`](https://github.com/solcat1007/game-minimal)
- Python 工具：[`pr-trim`](https://github.com/solcat1007/pr-trim) · [`subtitle-converter`](https://github.com/solcat1007/subtitle-converter) · [`video-inspector`](https://github.com/solcat1007/video-inspector) · [`lottery-site`](https://github.com/solcat1007/lottery-site) · [`wechat-bot`](https://github.com/solcat1007/wechat-bot)

## ⭐ 核心公开仓库总览

| 仓库 | 定位与技术亮点 |
| :--- | :--- |
| [🧭 solcat1007.github.io](https://github.com/solcat1007/solcat1007.github.io) | 个人开源门户 · 首屏实时 MYCIN 演算台 + 83 项工程模块检索与页内沙盒预览 |
| [🧠 solcat-expert-matrix](https://github.com/solcat1007/solcat-expert-matrix) | 41 个领域产生式专家系统唯一权威母版（1,248 条规则 · 1,490,000 条案例 · 双端内核 CI 验收） |
| [🧪 solcat-labs](https://github.com/solcat1007/solcat-labs) | 8 大零依赖计算机科学推理与形式化验证引擎合集（贝叶斯/Petri/自动机/CSP/Rete/DPLL/审计/MCP） |
| [🗺️ qingtu-travel-v2](https://github.com/solcat1007/qingtu-travel-v2) | 晴途 v3 · 3D 中国文旅与全国交通地图（Vue 3 + Vite + Three.js，396 景区 + 24 城地铁） |
| [🏭 expert-studio](https://github.com/solcat1007/expert-studio) | 专家系统可视化工作台 IDE：图形化编辑规则、实时推理沙盒、CLI 工具链 |
| [⚙️ expert-system](https://github.com/solcat1007/expert-system) | SOLCAT 专家系统推理内核（Python 零依赖包，正向/反向链 + MYCIN CF） |
| [💡 open-problems-in-cs](https://github.com/solcat1007/open-problems-in-cs) | 计算机科学 100 个开放问题结构化档案库（在线检索台 + 6 交互演示 + 8 复现实验） |
| [💻 win7-web](https://github.com/solcat1007/win7-web) | 纯 HTML / CSS / JS 的 Windows 7 网页仿真桌面（Playwright 自动化冒烟门禁） |
| [🧰 mini-tools](https://github.com/solcat1007/mini-tools) | 43 合 1 纯前端工具与小游戏合集（29 开发工具 + 14 独立 PWA 应用，全站离线可用） |
| [🌍 polyglot-tools](https://github.com/solcat1007/polyglot-tools) | 同一套算法工具的 Go / C / C++ / C# / Rust / Java 六语言实现与跨编译对拍 CI |
| [🐢 haitao-puzzle](https://github.com/solcat1007/haitao-puzzle) | 海龟汤 AI Agent 主持人技能包 · 143 道带完整汤底 |
| [🎯 solcat-skills](https://github.com/solcat1007/solcat-skills) | 个人 Agent Skills 集合（9 个正式 + 1 个彩蛋） |
| [🏯 sushixing](https://github.com/solcat1007/sushixing) | 溯世行 · 国风水墨横版跑酷（Canvas，18 个历史时代关卡） |
| [🎲 game-minimal](https://github.com/solcat1007/game-minimal) | 极简禅意 · 6 款白底黑线单文件小游戏 |
| [🎰 expert-lottery](https://github.com/solcat1007/expert-lottery) | 规则驱动抽奖应用（15 条可审计产生式规则） |

## 🧠 专家系统矩阵（[`solcat-expert-matrix`](https://github.com/solcat1007/solcat-expert-matrix) · 41 领域）

所有专家目录共用同一套 SOLCAT 推理内核（正向链 / 反向链 / MYCIN CF / 优先级消解 / 解释追踪），规则数与案例数与 `matrix.json` 实时同步：

| 模块 | 领域 | 规则 | 案例 | 模块 | 领域 | 规则 | 案例 |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: | :---: |
| [aquarium-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/aquarium) | 🐠 水族箱生态诊断专家系统 | 27 | 10,000 | [astronomy-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/astronomy) | 🔭 天文观测诊断专家系统 | 31 | 10,000 |
| [baking-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/baking) | 🧁 烘焙翻车诊断专家系统 | 27 | 10,000 | [beer-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/beer) | 🍺 精酿啤酒品鉴诊断专家系统 | 27 | 10,000 |
| [bicycle-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/bicycle) | 🚲 自行车故障诊断与养护专家系统 | 28 | 10,000 | [camping-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/camping) | 🏕️ 露营装备与故障研判专家系统 | 27 | 10,000 |
| [car-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/car) | 🚗 汽车故障诊断专家系统 | 37 | 10,000 | [career-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/career) | 💼 IT 职业规划专家系统 | 32 | 10,000 |
| [chef-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/chef) | 🍳 智能菜谱搭配专家系统 | 33 | 10,000 | [chess-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/chess) | ♟️ 国际象棋局面诊断专家系统 | 33 | 10,000 |
| [cocktail-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/cocktail) | 🍸 鸡尾酒调制与配方诊断专家系统 | 27 | 10,000 | [coffee-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/coffee) | ☕ 咖啡冲煮诊断专家系统 | 31 | 10,000 |
| [dba-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/dba) | 🗄️ 数据库故障诊断专家系统 | 31 | 10,000 | [devops-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/devops) | 🛠️ DevOps 故障排查专家系统 | 36 | 10,000 |
| [drone-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/drone) | 🛸 无人机飞行与故障诊断专家系统 | 28 | 10,000 | [emergency-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/emergency) | 🚑 急救处置指导专家系统 | 34 | 10,000 |
| [financial-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/financial) | 💰 个人理财规划专家系统 | 33 | 10,000 | [fishing-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/fishing) | 🎣 钓鱼鱼情研判专家系统 | 27 | 10,000 |
| [fitness-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/fitness) | 🏃 健身训练专家系统 | 33 | 10,000 | [language-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/language) | 🈶 外语学习诊断专家系统 | 26 | 10,000 |
| [legal-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/legal) | ⚖️ 法律咨询专家系统 | 34 | 10,000 | [logic-puzzle-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/logic-puzzle) | 🧩 骑士与骗子 | 26 | 10,000 |
| [med-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/med) | 🏥 常见症状问诊专家系统 | 31 | 10,000 | [music-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/music) | 🎼 音乐学习诊断专家系统 | 31 | 10,000 |
| [network-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/network) | 🌐 网络故障诊断专家系统 | 31 | 10,000 | [nutrition-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/nutrition) | 🥗 营养膳食诊断专家系统 | 31 | 10,000 |
| [pc-build-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/pc-build) | 🖥️ 电脑装机兼容性诊断专家系统 | 27 | 10,000 | [perfume-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/perfume) | 🌸 香水选香与香调诊断专家系统 | 27 | 10,000 |
| [pet-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/pet) | 🐾 宠物健康问诊专家系统（猫狗） | 31 | 10,000 | [photo-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/photo) | 📷 摄影参数诊断专家系统 | 32 | 10,000 |
| [plant-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/plant) | 🌱 植物病虫害诊断专家系统 | 31 | 10,000 | [prompt-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/prompt) | 🧠 AI 提示词工程诊断专家系统 | 27 | 10,000 |
| [psychology-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/psychology) | 🧘 心理调适专家系统 | 32 | 10,000 | [sec-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/sec) | 🔒 网络安全事件研判专家系统 | 30 | 10,000 |
| [skincare-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/skincare) | 🧴 护肤与皮肤问题诊断专家系统 | 27 | 10,000 | [sleep-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/sleep) | 🌙 睡眠质量诊断专家系统 | 27 | 10,000 |
| [study-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/study) | 📚 学习方法诊断专家系统 | 32 | 10,000 | [tea-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/tea) | 🍵 茶叶冲泡诊断专家系统 | 31 | 10,000 |
| [watch-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/watch) | ⌚ 腕表选购与养护诊断专家系统 | 27 | 10,000 | [weather-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/weather) | 🌦️ 天气现象研判专家系统 | 31 | 10,000 |
| [wine-expert](https://github.com/solcat1007/solcat-expert-matrix/tree/main/experts/wine) | 🍷 葡萄酒品鉴与侍酒诊断专家系统 | 27 | 10,000 | — | — | — | — |

> 以上均为科普 / 教学演示项目，不构成医疗、维修、安全、法律、金融或职业方面的专业建议。

## 🔗 在线预览（GitHub Pages 实测可用）

- 🧭 **[SOLCAT 推理工坊与开源作品总门户](https://solcat1007.github.io/)** · 实时 MYCIN 演算台 + 83 模块检索预览
- 🗺️ [晴途 v3 · 3D 中国文旅与全国交通地图](https://solcat1007.github.io/qingtu-travel-v2/) · Vue 3 + Three.js
- 💡 [计算机科学 100 个开放问题在线档案与演示台](https://solcat1007.github.io/open-problems-in-cs/) · 100 篇档案 + 6 个交互演示
- 🏭 [Expert Studio 专家系统可视化工作台](https://solcat1007.github.io/expert-studio/)
- 💻 [Windows 7 网页仿真桌面](https://solcat1007.github.io/win7-web/) · 10+ 可交互应用
- 🧰 [mini-tools 纯前端工具与小游戏总站](https://solcat1007.github.io/mini-tools/) · 29 工具 + 14 独立 PWA（含 `miniapps/2048-game/` 等）
- 🏯 [溯世行 · 国风水墨跑酷](https://solcat1007.github.io/sushixing/)
- 🎲 [极简禅意小游戏](https://solcat1007.github.io/game-minimal/)
- 🎰 [规则驱动抽奖系统](https://solcat1007.github.io/expert-lottery/)

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=solcat1007&show_icons=true&theme=tokyonight&hide_border=true" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=solcat1007&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" height="170" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=solcat1007&theme=tokyonight&hide_border=true" />
</p>

---

<p align="center">
  所有公开仓库均带 README、开源协议与自动化验证；前端项目均已部署 GitHub Pages，访问 <a href="https://solcat1007.github.io/">solcat1007.github.io</a> 即可一站检索体验。
</p>
