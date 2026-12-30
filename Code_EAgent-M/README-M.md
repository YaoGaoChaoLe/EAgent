# M版（Manual）

M版，是 A版 的分支，建议先了解 [A版](https://github.com/YaoGaoChaoLe/EAgent) 再来阅读本文。

## 1. 来源

- A版，有个核心功能：自动化脚本向DeeSeek网页 爬取/发送 内容。

    很方便啊，缺点是违反[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)，代价是可能的封号。

- M版：基于 A版 删了自动代码，纯人工复制粘贴、完全合规！

> 此外，M版 不仅限于deepseek，它可以用于任何AI。


## 2. 实现原理

<img width="3730" height="1180" alt="1" src="https://github.com/user-attachments/assets/d2d3cd1e-c319-4c77-9018-364a32db5a72" />

---

发提示词给AI，它将以特定的格式输出内容，含有 powershell 代码

我们手动复制AI输出的内容，粘贴到软件中

软件会把含有的 powershell 代码解析出来，然后运行这个powershell、把运行结果拷贝到粘贴板中

最后再手动把运行结果粘贴给AI。如此循环

## 封禁

不论是行为还是代码，都遵从[《DeepSeek 用户协议》](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)。

M版经过测试是合规不封号的，前提是你电脑要干净（你这台电脑以前没干过脏事）。

    deepseek网页加入了 device_id，和你的电脑设备死绑一起。
    如果你之前干过什么事（比如这台电脑一直封ds号，又注册ds小号...），那就会被"封设备"，
    你的新ds账号也会被封禁，哪怕你的账号是完全正常使用的。

    总结，可以简单理解为：封禁设备 —— 在你电脑上的ds号全部封禁

device_id 被封了 那咋办？三个方案可以绕过（2026年12月30日）

    1、换电脑
    2、开虚拟机
    3、指纹浏览器（推荐）
    
    备注：清除浏览器数据/无痕模式，是无效的。（edge浏览器）

<img width="500" height="547" alt="2" src="https://github.com/user-attachments/assets/28affbf2-f743-452c-94e6-19f0f98c5cf4" />
