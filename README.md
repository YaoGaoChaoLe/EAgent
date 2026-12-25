# EAgent - A版（Auto）

0 tokens、0门槛 、轻量级 | 基于 DeepSeek 网页版制作的 Agent —— 让 deepseek "操控"你的电脑

> EAgent 有两个版本：A版 和 M版。另见 [EAgent-M版](https://github.com/YaoGaoChaoLe/EAgent/Code_EAgent-M/README-M.md)。

## 1. 环境要求
- 仅支持 Win 10~11 操作系统
- Edge 浏览器 （电脑自带，除非你给它卸了）

## 2. 起源 —— 为了省钱

- DeepSeek Harness 等正规 Agent —— 它们功能都比本项目强大。**但它们都要 API-Key、都要花钱买 token**
- 反代 等不合规的 Agent —— 它们通过 逆向API或网页/三方服务器中转 实现白嫖，功能也强。**但容易封号，那群作者也没写风险。我不敢用！**

    ```
    我又不搞啥企业级牛逼哄哄的 Agent 工作、也不专业搞计算机，
    这个蓝色大肥鱼有时候tm吃白饭，陷入死循环一直吃干 token 白瞎几十块钱
    所以我一直用免费的 DeepSeek 网页版，小项目也没必要买 token

    是个硅基生物都知道：DeepSeek 网页无法修改电脑文件
    最多生成代码、然后复制粘贴.非常麻烦，它不能"操控"我的电脑
    
    然后问 deepseek 有啥想法...卧槽对啊，灵光一闪就有了这个项目
    ```

- 没错！本项目通过 **Edge浏览器-CDP调试/自动化** 实现了 即能白嫖 token、封号概率又小！；也有正规的 API 调用功能（但不是主要）。

- EAgent 和 反代 不同：我没有第三方中转、没逆向 API/网页！本质是自动化模拟人类操作的脚本。让 DeepSeek 网页版 —— 编辑电脑文件、看你电脑屏幕、控你键盘鼠标、编辑 Excel/Word、甚至当QQ微信机器人 (不建议)。只要敢想，还能更多！




## 3. 快速使用
- 下载文件：[点我下载](https://github.com/YaoGaoChaoLe/EAgent/releases)
- 右键 EAgent.exe，以管理员身份运行。而不是直接双击打开
- 进入程序，点击 选择工作目录 按钮，选择一个目录。
- 然后会自动打开 Edge 浏览器。请自行登录后，才能进行下一步操作。
- 在 EAgent 中点击 开始新对话 。等待 Ai 分析提示词...
- 到你回复它了 —— 用 EAgent 发消息，而**不是用网页版发消息**。 `网页版的唯一作用就是给你看的，而不是发消息的。`
- 演示视频：[BiliBili](https://www.bilibili.com/video/BV1YjykzqE9i/)
---

<img width="1396" height="825" alt="2" src="https://github.com/user-attachments/assets/26816735-55d1-407f-a7b6-9610f889f673" />

---

## 4. 声明

- 如果用 网页版功能：请合理调整延迟，防止高频对话。本项目违反 [DeepSeek 用户协议](https://cdn.deepseek.com/policies/zh-CN/deepseek-terms-of-use.html)，是否使用自行斟酌。（无限邮箱→挂梯子→邮箱注册ds号，实现无限ds号。懂得都懂）

- 本项目由 E语言 编写。它的狗屎编译器会让某安全软件视为病毒，请添加信任。我保证：
    - **1、本项目自身不会带有任何恶意代码，请放心使用。**
    - 2、每次发布新版，我都会附带 **当前最新** 的样本检测报告：

        [微步云-M版-2026.1225](https://s.threatbook.com/report/file/a809e9a063dc0a641f91296d74cea5013fd9b22606f8af3e71410eba880db1e6)

        [微步云-A版-2026.1225](https://s.threatbook.com/report/file/23c086753d5e1222cea99c1747a0c435178118548439518891b43a8d8e687395)

- 轻量级设计，整体仅一个 5 MB都不到exe文件，个人小玩具，仅供学习交流。
- 本项目始于 2026/10/8。你用本项目造成任何结果，作者不负任何责任。

> EAgent 有两个版本：A版 和 M版。另见 [EAgent-M版](https://github.com/YaoGaoChaoLe/EAgent/Code_EAgent-M/README-M.md)。
