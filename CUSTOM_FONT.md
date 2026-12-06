# 自定义字体与终端 Nerd Font 修复说明

本 Fork 基于 [qqxpee/antigravity2-cn](https://github.com/qqxpee/antigravity2-cn)，在 `src/preload_runtime.js` 中新增了两项本地化增强修改，用于将 Antigravity 2.0 的界面、代码与内置终端统一为 **Maple Mono NF CN** 并修复内置终端对 Nerd Font 图标的渲染问题。

---

## 修改一：全局与 Shadow DOM 字体注入（`Maple Mono NF CN`）

- **位置**：`src/preload_runtime.js`（`CUSTOM_FONT_CSS`、`injectCustomFont`）
- **实现**：
  - 覆写 `:root` / `:host` 的字体变量（`--font-sans`、`--font-mono`、`--editor-font-family`）。
  - 通过 `<style id="ag-cn-custom-font">` 覆盖页面主体、表单控件、代码块、编辑器（Monaco / CodeMirror）及终端 DOM 元素的 `font-family`，同时避开 Material Symbols、Google Symbols、Codicon 与 KaTeX 图标/公式字体。
  - 在 `startEngine()` 和被 Hook 的 `Element.prototype.attachShadow()` 中同步注入样式，确保主窗口、Sidecar 面板与 Shadow DOM 均生效。

---

## 修改二：修复内置终端（xterm.js）Nerd Font 渲染

- **原因**：Antigravity 内置终端基于 **xterm.js**，默认通过 Canvas / WebGL 渲染字形图集（Glyph Atlas）并测算字符宽度，渲染时直接在 JS 中给 `ctx.font` 赋值，不受 CSS `font-family` 影响，导致 Nerd Font 图标显示异常、错位或缺失。
- **位置**：`src/preload_runtime.js`（`patchCanvasFontInWorld`、`installCanvasFontHook`）
- **实现**：
  1. **Canvas 字体 Hook**：拦截 `CanvasRenderingContext2D.prototype.font` 与 `OffscreenCanvasRenderingContext2D.prototype.font`，自动在 `ctx.font` 字体栈前插入 `'Maple Mono NF CN', 'Maple Mono NF'`（自动放行 Material Symbols / Google Symbols / Codicon / KaTeX）。
  2. **跨隔离世界注入**：在 Electron `preload` 隔离世界通过 `webFrame.executeJavaScript` 将 Hook 注入页面主世界（突破 `contextIsolation` 限制且不受 CSP 影响）；在 Sidecar 子框架中直接执行。
  3. **补全 xterm DOM 选择器**：在 CSS 中补充覆盖 `.xterm *`、`.xterm-char-measure-element`、`.xterm-screen`、`.xterm-helper-textarea`，保证 DOM 渲染与单元格测宽一致。

---

## 使用与维护

### 1. 安装 / 更新补丁

1. 确认系统已安装 `Maple Mono NF CN`（macOS 可通过 `brew install --cask font-maple-mono-nf-cn` 安装）。
2. 完全退出 Antigravity（`Cmd + Q`）。
3. 运行安装脚本（修改 `/Applications/Antigravity.app` 需要管理员权限；原中文脚本名已保留为软链接兼容）：
   ```bash
   sudo ./install_macos.command
   ```
   如需卸载并还原官方英文原版：
   ```bash
   sudo ./uninstall_macos.command
   ```

### 2. 更换其他 Nerd Font

在 `src/preload_runtime.js` 中搜索 `Maple Mono NF CN`，替换为目标字体名后重新运行安装脚本即可。

### 3. 同步上游更新

```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin main
```
