# 页面拆解图片资源

本目录保存当前 `index.html` 实际引用的视觉资源。所有路径均相对于仓库根目录，随 GitHub Pages 一同发布。

## 目录结构

```text
assets/
├─ extracted/
│  ├─ paper-texture-tile.png
│  ├─ portfolio-folder.svg
│  └─ portfolio-seal.svg
└─ portfolio/
   ├─ profile-editorial-portrait-v1.png
   └─ hero/
      └─ illustration/
         ├─ central-composition-lime-cutout-v4.png
         └─ sparkle.png
```

## 资源用途

| 文件 | 页面用途 | 建议维护方式 |
| --- | --- | --- |
| `extracted/paper-texture-tile.png` | 全站纸张纹理背景 | 保持小尺寸平铺纹理，避免明显接缝 |
| `extracted/portfolio-folder.svg` | 首页蓝色文件夹主体 | 保持 SVG 画布和宽高比例不变 |
| `extracted/portfolio-seal.svg` | 首页 Product / AI / UX 圆形印章 | 可编辑文字，但不要改变外圈尺寸 |
| `portfolio/profile-editorial-portrait-v1.png` | “个人概览”左侧人物插画 | 推荐保持竖版构图和人物居中 |
| `portfolio/hero/illustration/central-composition-lime-cutout-v4.png` | 联系区 Work with me 键盘拼贴 | 保持透明背景，避免裁掉外侧元素 |
| `portfolio/hero/illustration/sparkle.png` | 首页姓名旁的蓝色闪光装饰 | 保持透明背景和紧凑留白 |

## 图片规范

- 位图使用 sRGB 色彩空间。
- 插画优先使用 PNG；照片优先使用 WebP。
- 需要叠加在页面上的资源必须保留透明背景。
- 单张图片建议控制在 3 MB 以内，长边不超过 2400 px。
- 不要把标题、正文或按钮文字直接做进图片，文本应由 HTML 渲染。
- 替换现有资源时尽量保持相同文件名、尺寸比例与视觉重心。

## 新增资源

新增图片后，需要同时：

1. 放入语义明确的子目录。
2. 使用小写英文和连字符命名，必要时添加版本号，如 `profile-portrait-v2.png`。
3. 在 `index.html` 使用相对路径引用。
4. 在本文件中补充用途说明。
5. 提交时显式暂存对应文件，不使用 `git add .`。
