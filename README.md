<div align="center">

<img src="icon.svg" width="72" alt="文件引用图标" />

# 文件引用 · File mention

给 DeepSeek Harness（DSH）加两个功能：右键文件丢进输入框，选中内容一键引用。

[在线介绍页](https://tinxyoo.github.io/dsh-file-mention/)

</div>

## 安装

只支持 DSH 的 **Web / Desktop** 界面，纯 CLI 会话无效。

1. 把仓库克隆或下载到本机（安装后不要移动或删除该目录）
2. 左侧栏 → **插件** → **添加插件**
3. 填仓库地址或本地目录的绝对路径，点 **安装** → **Enable now**

```text
https://github.com/Tinxyoo/dsh-file-mention
```

也可以直接对 agent 说：`安装 /Users/you/file-mention 这个插件`

## 使用

**引用文件**：在右侧文件树里右键任意文件 → **添加到输入框**，输入框会出现一个文件 chip，点击可预览。

**引用内容**：在文件预览（Markdown / 代码 / 纯文本）里选中一段 → 点浮出的 **引用到输入框**，输入框会插入一张带原文的引用卡片。

效果和手打 `@` 一致：路径相对工作区根目录，含空格时写成 `@"my file.md"`。引用是一个整体，退格一次就整块删除。

## 卸载

在 **插件** 页关闭或移除该 bundle。

## 许可证

[MIT](LICENSE) © [Tinxyoo](https://github.com/Tinxyoo)

---

<div align="center">

作者 [Tinxyoo](https://github.com/Tinxyoo) · [Dremo@qq.com](mailto:Dremo@qq.com) · 为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 Web 界面而做

</div>
