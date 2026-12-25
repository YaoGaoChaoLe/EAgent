# EAgent - M版（Manual）

这是 A版 的分支作品 —— M版 

建议先了解 [A版](https://github.com/YaoGaoChaoLe/EAgent) 的文档，再来阅读本文

## 1. 来源

A版（EAgent-A），有个核心功能：自动化脚本向DeeSeek网页 爬取/发送 内容。

很方便啊，缺点是违反[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)，代价是可能的封号。

本项目 —— M版（EAgent-M）：基于 A版 删了自动代码，纯人工复制粘贴、完全合规！


## 2. 实现原理

发提示词给AI，它将以特定的格式输出内容，含有 powershell 代码

我们手动复制AI输出的内容，粘贴到软件中。

软件会把含有的 powershell 代码解析出来，然后运行这个powershell、把运行结果拷贝到粘贴板中

最后我们再粘贴给AI。如此循环

---

<img width="500" height="547" alt="2" src="https://github.com/user-attachments/assets/28affbf2-f743-452c-94e6-19f0f98c5cf4" />

> 不论是行为还是代码，都遵从《DeepSeek 用户协议》。但ds的风控是否会按照其协议封禁？不知道。

```
经过了 不严谨的测试（EAgent的A、M两个版本）
发现：ds网页风控 他妈的根本就不按套路出牌。

A 版自动化，会跳人机验证，合理，因为涉及了自动脚本爬取、发送信息。
M 版纯人工手动复制粘贴，我操这尼玛的也弹人机验证？？？

说明了一件事：风控完全不在意你是否是脚本发送、还是人工发送。
风控在意的是：输入输出内容，也就是提示词。
风控看对话内容似乎过于格式，比如[识别头/识别尾]...就会触发人机验证。

好好好我知道了，现在主要任务就是修改提示词，让提示词符合正常人的沟通，输出内容不是他妈的那该死的格式。
以上，仅个人经验推断。
```
