# M版（Manual）

这是 A版 的分支，建议先了解 [A版](https://github.com/YaoGaoChaoLe/EAgent) 再来阅读本文。

## 1. 来源

- A版（EAgent-A），有个核心功能：自动化脚本向DeeSeek网页 爬取/发送 内容。

    很方便啊，缺点是违反[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)，代价是可能的封号。

- M版（EAgent-M）：基于 A版 删了自动代码，纯人工复制粘贴、完全合规！

> 此外，M版 不仅限于deepseek，它可以用于任何AI。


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


> 本项目无 AI 生成内容，全是我手搓的，难免会有 bug。不论是bug还是建议，均欢迎提交 [issue](https://github.com/YaoGaoChaoLe/EAgent/issues)。
