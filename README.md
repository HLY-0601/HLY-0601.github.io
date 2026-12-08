# Sable = 落地页 + DeepSeek chat-demo

- 上游：https://github.com/deepseek-ai/chat-demo （MIT，基于提交 cdf9617）。LICENSE 随构建产物一起分发，请保留。
- `dist/index.html`：Sable 落地页（源文件 `src/landing/index.html`，单文件，构建时原样复制）。
- `dist/sable.html`：真正能聊天的界面（DeepSeek chat-demo，已换成 Sable 外观）。落地页里所有「打开 Sable」「开始对话」都指向它。
- 直接解压后双击 `index.html` 即可；首次进入聊天页，在设置里填你自己的 DeepSeek API Key。

## 构建

需要 Node.js 22.12+ 和 pnpm：

    pnpm install
    pnpm build     # 输出到 dist/
    pnpm dev       # http://localhost:8090/sable.html

## 相对上游改了什么

| 位置 | 改动 |
| --- | --- |
| `src/app/sable.css`（新） | 用落地页的配色和字体覆盖上游的颜色/字体令牌，深浅两套 |
| `src/components/markdown/highlight.css` | 代码高亮色板换成落地页同一套 |
| `src/i18n/zh.ts`、`en.ts` | 应用名、欢迎语、输入框占位文字 |
| `src/components/sider/Sider.tsx` | 侧边栏顶部换成星标 + Sable 字标 |
| `src/services/chat/store.ts` | 系统提示词换成 Sable 的回答方式；底层模型如实说明是 DeepSeek |
| `src/services/settings.ts` | 深浅色偏好改用与落地页共用的 `sable.theme` |
| `src/app/App.tsx` | 支持 `?q=` 预填输入框（不自动发送）；快捷键 Ctrl/⌘ + ⇧O、B、⇧L |
| `src/index.html`、`rspack.config.ts` | 页面标题与首屏底色；聊天页输出为 `sable.html`，并把落地页复制成 `index.html` |
| `src/landing/index.html` | 落地页。改了所有不再属实的说法：隐私、数字、模型名、快捷键、命令面板（换成「看得见的思考」） |

## 已知差异

- 命令面板、F2 重命名、「停止生成」的 Esc 快捷键、按对话导出 Markdown、删除后 5 秒撤销，上游 demo 里都没有，落地页已不再宣传。
- 历史记录导出是整份 ZIP（含导入），不是单个对话的 Markdown。
