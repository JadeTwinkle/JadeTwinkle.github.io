# 吴琬晶｜AI 产品经理作品集

这是吴琬晶的个人作品集网站，用于展示 AI 产品、用户体验、机制设计、项目经历与个人成长路径。

网站采用单页结构，以纸张档案和蓝色文件夹为主要视觉语言。当前版本重点强化了“个人概览 / 教育与工具”页签的文件夹层级与切换交互。

## 在线访问

合并到 `main` 并等待 GitHub Pages 发布后访问：

<https://jadetwinkle.github.io/>

## 页面内容

- 个人定位与专业方向
- 个人概览、教育背景与工具能力
- 工作及项目经历
- 项目案例详情
- 产品方法与成长路径
- 技能证据、生活侧面与联系方式

## 项目结构

```text
.
├─ index.html                         # 网站入口，包含页面样式和交互脚本
├─ assets/
│  ├─ README.md                       # 图片资源目录及用途说明
│  ├─ extracted/                      # 文件夹、印章与纸张纹理
│  └─ portfolio/                      # 人物与页面插画资源
├─ images/                            # 旧版网站图片，暂时保留
├─ style.css                          # 旧版样式，当前入口页未引用
└─ script.js                          # 旧版脚本，当前入口页未引用
```

## 本地预览

直接使用浏览器打开 `index.html` 即可。为避免浏览器对本地资源的限制，也可以在仓库目录启动任意静态文件服务器。

## 资源维护

当前页面使用的拆解图片均位于 [`assets/`](./assets/)。替换图片时建议保持文件名和相对路径不变，避免同步修改 HTML。

详细用途、格式和引用位置见 [`assets/README.md`](./assets/README.md)。

## 发布流程

1. 从 `main` 创建 `codex/html-update-YYYYMMDD-HHMM` 分支。
2. 只暂存本次页面更新涉及的 HTML、CSS、JS 和图片资源。
3. 提交并推送非默认分支。
4. 创建 PR，检查 GitHub Pages 预览后再合并到 `main`。

禁止直接推送 `main`。

## 技术说明

- 原生 HTML、CSS 与 JavaScript
- 响应式桌面与移动端布局
- 无框架、无构建步骤
- 支持键盘焦点与 `prefers-reduced-motion`
- GitHub Pages 静态托管
