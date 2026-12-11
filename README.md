<h1 align="center">Control Theory AI Derivation and Writing Toolkit</h1>
<p align="center"><strong>面向控制理论研究的 AI 论文推导与自查工具</strong></p>
<p align="center">
  <a href="#快速开始">使用指南</a> ·
  <a href="downloads/control-theory-ai-derivation-and-writing-toolkit.7z">获取工作流</a> ·
  <a href="paper/manuscript.pdf">查看演示 PDF ↗</a>
</p>

---

Control Theory AI Derivation and Writing Toolkit 是一套供 AI 助手读取的 Markdown 工作流。你可以交给它一段写到一半的证明，让它沿用原稿符号补全中间公式；也可以交给它一条已经写好的定理，让它逐项核对假设、维数和结论。项目附有网络化控制建模清单、写作模板和可直接运行的示例任务。

## 快速开始

**1 · 获取工作流**

打开[工作流压缩包](downloads/control-theory-ai-derivation-and-writing-toolkit.7z)，在 GitHub 文件页点击 **Download raw file** 下载。用 7-Zip 或支持加密 7z 的解压工具打开，输入作者提供的密码。如需解压密码，请发邮件至 [luomy0112@163.com](mailto:luomy0112@163.com)，并在邮件中注明来意及预计用途。

**2 · 打开解压后的项目**

在支持读取本地文件的 AI 助手中，打开解压得到的 `control-theory-ai-derivation-and-writing-toolkit` 文件夹。选对目录后，应能直接看到 `AGENTS.md`、`SKILL.md` 和 `examples/`。阅读规则和运行文字示例只需要文件访问权限；需要生成 PDF 时，再准备与稿件匹配的 LaTeX 环境。

**3 · 复制下面这段话，运行第一个示例**

```text
请读取当前目录的 AGENTS.md 和 SKILL.md，然后打开
examples/离散线性系统事件触发示例/输入.md。

请先列出模型和已有假设，再用原文符号写出逐行可核对的 LaTeX 推导。
在每个关键不等式后注明使用的条件；题目没有给出的假设请单独列出。
```

第一次运行时，可以用返回的三项内容核对结果：模型用了哪些假设、从上一式到下一式用了什么条件、还有哪一步需要研究者确认。

## 用在自己的论文里

将稿件副本放在助手可读取的位置，在对话中指明文件、公式号和修改范围。以下请求可以直接替换成自己的定理号或文件名。

| 想完成的任务 | 可以这样提问 |
|---|---|
| 补一处推导 | “只看定理 2 从式（8）到式（9）的过渡。逐行补出中间式，沿用我的符号。” |
| 检查一个证明 | “核对这段证明中每个矩阵乘积的维数，以及使用 Schur 补所需的正定条件。把问题定位到公式号。” |
| 复核控制模型 | “按时间顺序列出采样、触发、发送和控制输入更新的时刻，检查证明用到的信息在该时刻是否可得。” |
| 整理论文表述 | “用定理中实际证明的结论重写摘要的贡献句，保留充分条件和参数范围。” |
| 编译与排版 | “编译 main.tex，核对交叉引用，并指出双栏中超出栏宽的公式及其位置。” |

<details>
<summary><strong>第一次使用时，找不到文件怎么办？</strong></summary>

先让助手列出当前目录。如果看到的是 `downloads/` 和 `paper/`，当前打开的是发布目录。请切换到解压后含有 `SKILL.md` 的文件夹，再发送上面的示例请求。如果示例能运行但读取不到自己的稿件，请把稿件副本加入同一工作区，并在请求中给出相对路径。

</details>

## 运行演示

以下四页论文样稿由 AI 使用本工具，根据随附示例一次运行生成。

**[打开演示 PDF →](paper/manuscript.pdf)**

## 使用责任

本项目未集成 Lean 定理证明器。使用者须独立复核推导、引文和数值结果，并对投稿、发表及部署决定负责。使用前请阅读[完整责任说明](DISCLAIMER.md)。

## 参与项目

欢迎通过 Issues 提出建议，通过 Pull Request 改进公开文件。所有外部修改由 **luo** 审核后合入 main。工作流补丁的私下提交方式及示例要求见[贡献指南](CONTRIBUTING.md)。

## 作者与署名

**luo**  
公开分享本项目材料时，请保留作者、原仓库地址和许可信息。项目文档、工作流和模板采用 [CC BY 4.0](LICENSE) 许可。
