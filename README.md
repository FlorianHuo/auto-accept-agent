# Auto Accept for Antigravity

[English](README_EN.md) | **中文**

Auto Accept 是一个为 Antigravity 和 Cursor 设计的自动化插件，可以帮助你在使用多 Agent 工作流时，自动同意各类操作确认提示，彻底解放双手，让 AI 代理全天候自主运行。

## 🚀 核心功能与特性

- ✅ **自动接受文件修改**：不再需要逐个点击 "Accept All"。
- ✅ **自动执行终端命令**：对安全的终端命令自动授权执行，跳过确认弹窗。
- ✅ **后台多会话轮询 (Pro Mode)**：即使切换标签页，或者打开了多个对话会话，插件也会在后台扫描并自动点击确认。
- ✅ **Manager 页面支持 (v1.107.0+)**：完整兼容最新的 Antigravity Manager 全局面板轮询。
- ✅ **危险命令安全拦截**：内置正则拦截机制，自动屏蔽 `rm -rf /` 等高风险命令。
- ✅ **智能防误触**：严格区分真正的执行按钮与用户界面的只读/切换按钮。
- ✅ **全平台与多窗口**：支持失焦状态、多屏工作区并配备智能 CDP 端口检测。

## ⚙️ 快速使用说明

1. 安装扩展后，点击底部状态栏的 `Auto Accept: OFF` 开启它。
2. 确保你的 Antigravity `settings.json` 中配置了正确的 `v1.107` CDP 端口：\`"autoAccept.cdpPort": 9000\`。
3. 确保你的 \`~/.antigravity/argv.json\` 中添加了 \`"remote-debugging-port": 9000\` 以开启调试服务。
4. 插件将静默运行，无需进一步干预。

---
*License: MIT*