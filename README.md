<div align="center">

# Local AI Hub

**Windows 原生本地 AI 模型管家**

![Version](https://img.shields.io/badge/version-v0.25.2-b8875c?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Local First](https://img.shields.io/badge/local--first-offline%20ready-4b5563?style=flat-square)

本地优先 · 硬件适配 · 一键部署 · 统一工作台 · 安全更新

</div>

## 这是什么

Local AI Hub 是一个面向普通 Windows 用户的本地 AI 管理桌面应用：自动检测本机硬件，给出可执行的本地模型配置方案，并统一管理本地 AI 运行时与模型。

## 下载与安装

- **系统要求**：Windows 10 / 11 x64
- **最新版本**：v0.25.2（[查看发布页](https://github.com/i-am-cie/local-ai-hub-showcase/releases/tag/v0.25.2)）
- **直接下载**：[LocalAIHub-Setup-0.25.2.exe](https://github.com/i-am-cie/local-ai-hub-showcase/releases/download/v0.25.2/LocalAIHub-Setup-0.25.2.exe)
- **文件大小**：42,748,033 字节（约 40.8 MB）
- **SHA-256**：`0c2fe3fb3e745116817217d097318abc9d4fb6e726f92ac1f0cf7bea6506d2c2`

下载后可在 PowerShell 中校验安装包：

```powershell
Get-FileHash .\LocalAIHub-Setup-0.25.2.exe -Algorithm SHA256
```

安装包由官方构建并经过完整性签名校验；详细更新内容见 Release 页面。

## 核心能力

- **硬件检测与配置推荐**：根据真实 GPU / 显存 / 内存 / CPU 生成轻松、中等、吃力、榨干四档建议
- **一键部署与生命周期管理**：统一管理 Ollama、llama.cpp、ComfyUI 等本地运行时与模型
- **统一工作台**：内置 AI 漫剧创作流程、第三方模型接入与 MCP 管控
- **简单 / 专业双模式**：面向普通用户和专业用户提供两套完整界面
- **安全与更新**：签名完整性校验、安全在线更新与本地反馈中心

## 发布方式：安装包公开，源码私有

Local AI Hub 采用「安装包公开、源码私有」的发布方式，原因如下：

- **用户需要的是可运行的产品**：Local AI Hub 面向普通 Windows 用户，大家需要的是能直接安装、稳定使用、可验证来源的软件，而不是自己配置环境、编译源码。
- **保护持续的研发投入**：本地 AI 编排、部署引擎、运行时管理、安全更新、界面和创作工作流是项目的主要投入。完全公开实现细节，容易被直接搬运或换皮后抢先发布，损害原创维护者的长期投入。
- **让分发过程可控、可验证**：每个正式版本都提供固定版本的安装包、SHA-256 校验值、完整性签名和更新说明。相比让用户从不明来源自行编译，官方安装包更能保证来源可信、避免被篡改后冒充官方版本。
- **公开不等于开源**：我们公开安装包、版本说明、校验值和问题反馈渠道；不公开的是程序源代码、内部实现与构建细节。本仓库是项目展示与官方发布仓库，**不包含源代码**。

> 下载或使用安装包，不代表获得复制、修改、反编译或再分发项目源代码的授权。除非另有书面许可，项目源代码与内部实现细节保留所有权利。

## 项目状态

当前版本：**v0.25.2**（持续更新中）

本仓库用于项目介绍、版本说明与安装包分发。源码与内部开发仓库不对外公开。后续版本会继续在此发布。

## 问题与反馈

使用中遇到问题或有功能建议，欢迎在 [Issues](https://github.com/i-am-cie/local-ai-hub-showcase/issues) 中反馈。提交前请先查看对应版本的 Release 说明。

## 支持项目

如果觉得项目有帮助，欢迎点右上角 **⭐ Star** 关注后续更新。

---

© 2026 i-am-cie. All rights reserved. 本仓库内容与安装包仅用于项目展示与官方分发，不包含或授权复制项目源代码。