# Kiki Memory

**基于神经科学的 Claude Code 持久化记忆系统。**

让 Claude 拥有跨会话记忆的大脑 —— 像人类记忆一样组织：空间聚类、时序衰减、间隔重复。

[English](README.md)

## 架构

```
CLAUDE.md  (工作记忆 / 海马体)
  ├── 活动流          — 快速编码, 对数衰减
  └── 协议参考        — 巩固规则
                │
          会话结束巩固 (睡眠重放)
                │
                ▼
memory/  (长期存储 / 新皮层)
  ├── MEMORY.md          — 海马体索引 (检索路由)
  ├── project-a.md       — 语义聚类 (主题文件)
  ├── project-b.md       — 语义聚类 (主题文件)
  └── activity-log-archive.md — 压缩历史归档
```

## 工作原理：4 个阶段

### 阶段 1：编码（任务期间）
实时记录每个任务。用 `[!CRIT]` 或 `[!HIGH]` 标记惊讶事件以获得更强编码。

### 阶段 2：巩固（会话结束）
从活动日志中提取可复用知识 → 写入主题文件。类似睡眠重放将海马体记忆转移到新皮层。

### 阶段 3：衰减（每日开始）
对数压缩活动流：今天（完整细节）→ 昨天（摘要行）→ 本周（按项目聚合）→ 本月（仅 CRIT/HIGH）→ 归档。

### 阶段 4：强度更新（会话结束）
使用 Bjork 双强度模型追踪每个主题文件的访问频率。长期未访问后重新访问的文件获得更大提升（FSRS 期望困难效应）。

## 神经科学基础

| 概念 | 来源 | 应用方式 |
|------|------|---------|
| **位置记忆法** | 古典记忆术 | 空间组织 — CLAUDE.md + memory/ 目录作为"房间" |
| **时序上下文模型 (TCM)** | Howard & Kahana, 2002 | `[<--follows]` 事件间因果链接 |
| **互补学习系统 (CLS)** | McClelland et al., 1995 | 快速海马体编码 → 缓慢新皮层巩固 |
| **双强度理论** | Bjork & Bjork, 1992 | 存储强度 (SS) vs 检索强度 (RS) 追踪 |
| **FSRS** | 开源间隔重复 | 期望困难 — 遗忘后重新访问获得更大增益 |
| **惊讶度加权编码** | 预测误差理论 | CRIT/HIGH 事件编码更丰富，衰减更慢 |

## 安装

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/juxiaoju/kiki--memory.git ~/.claude/skills/kiki-memory
```

## 快速开始

安装后，启动 Claude Code 会话并输入：

```
/memory-init
```

Claude 会：
1. 在项目的 auto-memory 路径创建 `memory/` 目录
2. 设置 `MEMORY.md` 作为检索索引
3. 询问你在做哪些项目并创建主题文件
4. 将工作记忆协议注入你的 CLAUDE.md

之后系统自动运行：
- **工作中**：Claude 记录任务到活动流
- **会话结束**：Claude 将知识巩固到主题文件
- **第二天**：Claude 压缩昨天的日志

## 你定制的 vs 协议固定的

### 你定制（你的内容）：
- 主题文件 — 你的项目、知识、陷阱
- 行为纪律 — 你通过经验发现的教训
- 基础设施表 — 你的服务器、端口、域名
- 活动日志 — 工作中自动生成

### 协议固定（不要修改）：
- 4 阶段巩固流程
- 对数衰减时间表
- 日志格式：`- MM-DD | 项目 | 描述 | 状态 | [!严重度]`
- SS/RS 追踪公式
- 惊讶标记定义

## 命令

| 命令 | 功能 |
|------|------|
| `/memory-init` | 为你的项目初始化记忆系统 |
| `/consolidate` | 在会话中强制执行一次巩固 |
| `/memory-status` | 显示主题索引、活动流和阻塞项 |

## 参考文献

- Bjork, R. A., & Bjork, E. L. (1992). A new theory of disuse and an old theory of stimulus fluctuation.
- Howard, M. W., & Kahana, M. J. (2002). A distributed representation of temporal context. *Journal of Mathematical Psychology*.
- McClelland, J. L., McNaughton, B. L., & O'Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex. *Psychological Review*.

## 许可证

MIT
