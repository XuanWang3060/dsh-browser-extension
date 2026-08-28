# dsh 浏览器助手（自定义增强版）

DeepSeek Harness 的浏览器助手 Chrome 扩展（基于 [dsh-browser](https://github.com/Lum1104/dsh-browser) 定制），新增了 **沙箱审批提示与直接审批** 功能。

## ✨ 新增功能（相对上游）

沙箱权限审批（文件写入、命令执行等需要权限升级时）不再只出现在 Web GUI：

1. **侧边面板审批横幅**：面板顶部显示红色横幅，带 **允许 / 拒绝 / 打开 Web GUI** 三个按钮，可直接批准或拒绝沙箱审批，无需跳转。
2. **工具栏徽标**：扩展图标上显示红色「批」字徽标，审批处理完自动消失（面板关闭时也能看到）。
3. **系统通知**（可选）：设置里「Browser approval notifications」开启时，会尝试弹系统通知。

## 📦 安装方法（直接加载，无需构建）

1. 下载本仓库并解压（Code → Download ZIP）。
2. 打开 Chrome，进入 `chrome://extensions`。
3. 打开右上角「开发者模式」开关。
4. 点「加载已解压的扩展程序」，选择解压后的**本仓库根目录**（包含 `manifest.json` 的文件夹）。
5. 把 dsh 助手图标固定到工具栏，点击图标打开侧边面板。

## ⚙️ 使用前提

扩展需要连接本机的 DeepSeek Harness（默认 `ws://127.0.0.1:3080/ext/bridge`）。请确保：

- 本机已运行 `dsh web`（DeepSeek Harness Web GUI，默认端口 3080）；
- 安装并启用 `@yuxianglin/dsh-bridge-browser` 插件（浏览器桥接）；
- 若 dsh 运行在非默认端口，在扩展设置的「Bridge Address」中填写对应地址（回环地址无需 token）。

## ⚠️ 安全提示

面板上的「允许」按钮与 Web GUI 中「允许一次」等效，会直接放行沙箱权限升级操作。请仅在可信任的浏览器环境中使用此功能。

## 🛠 源码与构建

- 源码与构建配置位于上游仓库：<https://github.com/Lum1104/dsh-browser>（`extensions/dsh-browser/`）
- 本仓库提交的是**构建产物**（`dist` 目录内容），方便直接加载使用。
- 自定义改动集中在：
  - `src/panel/App.tsx` / `events.ts` / `strings.ts` / `styles.css` — 面板横幅与允许/拒绝按钮
  - `src/background/transient-events.ts` — 工具栏徽标逻辑
