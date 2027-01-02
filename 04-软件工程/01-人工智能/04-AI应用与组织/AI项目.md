---
slug: /ai-projects
title: AI 项目
icon: library-icon
description: 通过开源项目和真实实践，检验 AI 技术是否解决了工作流中的关键瓶颈，以及方法能否安装、复现和维护。
---

# AI 项目

## 下一位同事能改动它吗

比较两个生成演示文稿的项目，可以给它们同一份材料。打开交付文件改一个标题，再替换一张图。如果整页只是位图，预览再漂亮，下一位同事改一个数字也得重做。如果用途只是会场播放，就把字体、投影可读性和导出稳定性排在前面。使用者还要改稿时，才把逐项编辑列为硬条件。

选项目时，我会先找出最费时间的那一步，再去看哪类工具能接手。

- **模型层**：本地运行、推理加速、量化、服务化，例如 [Ollama](https://github.com/ollama/ollama)、[vLLM](https://github.com/vllm-project/vllm)
- **工作流层**：把模型接到任务循环、工具调用和编排系统，例如 [LangGraph](https://github.com/langchain-ai/langgraph)、[OpenHands](https://github.com/OpenHands/OpenHands)
- **知识层**：把文档、数据库和检索接进上下文，例如 [RAGFlow](https://github.com/infiniflow/ragflow)
- **编辑器与终端层**：让 AI 直接进入开发工作区，例如 [Continue](https://github.com/continuedev/continue)
- **协议层**：把模型和外部工具、数据源接起来，例如 [MCP](https://github.com/modelcontextprotocol/modelcontextprotocol)

拿一份实际材料跑通示例，再换一份缺字段或格式不同的材料。卡住时，翻安装说明、版本记录和相关 Issue，看团队自己能不能定位问题、退回可用版本。

## FEEI.CN

[FEEI.CN](https://github.com/FeeiCN/FEEI.CN) 是本站的源码。文章用 Markdown 写，Docusaurus 把它们编译成网页。

拿改一篇文章做例子。助手可以起草和修改，文档检查能找出部分格式与链接问题，构建能暴露页面编译错误。至于文中的数字算得对不对、经历有没有被改写，得回到资料和原稿去核对。

## slide-writer

[slide-writer](https://github.com/FeeiCN/slide-writer) 是一个 Claude Code Skill，将想法、大纲、演讲稿或草稿转换为企业级 HTML 演示文稿。

支持 14 种品牌主题（阿里、腾讯、字节等），自动识别并应用对应的视觉风格。输出单一 HTML 文件，CSS、JS 和图片全部内嵌，无需任何依赖，浏览器直接打开。

## antding-cli

[antding-cli](https://github.com/FeeiCN/antding-cli) 逆向分析 Antding（钉钉 Mac 定制版）本地 SQLite 数据库的加密方式，离线解密并将聊天记录导出为 Markdown。

通过 Frida hook `CCCrypt` 在运行时抓取解密 key，绕过 Hardened Runtime 限制，支持全库解密与按会话导出。AI Coding 100%。

## auto-translate

[auto-translate](https://github.com/FeeiCN/auto-translate) 是一个 Chrome 插件，支持在 X（Twitter）时间线、YouTube 字幕和 abc.com 视频字幕上自动翻译内容，免费使用、无需任何翻译 API Key。

基于 OpenAI Codex 完成开发与迭代，AI Coding 100%。

**功能：**

- 自动识别并翻译 X 时间线中的推文正文和文章卡片标题
- YouTube 字幕稿翻译，右侧逐句展示英文与中文译文
- abc.com 视频字幕中英双语化
- 多翻译源自动降级（MyMemory → Google GTX → LibreTranslate）
- 翻译缓存与请求节流，降低接口压力
- 自动隐藏广告推文
- 右键菜单支持：选中文字或图片一键发送到 Grok 分析
