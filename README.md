# 嵌入式调试踩坑 Skills

把机器人战队真实踩过的坑，沉淀成**可复用的故障诊断流程**：既给 agent 用（`SKILL.md`，按需加载、省 token），也给下一届队员用（`docs/`，可以直接读的案例与检查清单）。

每个案例都坚持同一件事：**结论要能被证据链复核**。不知道的写"未知"，不补假行号。

## 已收录

| 主题 | Agent skill（英文指令） | 人类文档（中文） |
| --- | --- | --- |
| ISR 内阻塞发送导致 HAL Tick 冻结、整机卡死或反复重启 | [diagnose-isr-hal-timeouts](.agents/skills/diagnose-isr-hal-timeouts/SKILL.md) | [排查与使用指南](docs/isr-hal-timeout-debugging.md) |

skill 自带的按需参考资料：

| 文件 | 什么时候会被加载 |
| --- | --- |
| [诊断模式与探针表](.agents/skills/diagnose-isr-hal-timeouts/references/diagnostic-pattern.md) | 需要按外设查"标志为什么不变"、时基映射、看门狗与接收窗口时 |
| [案例：27 字节 IMU 帧 / 3 ms 超时](.agents/skills/diagnose-isr-hal-timeouts/references/case-imu-uart-frame.md) | 遇到 UART 阻塞发送，需要对照真实代码与已复核的工程配置时 |
| [固件评审清单](.agents/skills/diagnose-isr-hal-timeouts/references/review-checklist.md) | 不查故障、只想先做一轮代码审查时 |
| [CubeMX `.ioc` 同步](.agents/skills/diagnose-isr-hal-timeouts/references/cubemx-ioc-sync.md) | 修好代码后，要把它镜像回 `.ioc`（改前先问 user）时 |

每个案例标注**证据级别**：A 级是逐行核对过的代码，B 级是核对过的工程配置（优先级、时基、看门狗、波特率）。没有 B 级证据的推论一律写成"假设"，不写成结论。

## 目录结构

```text
.
├── AGENTS.md                      # 给在本仓库工作的 agent 的规则
├── README.md
├── docs/
│   └── isr-hal-timeout-debugging.md   # 中文：症状 → 自检 → 代码 → 修复 → 验证
└── .agents/
    └── skills/
        └── diagnose-isr-hal-timeouts/
            ├── SKILL.md           # 诊断流程主文件（英文，agent 渐进式加载）
            ├── agents/openai.yaml # Codex 界面名称与默认提示
            └── references/
                ├── diagnostic-pattern.md
                ├── case-imu-uart-frame.md
                └── review-checklist.md
```

## 怎么用

### Codex / 支持 Agent Skills 的环境

把 `.agents/skills/diagnose-isr-hal-timeouts/` 复制进目标工程（或直接把本仓库作为 skill 源），然后说：

> 用 `$diagnose-isr-hal-timeouts` 检查这段通信代码为什么会在中断里卡死。先核对超时预算和 Tick 来源，再谈优先级。

### Claude Code

skills 目录约定为 `.claude/skills/`，把同名文件夹放进去即可；其余用法相同。

### DeepSeek Harness / 其它支持 skills 的宿主机

放进宿主的 skills 目录（本机为 DSH 的 skills 路径），用 `$diagnose-isr-hal-timeouts` 或等价方式调用。skill 只依赖纯文本，不需要联网和第三方包。

### 纯人工排查

直接读 [中文指南](docs/isr-hal-timeout-debugging.md) 第 0 节的五分钟自检表，或 [固件评审清单](.agents/skills/diagnose-isr-hal-timeouts/references/review-checklist.md)。

## 这个仓库不做什么

- 不收录战队比赛业务源码；案例尽量只保留最小片段。
- 不提供"复制就能跑通"的完整工程，只给诊断路径与最小修复。
- 不写未经核对的 HAL 行为；不同系列/版本的 HAL 实现差异会明确标注为待核对。

## 贡献新案例

1. 在 `docs/` 增加一份中文案例，按"现象 → 自检 → 证据 → 根因 → 修复 → 验证 → 资料边界"组织。
2. 若这个坑值得做成诊断流程，再加一个 `.agents/skills/<name>/SKILL.md`，指令用英文、步骤可执行、总量控制在百行内，细节放 `references/`。
3. 更新本 README 的索引表。
4. 提交前确认：没有 token、没有比赛数据、没有未核实的行号。

## 安全

仓库里不保存任何 GitHub token、密码或私有配置。如果你曾在聊天或文档里贴过 token，请立刻到 GitHub 撤销并重新生成。

## 许可

目前未附 LICENSE。若计划长期开源，建议补一份（如 MIT / Apache-2.0），并在此处说明。
