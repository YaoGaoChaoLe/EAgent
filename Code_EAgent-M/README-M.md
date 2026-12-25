# M版（Manual）

这是 A版 的分支，建议先了解 [A版](https://github.com/YaoGaoChaoLe/EAgent) 再来阅读本文。

## 1. 来源

- A版（EAgent-A），有个核心功能：自动化脚本向DeeSeek网页 爬取/发送 内容。

    很方便啊，缺点是违反[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)，代价是可能的封号。

- M版（EAgent-M）：基于 A版 删了自动代码，纯人工复制粘贴、完全合规！

> 此外，M版 能用于所有的网页版AI，而不仅限于deepseek！


## 2. 实现原理

<img width="3730" height="1180" alt="1" src="https://github.com/user-attachments/assets/d2d3cd1e-c319-4c77-9018-364a32db5a72" />

---

发提示词给AI，它将以特定的格式输出内容，含有 powershell 代码

我们手动复制AI输出的内容，粘贴到软件中

软件会把含有的 powershell 代码解析出来，然后运行这个powershell、把运行结果拷贝到粘贴板中

最后再手动把运行结果粘贴给AI。如此循环



## 3. 完全合规，但 DeepSeek傻逼风控系统，他妈的不认账

不论是行为还是代码，都遵从[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)

但ds的风控是否会按照《协议》封禁？答案是：不知道

<img width="500" height="547" alt="2" src="https://github.com/user-attachments/assets/28affbf2-f743-452c-94e6-19f0f98c5cf4" />

```
经过了不严谨的测试（EAgent的A、M两个版本），
发现：风控系统他妈的根本不按套路出牌。

A 版：会跳人机验证，合理，因为涉及了自动脚本爬取、发送信息。
M 版：纯人工手动复制粘贴，我操这尼玛的也弹人机验证？？？

在弄M版前，我特意读了《DeepSeek 用户协议》，
这个 M版，他妈的根本就没违反任何他妈的规定，风控检查 和 使用协议 他妈的对不上！

说明了：
  1、风控完全不在意你 是脚本？还是人工？
  2、风控在意的是：你输入的提示词、它输出的文字。对话内容似乎过于格式，比如[识别头/识别尾]...就会触发人机验证。

好好好我知道了，现在主要任务就是改提示词，
让提示词符合正常人的沟通，输出内容不是他妈的那该死的格式。

总结：提示词有问题（疑似），让AI生成/输出/工具返回 的内容过于格式化。

(仅个人经验推断)

2026年12月26日03点05分-补充：
我操搞笑呢？我正常打字，没用任何工具，你也封我啊？
我估计风控系统封IP，只要IP被记录了，哪怕完全正常的请求，照封。
```
> 本项目无 AI 生成内容，全是我手搓的，难免会有 bug。不论是bug还是建议，均欢迎提交 [issue](https://github.com/YaoGaoChaoLe/EAgent/issues)。
