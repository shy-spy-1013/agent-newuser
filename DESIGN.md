# Agent-newuser 项目设计共识（v0.1 蓝图）

> 本文档记录项目启动阶段的核心定位、用户场景、流程设计与 2026 主流 Skill 规范调研结论，供在新 Project 对话中直接作为开发依据。

---

## 一、项目定位与目标用户

- **项目仓库名**：`agent-newuser`（文档展示名可用 `Agent-newuser`）
- **一句话定位**：面向非开发背景的职场/办公新手的「Agent 上手启蒙与元技能（Meta-Skill）包」——既教人建立正确使用 Agent 的底层心智，又在 10～15 分钟内通过互动共创，直接帮用户造出第一个能解决自己真实办公痛点的专属工作流 / Skill，并跑通试跑、微调与验收。
- **目标用户光谱**（基本不写代码，以办公干活为主）：
  1. **入门级**：还在用免费网页 AI，习惯当搜索引擎问一句话；
  2. **进阶级**：刚开始用 **WorkBuddy**（腾讯职场 AI 工作台）等偏办公的桌面 Agent；
  3. **高阶办公**：尝试用 **OpenCode**、**Codex** 等更自由的 Agent 工具，但不知道怎么系统化派活与沉淀技能。
- **核心痛点**：没概念——不知道 Agent 跟普通聊天 AI 差在哪、不知道什么叫“用对了”、不知道第一句话该怎么开口。

---

## 二、产品组成（两件套）

1. **给人类看的《使用说明》（`README.md` + 免费网页 AI 兜底版）**
   - 用大白话建立第一个认知：Agent 不是聊天框，而是能读文件、能分步干活的“电脑前实习生”；
   - 分工具的极简安装指南（WorkBuddy 界面拖拽上传 / OpenCode & Codex 放入 `skills/` 目录 / 免费网页 AI 一键复制提示词）；
   - 提供「破冰第一句话」模板，避免用户装完 Skill 却不知道怎么触发。
2. **给 Agent 装的《元技能包》（`skills/agent-newuser/SKILL.md` + `references/`）**
   - 遵循 2026 主流开放标准 **Agent Skills（`agentskills.io`）**，一套格式通吃 WorkBuddy / OpenCode / Codex / Antigravity / Claude Code。

---

## 三、核心交互设计（反向共创 + 透明流程图 + 前沿自检）

Skill 被触发后，严格按以下 **5 步闭环** 引导用户，严禁上来堆概念、严禁未经确认直接改原文件、严禁抛未翻译的技术黑话：

1. **轻摸底 + 带例子的场景挖掘（一次问到位，不让小白大脑空白）**
   - 先用 1～2 个大白话问题了解用户当前工具与 AI 使用习惯；
   - 紧接着请用户说出自己想解决的真实办公场景，**提问时直接顺带给出 3 个接地气的启发示例**（如：整理一堆零散文档/聊天记录出纪要、每周汇总固定格式周报/表格、把杂乱资料整理成汇报或方案），降低开口门槛。
2. **前沿方法自检（保证时效性）**
   - 若当前 Agent 具备联网搜索能力，先针对用户的具体场景快速检索当前主流、成熟的 Agent 办公做法或最佳实践（吸收好思路后再用人话转述给用户，绝不照搬堆砌）；
   - 若当前环境无联网能力，则平滑跳过，不影响流程。
3. **透明共创：画流程图确认「数据走向 + 决策环节」**
   - 在正式生成任何工作流或 Skill 之前，必须先向用户展示两样东西并征求同意：
     1. **可视化流程图**（优先 Mermaid 或极简清晰文本流程图，适配不同客户端渲染能力），**重点标清**：
        - **数据走向**：原始材料从哪来 → 中间怎么加工 → 产出物存到哪去（明确不覆盖原文件）；
        - **决策环节（人工拍板节点）**：哪几步必须停下来给用户确认/修改，绝不让 AI 擅自做主；
     2. **4 行大白话「岗位说明书」**：什么时候叫它、看什么材料、干哪几步、红线是什么。
   - **必须等用户看懂并点头同意（或提出调整改到满意）后，才进入下一步生成。**
4. **按用户工具自适应交付（尊重认知，明白自己造了个啥）**
   - **WorkBuddy / OpenCode / Codex 等支持 Skill 的工具**：按 `agentskills.io` 标准直接生成专属 `SKILL.md`（并指导放到对应目录或直接落盘），同时用人话逐段解释“刚才生成的文件里每一块分别管什么”，并告诉用户下次用哪一句话就能召唤它；
   - **免费网页 AI 用户**：不强塞 `SKILL.md` 概念，而是生成一张「可一键复制的专属工作指令卡（Prompt 模板）」，教他存好反复用（并在最后温和提示：未来换到支持读文件的 Agent 时，这张卡可以直接升级成自动化 Skill）。
5. **试跑 → 修改 → 验收 + 元认知复盘**
   - 鼓励用户立刻拿手头一份真实材料（或内置的无隐私模拟样例）在当前窗口切换角色试跑一遍；
   - 试跑后先收集不满意之处当场改顺手，再引导用户新开窗口用召唤口令验收能否叫醒（针对支持 Skill 的工具）；
   - 最后用 2～3 句话点破底层逻辑：你刚才已经掌握了给 Agent 派活的通用心法——**理清输入材料（数据走向）+ 拆出关键步骤 + 设好人工拍板点（决策环节）+ 划清安全红线，再通过试跑边用边改**，以后任何办公活都能照着这个套路自己造助手。

---

## 四、2026 主流 Agent Skill 标准调研结论（建 Skill 必循规范）

### 1. 开放标准：`agentskills.io`（Linux Foundation Agentic AI Foundation）
- **渐进式披露（Progressive Disclosure）**：Agent 启动时只加载 `SKILL.md` 顶部的 `name` 和 `description`，命中用户意图后再读取 `SKILL.md` 正文，重型模板/长参考文档放进 `references/` 按需读取，避免撑爆上下文。
- **标准目录结构**：
  ```text
  agent-newuser/                      # GitHub 仓库根目录
  ├── README.md                       # 面向人的使用说明 + 让 Agent 自行安装指南 + 破冰话术
  ├── DESIGN.md                       # 本设计文档
  ├── LICENSE                         # MIT 开源协议
  ├── prompt-only/                    # 给免费网页 AI 用户的纯文本一键复制版
  │   └── starter-prompt.md
  ├── tests/                          # 真实小白与反例防误触发验收用例（Skill 目录外）
  │   └── scenarios.md
  └── skills/
      └── agent-newuser/              # 标准独立 Skill 包（目录名与 frontmatter name 一致）
          ├── SKILL.md                # 核心指令（YAML frontmatter + 精炼执行步骤）
          └── references/             # 按需加载的参考资料（不占启动上下文）
              ├── flowchart-guide.md      # 流程图（数据走向+决策节点）画法范本
              ├── output-templates.md     # 针对不同工具的交付模板（零硬编码路径安装 / 指令卡）
              ├── mental-model-tips.md    # 分水平（L1~L4）大白话引导与复盘要点
              └── demo-materials.md       # 模拟办公演练材料（没想好/不便发真实数据时备用）
  ```
- **`SKILL.md` YAML Frontmatter 硬规范**：
  - `name`（必填）：≤ 64 字符，仅允许小写字母 `a-z`、数字 `0-9` 和连字符 `-`（如 `agent-newuser`），且与所在文件夹同名；
  - `description`（必填）：≤ 1024 字符，清晰写明「干什么 + 什么时候触发 + 负面边界」（**极其关键**，决定 WorkBuddy / OpenCode / Codex 能否在用户用自然语言提问时准确自动激活，且不误抢已有专项技能的戏）；
  - 可选字段：`license`、`compatibility`、`metadata`（如 `author`、`version`）。
- **纯 Markdown 无危险脚本优势**：v0.1 不包含需执行权限的 `scripts/`，在 WorkBuddy（腾讯朱雀安全扫描）等平台导入时可低风险顺畅通过，零门槛安装。
- **零硬编码路径原则**：Skill 与文档不写死各工具易随版本过时的隐藏目录路径；用户首次安装直接把 `skills/agent-newuser` 交给 Agent 帮装（或通过图形界面导入），后续由 Agent 造出的新 Skill 优先安装到与 `agent-newuser` 并列的同级技能目录，不确定则交还用户经界面导入，绝不猜路径或谎称已安装。

### 2. 主流工具安装与调用方式对照（具体目录路径以各工具官方文档为准）
| 用户工具 | 安装方式 | 触发方式 |
|---|---|---|
| **WorkBuddy** | 界面「添加技能 → Upload Skill」直接拖入 `skills/agent-newuser` 文件夹，或交给 Agent 安装 | 自然语言自动匹配 `description` 触发（也支持绑定企微/微信/飞书远程调用） |
| **OpenCode** | 把 `skills/agent-newuser` 交给 Agent 安装，或参考 OpenCode 官方文档放入技能目录 | 自然语言自动触发或显式引用 |
| **Codex** | 把 `skills/agent-newuser` 交给 Agent 安装、使用 `$skill-installer`，或参考 Codex 官方文档 | 输入 `$agent-newuser` 或自然语言自动触发 |
| **Antigravity / Claude Code / Cursor** | 原生兼容 `SKILL.md` 标准，交给 Agent 安装或参考对应工具官方文档 | 自然语言或菜单触发 |
| **免费网页 AI** | 无需安装，直接复制 `prompt-only/starter-prompt.md` 发送给 AI | 粘贴后直接开始对话 |

---

## 五、v0.1 下一步行动清单（切入新对话后直接开干）

1. 编写 `skills/agent-newuser/SKILL.md`（控制篇幅精炼、遵循渐进式披露、严格写好触发 `description` 与 5 步护栏）；
2. 编写 `skills/agent-newuser/references/` 下的 3 份按需参考文件（流程图范本、分工具交付模板、分水平话术指南）；
3. 编写面向小白的人话版 `README.md` 与 `prompt-only/starter-prompt.md`；
4. 用 Antigravity / OpenCode / WorkBuddy 亲自演练 1～2 个真实办公场景（模拟零基础小白测试），修掉说教感或流程卡点；
5. 找身边 2～3 位真实朋友试用收集反馈 → 迭代定稿 → 推送至 GitHub 正式首发！
