# 嵌入式调试踩坑 Skills

记录机器人战队和 STM32 嵌入式开发中可复用的故障诊断流程，供 agent 和人类工程师共同使用。

| 主题 | Agent skill | 中文文档 |
| --- | --- | --- |
| ISR 内 HAL 阻塞发送与 Tick 超时停滞 | [diagnose-isr-hal-timeouts](.agents/skills/diagnose-isr-hal-timeouts/SKILL.md) | [排查与使用指南](docs/isr-hal-timeout-debugging.md) |

将 `.agents/skills/diagnose-isr-hal-timeouts/` 连同其中的 `references/` 与 `agents/` 保存在工程中，并在支持 skill 的 agent 环境里用 `$diagnose-isr-hal-timeouts` 调用。使用时提供实际 HAL 版本、IRQ 配置及调用栈。示例基于已确认的故障机制；未随仓库提供本地参考代码 `refer_code.c`。
