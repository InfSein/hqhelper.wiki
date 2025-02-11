> [!WARNING]
> 这个文档还没有撰写完成，请耐心等待作者完工。
> 由于文档在撰写期间随时可能发生较大变动，请谨慎参考含有此说明的文档内容。

# 概述

HqHelper 的主要逻辑都在前端实现，因此客户端仅用作套壳使用。

出于轻量化和全平台拓展的需要，HqHelper 将逐渐弃用 `electron`，采用 `Tauri-2.0` 制作客户端。

此指南针对 `tauri` 分支进行编写。

# 环境搭建

要开发客户端，除了前端必要的 `nodejs` 等环境外，还需要安装 `tauri` 必须的环境。

请参阅 [Tauri 官方文档 - 前置要求](https://tauri.app/zh-cn/start/prerequisites/)

# 开发流程

* todo

> [!TIP]
> 如果没有对Electron构建代码做出修改，只是需要在客户端环境进行测试，还有一个更简单的方法：
> 
> 1. 在  `master` 或 `dev` 分支运行前端代码
> 2. 打开生产环境的客户端，按 `Shift` + `Ctrl` + `I` 打开 DevTool
> 3. 在控制台输入 `document.location.href = 'http://localhost:5173/#/'`