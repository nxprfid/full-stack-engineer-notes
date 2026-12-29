---
title: Claude Code使用笔记
---
# Claude Code 使用笔记

## 置顶链接

- [Claude Code 官方文档](https://code.claude.com/docs/zh-CN/overview)
- [Claude Code 教程](https://www.runoob.com/claude-code/claude-code-tutorial.html)
- [Claude Code 使用指南](https://github.com/tev6/andrej-karpathy-skills-zhCN)
- [OpenAI 官方 Codex 最佳实践系统学习文档](https://developers.openai.com/codex/learn/best-practices)
- [GitHub Copilot 最佳实践](https://docs.github.com/en/copilot/get-started/best-practices)

## 安装

### 官方脚本安装（推荐）

```bash
# macOS、Linux、WSL：
curl -fsSL https://claude.ai/install.sh | bash
# Windows PowerShell：
irm https://claude.ai/install.ps1 | iex
# Windows CMD：
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
# 安装完成后，验证是否安装成功：
claude --version
```

### 使用 npm 安装

```bash
# 请先确认已安装 Node.js
node --version

# 进入命令行界面，安装 Claude Code
npm install -g @anthropic-ai/claude-code

# 创建您的工作目录，例如 `your-project`，使用 `cd` 命令导航到您的项目
cd your-project

# 安装完成，运行命令 `claude` 即可进入 Claude Code 交互界面
claude
```

### 更新 Claude Code

```bash
# 二选一
claude install
claude update
```

### 安装 Qwen Code

```bash
npx @qwen-code/qwen-code@latest
```

## 启动参数

### 最大权限（无确认）

```bash
claude --dangerously-skip-permissions
```

## 常用斜杠命令

| 指令 | 功能说明 |
| ---- | ---- |
| `/help` | 显示可用命令，以及指令背后遵循的意思 |
| `/model` | 切换高中低档模型 |
| `/btw` | By the way 缩写，可以暂时切出正在执行的项目，隔离上下文，方便使用者与 CC 进行临时对话。会话完毕后，可按 ESC 消除临时会话 |
| `/simplify` | 输入后会派生出 3 个 agent，从代码质量、运行效率和复用性三个角度做一次代码审核，然后自动优化修改 |
| `/rewind` | 进入回滚界面 |
| `/compact` | 主动压缩精简上下文 |
| `/clear` | 清除对话历史 |
| `/context` | 详细展示 agent 当前的上下文信息，诸如：上下文占比、上下文类别等等 |
| `/resume` | 在全新的上下文窗口，选择恢复到之前的对话 |
| `/init` | 初始化创建项目级 CLAUDE.md |
| `/memory` | 针对 Claude 的全局、项目记忆，以及 auto memory 进行操作和管理 |
| `/agents` | 创建、调用、管理子 agent（帮助您配置自定义 subagents） |
| `/plugin` | 发现新插件，管理已下载插件，新增插件生态 |
| `/exit` | 退出 Claude Code |
| `/status` | 环境状态 |
| `/reset` | 彻底重置全会话上下文，干净重启 |
| `/config` | 查看当前配置 |
| `/save` | 保存当前上下文 |
| `/load` | 加载上下文 |
| `/tools` | 列出可用工具 |

> 示例提示词：帮我配一个 statusLine，能显示当前目录 + 模型 + 上下文剩余百分比的功能

## 使用技巧

### 核心原则

1. 开干前先 plan，先确定方向需求后再让 agent 干活。
2. 控制上下文，需要给精准的指令，而不是把所有内容扔给 AI，AI 的注意力极其分散。
3. CLAUDE.md 不要超过 300 行，建议 60～120 行。它不是文档，是宪法——硬性指令集（不可妥协的硬性原则）。每次会话启动都会读这个 md 载入上下文。
4. Skills 是可插拔的能力模块，真正需要时才加载进上下文窗口。
5. 用 Skills 和 Subagents 减少不必要的上下文占用。

### 四种扩展能力

| 能力 | 作用 |
| ---- | ---- |
| Memory 记忆 | 让 AI 记住你是谁 |
| Rules 规则 | 你要求 AI 必须怎么配合你 |
| Skills 技能 | 教 AI 怎么把活干好 |
| MCP 模型上下文协议 | 让 AI 能真的动手干 |

### 提问方式

1. **请求要具体**

   ```text
   不要说：“修复错误”
   尝试：“修复登录错误，用户输入错误凭证后看到空白屏幕”
   ```

2. **使用分步说明**，将复杂任务分解为步骤：

   ```text
   1. 为用户配置文件创建新的数据库表
   2. 创建 API 端点以获取和更新用户配置文件
   3. 构建允许用户查看和编辑其信息的网页
   ```

3. **在进行更改之前，让 Claude 理解您的代码**：

   ```text
   分析数据库架构

   构建一个仪表板，显示英国客户最常退货的产品
   ```

### 快捷操作

- 连按两次 ESC 键会弹出一串对话快照，进入回溯对话功能，对它说“从这个检查点起，清空后续所有对话历史”。

## CLAUDE.md：每个会话都能看到的持久上下文

> CLAUDE.md 一定要大写

![CLAUDE.md 添加示例](./fcaff0d6477459880512a0c6d19fc44a.png)

添加：

- 当你需要对前端视觉进行修改的时候，去参考[品牌视觉规范](品牌视觉规范)这个文件里的内容
- 当你要写产品文字的时候，参考[语言规范](语言规范)这个文件里的内容

### 分层加载

![CLAUDE.md 分层加载](./image.png)

![CLAUDE.md 分层加载](./image-1.png)

## Memory 记忆

![Memory 记忆](./068104a46e2cc98aef90e600dbe80a54.png)

![Memory 记忆](./2480408d0b8c974abee5811753bbe265.png)

## Rules 规则

### 个人规则模板

- 把复杂问题拆解成更小、易处理的模块
- 若需求含糊不清，主动追问、澄清细节
- 遇到不确定事项或需人工审核的内容，坦诚说明
- 当问题可能需要专业知识或监督介入时，及时给出建议
- 在条件允许时，优先参考 Context7 的最新文档，而非依赖训练数据
- 绝不能记录敏感数据（如密码、令牌、个人身份信息）
- 所有配置机密都通过环境变量来设置
- 执行敏感操作前，务必做好身份验证检查

## Skills：添加可重用的知识和可调用的工作流

Skills 是基于高标准的重复工作沉淀的可复用技能包，可以持续稳定地按照你的要求输出高质量的产物。

创建 `SKILL.md`：把名称、描述、指令放进去。

### Skill 类型

- 内置 Skill
  - 文件搜索、代码搜索
  - 任务规划与管理
  - 项目诊断
- 自定义 Skill
  - 领域特定知识库
  - 专用工具集成
  - 工作流程自动化

> 示例：`https://github.com/vercel-labs/skills` 帮我下载 find-skills
![alt text](image-3.png)
### 使用场景

1. **代码开发**：代码生成、调试、重构
2. **文档处理**：文档创建、格式化、转换
3. **数据分析**：数据清洗、可视化建议
4. **项目管理**：任务分解、进度跟踪

### 创建自定义 Skill

```json
{
  "name": "custom-skill",
  "description": "描述技能用途",
  "tools": ["tool1", "tool2"],
  "knowledge_base": "path/to/knowledge"
}
```

### 最佳实践

- **单一职责**：每个 Skill 专注一个领域
- **清晰命名**：便于 AI 理解和调用
- **文档完善**：说明输入输出格式
- **版本控制**：追踪 Skill 演进

## MCP：连接到外部服务和工具

MCP 是一种用于 AI 模型与外部数据源和工具连接的协议标准。

### 配置示例

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    },
    "git": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-git"]
    }
  }
}
```

### 常用 MCP

- Filesystem
- markitdown
- Excel
- context7
- [乐鑫 MCP 服务器](https://mcp.espressif.com/)

### 接入远程 MCP 示例

```text
把这个远程 MCP 服务器接入当前项目配置：
名称：Ai-Thinker_wiki
类型：streamable HTTP
URL：https://mcp.wiki.ai-thinker.com/mcp
请求头：Authorization: Bearer 89d2169ca5a9652e840a94eebef5150efcd725138f11af073e909fa5f63da81a

接好后先做一次 initialize → notifications/initialized → tools/list，
确认能看到下列工具（vault_list / vault_read / vault_write / search_simple / tag_list …），
再调用 vault_list 读一次根目录证明可用。
最后把配置写进配置文件并告诉我改了什么。
```

## Hooks 钩子

Hook（钩子）：在指定事件触发后，自动执行一段自定义脚本 / 命令。可以运行脚本、HTTP 请求、提示或 subagent。

> 示例需求：AI 任务跑完（Done 结束事件）→ 自动触发：播放提示音 + 飞书发消息
>
> 示例提示词：帮我做个 hook，你每次完成任务之后，自动发出一个提示音，最好还发一条飞书消息给我

## Subagents 子智能体

在隔离的上下文中运行自己的循环，返回摘要。

## Agent Teams

协调多个独立会话，具有共享任务和点对点消息传递。

## 插件

![插件](./396cd70e79a0775dca5286cf8f25381c.png)

## 常用提示词

### 自然语言描述

```text
项目是做什么的？

这个项目使用了哪些技术？

主入口在哪里？

解释一下文件夹结构

审阅我的修改内容并给出优化建议

读取src/index.js并分析

在index.html添加导航栏

创建一个React TypeScript项目

提交这次修改，commit message要清晰

提交我的更改并附上描述性说明信息

帮我解决合并冲突

审查main分支的最新提交

运行单元测试并修复失败的用例

构建生产版本

这个报错是什么意思: Error: Cannot find module

分析这个函数的性能瓶颈

分析当前项目的代码仓库结构，绘制一张清晰的架构图。
要求用 Mermaid 语法输出，让完全不懂代码的人也能一眼看明白各模块的关系。
```

### 工程落地与验证

```text
现在所有的文档都落实到docs\系统架构设计.md和docs\需求与协议约定.md了，接下来帮我写一个prompt，用来按照文档落实整个工程代码。
```

```text
当前工程已经按docs文件夹中的文档进行了实现，请你根据实现的功能，给我制定一份功能验证方案，我按照验证方案进行操作，完成所有功能的验证。
```

### 智能体提示词

> 定义它的角色定位、行为风格，以及可以使用的工具。

## CLI 工具

```text
https://github.com/jackwener/OpenCLI/releases/tag/v1.7.7 帮我安装opencli工具
```

## 嵌入式开发

### 嵌入式 AI 资源

- [嵌入式AI](https://embedai.top/)

![嵌入式 AI](./image-2.png)

### 硬件测试

**测试任务示例**：Fly-Buck 隔离电源自动化验证。被测板 LMR38020F，输入最大 36V、典型 24V，副边隔离输出约 9V，输出最大 1A、典型 500mA，原理图见“电路原理图.png”。测试内容：电源效率扫描；输出纹波；线性调整率、负载调整率；动态负载特性；启动特性。输出完整的电源测试报告。

**仪器与接线**：SPM6103 电源（COM24）：电源输出经过自带万用表电流档，接被测板输入（C2 两端）。UTL8212+ 负载（COM23）：正接 34461A V 端子，负接 34461A 3A 端子。34461A 万用表（192.168.31.133）：V 端子接副边 +9V（C5 正端），LO 端子接副边 GND（C5 负端）。DS4024E 示波器（192.168.31.132）：CH1 同轴线接 C2 两端；CH2 同轴线接 SW 引脚；CH3 通过电流探头检测副边输出电流（1V/A）；CH4 同轴线接副边输出 C5 两端。

**接入仪器提示词模板**：

```text
“我在COM口/IP地址连接了一个XX仪器，我希望你将来调用它做这些测试：XXXX、XXXX…。编程手册我已经找到了放在C:\xxxx。帮我试一下能否调用、保存成skill以便将来使用。”
视情况还可以加：“你可以参考这些开源项目：xxxx”、“我倾向于用pyvisa”、“编程手册帮我转成markdown和skill放在一起”、“尽量不改系统/装软件，如果必须装请经过我同意”。
```

**其他常用提示词**：

```text
后台开始抓设备串口日志，跑起来后告诉我有没有 ERROR。
进入开发闭环：构建 → 烧录 → 监控日志，分析报错并迭代修复。
检查一下代码格式是否合规。
```

### 读懂你的硬件原理图

1. 将原理图导出为网表，导出时需要将器件型号作为导出项。
2. 将网表文件和 MCU 数据手册放入工程目录里。

立创EDA 可以使用以下 Skills，比 Run API Gateway 好用多了：

- [easyeda-eprj3-skill](https://github.com/easyeda/easyeda-eprj3-skill)
- [命令行客户端 CLI](https://prodocs.lceda.cn/cn/api/guide/cli.html)
- [词元造物-硬件产品开发工作台](https://hellozhi.com/)

### 立创EDA AI 画板

#### 前置准备

- 选择半离线版本，只有 4.1.70 以上版本的专业版客户端才有 CLI！
- 新建一个空文件夹，取名叫“AI画板”，在 DSH 工作区选择该文件夹。
- 先确认嘉立创EDA专业版已经打开并登录，再回到原来的聊天框，发送：

```text
请按嘉立创EDA专业版官方 CLI 指南检查安装位置，重新连接，连上后继续画。
```

#### 画板提示词：MSPM0G3507 电赛开发板

```text
请用嘉立创EDA专业版 CLI 在当前工作区从零画一块 MSPM0G3507SPMR 电赛开发板。不读取旧工程和旧脚本，布线方法不限，不下单。先运行 lceda-pro doctor，确认 connected 和 versionMatch 均为 true，再告诉我“已连上嘉立创EDA”并继续。连不上就告诉我下一步点哪里。

45×70 mm 双层 1 oz 圆角板，四角 M3 安装孔。40 MHz 和 32.768 kHz 双晶振，Type-C 5 V 输入带过流和静电保护，TMI3411 降压、REF3033 基准、CH340E 串口 BSL 下载、SWD、W25Q128JVSIQ。复位、BSL、用户三键，电源和用户双灯，两侧各 2×20 排针，1×8 硬件 SPI 屏幕口。屏幕与 Flash 独立片选。

按原厂资料核对引脚和供电容差，确保最坏工况下 VREF+ 不超过 VDD。原理图分电源、主控、扩展通信三页。正面从上到下为按键、屏幕口、主控、Flash，接口逐针标注。VCORE 走线不超过 3 mm，与晶振信号均不打过孔。保留 USB 差分对，检查回流和电源线宽。

保存重开，逐脚比对网表，要求 ERC、DRC 零错误、零飞线。用实际 Gerber、钻孔、钢网和阻焊文件排查开短路、盘中孔及丝印压焊盘。发现问题返工复测，不降低标准。

把完整可编辑的 .eprj3 工程放入“成果/工程”，在“成果”里导出同版 3D 图“看板.png”和三页“原理图.pdf”。其余 PCB 双面图、STEP、Gerber 含钻孔、BOM、贴片坐标、接口表和检查记录放入“成果/资料”。

最后用嘉立创EDA专业版在可见窗口打开本次工程，切到 PCB 页。告诉我文件在哪、哪些检查没通过或没做。缺什么就写明，不要把预览图当作工程交付。
```

中途续做时发送：

```text
检查刚才保存的文件，从没做完的地方继续，别从头画。
```

#### 准备提示词

```text
请协助我通过嘉立创EDA专业版客户端的命令行（lceda-pro）完成设计任务，要求如下：

1. 严格遵循 https://prodocs.lceda.cn/cn/api/guide/cli.html 中的步骤执行；
2. 动手前先通过 lceda-pro doctor 确认端点连接状态，并向我确认工程名称等信息；
3. 关键命令执行后需检查返回值的 ok 字段与磁盘产物，完成后汇报工程目录、导出产物路径与会话关闭情况。
```

#### 设计提示词：提示符徽章

```text
用嘉立创EDA 专业版的命令行 lceda-pro，从零做一块「提示符徽章」：

1. 32×8红色LED点阵（0402，256 颗），两颗 HT16K33A各管半屏，各走一路I²C，上拉接5V。

2. 主控CH32V203C8T6+12 MHz晶振；USB-C供电兼通信，0.75A自恢复保险丝，ME6211出3V3。

3. LSM6DS3TR-C六轴IMU走SPI；RESET、BOOT、MODE 三个按键；1×4 SWD排针。

4. 四层板96.5 × 49.5mm：L1信号/In1 GND/In2 5V/L4信号

5. 每颗料都要有立创编号，选嘉立创贴片库有货的

6. 大体流程：工程创建 → 原理图创建 → 器件选型 → 原理图布局布线 → PCB创建 → 导入变更 → PCB布局布线 → DRC 清零 → 导出 Gerber、BOM、坐标文件 → PCB下单
```

目录结构：

```text
prompt-badge/
├── prompt-badge.eprj3
├── sch/
├── pcb/
└── panel/ # 可选
```

检查清单：

DRC 0：打开PCB跑一遍设计规则检查，报告应为0个错误。

确认叠层：L1信号叠层/In1 GND /In2 5V/L4信号。

尺寸：96.5 × 49.5 mm（3800 × 1950 mil）。

BOM：每颗料都有立创编号，并且嘉立创贴片库有货。参考工程是 294 个器件；BOM 导出 295 行，多出来的是只放在 PCB 上的 U6 嘉立创二维码。

Gerber（通常是压缩包）、BOM（CSV/XLSX）和坐标文件都存在且非空。

确认器件：256颗LED、两颗HT16K33A、CH32V203C8T6、12 MHz晶振、USB-C、保险丝、ME6211、LSM6DS3TR-C、三个节点、1×4 SWD排针。

确认网表：人工核对网表是否正确；AI生成的原理图可能有连接错误，每次生成的网表也可能不同。

