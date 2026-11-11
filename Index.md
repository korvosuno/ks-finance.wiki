# Ks Finance

> 作者：Korvo Suno (75%); Codex (25%); Cursor (0%);

本仓库是个人/家庭账目系统 `ks-finance` 的 Wiki，存储该项目的构思、设计、和相关的过程文件，由 [Korvo Suno](https://github.com/korvosuno) 和 [Codex](https://openai.com/zh-Hans-CN/codex/) 以及 [Cursor](https://cursor.sh) 共同完成。

## 关于 ks-finance

### 项目起源

这个项目是我在毕业之初就开始构思的，近来失业闲暇，要付诸实现。项目的主要目的有二：市面上没有让我满意的记账软件；我缺少一个足够复杂的项目作为我的个人IP/求职展示作品。

### 项目概览

ChatGPT 对项目核心部分的总结如下。

> 一个以 IndexedDB 为本地数据中心、以 PWA 为主要客户端、以 WebDAV 为默认远程存储、以可选自托管服务端为增强同步方式的 E2EE（端到端加密）个人及家庭财务管理系统。
>
> 核心财务业务不依赖任何远程服务；WebDAV 和自托管服务端只是两种不同的同步传输方式，它们使用同一套数据格式、加密协议和同步规则。
> 
> 建议整个项目采用 **模块化单体 + Local-first + Adapter 架构**，暂时不使用微服务，也不把核心业务放在云端。

