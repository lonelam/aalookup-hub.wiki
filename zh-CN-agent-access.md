<!-- AALookup generated user guide. -->
# 让本机智能体使用 AALookup

[全部指南](https://github.com/lonelam/aalookup-hub/wiki/zh-CN) · [English](https://github.com/lonelam/aalookup-hub/wiki/en-agent-access) · [在官网阅读](https://aalookup.com/zh-cn/wiki/agent-access)

按需开启桌面智能体接入，并了解它能读取和修改什么。

更新日期: 2026-10-06

## 从桌面设置连接

1. 打开“设置 → 集成 → 智能体访问（MCP）”。此能力默认关闭，仅桌面端提供。
2. 启用并保存，使用界面为已安装助手提供的配置入口，例如 Claude Code、Claude Desktop、Codex/ChatGPT 桌面端或 WorkBuddy。
3. 在客户端完成连接，再测试一次简单查词。妥善保管访问凭据；不再需要连接时，关闭此功能并保存。

## 了解智能体可以做什么

已连接的本机智能体可以查词、读取查询历史、生词与学习进度、保存单词并管理词典。词典管理可能包括外观与自定义脚本修改，请只连接可信客户端。

打开普通查词的动作可以像手动查词一样使用联网解释；保存生词可能参与已开启的账号同步。如果只需要查询，请明确要求只读操作；接入并不代表所有动作都是只读。

## 接入的数据边界

连接只面向当前电脑，并需要访问凭据。工具接口不提供个人笔记、捕获句子、复习卡片、出版方 HTML 或完整词书材料、API 密钥和文件系统路径。

这不是公开的远程词典服务，也不是网页或移动 App 功能。连接失败时，确认桌面 App 正在运行、设置已保存，且客户端配置仍有效。

- [设置指南](https://github.com/lonelam/aalookup-hub/wiki/zh-CN-settings)

