# 个人简历 / Personal Resume

本仓库保存我的个人简历源代码。简历用纯 HTML/CSS 手写，不依赖框架、构建工具或外部资源，直接用浏览器打印即可导出 A4 单页 PDF。

## 📄 简历版本

| 文件 | 语言 | 说明 |
| --- | --- | --- |
| `resume_zh_academic.html` | 中文 | 学术 / 科研方向，含证件照 |
| `resume_en_academic.html` | 英文 | Academic / research track |

两版均为 **A4 单页** 排版（`@page` 边距 12mm × 15mm），内容包含教育背景、科研经历、奖项与技能；正文间距已调至接近满页，多余空白很少。

## 🖨 导出 PDF

1. 用 Chrome / Edge / Safari 打开要导出的 HTML 文件。
2. 按 `Ctrl + P`（Windows/Linux）或 `Cmd + P`（Mac）打开打印预览。
3. **推荐的打印设置**：
   - **目标打印机 (Destination)**：另存为 PDF (Save as PDF)
   - **纸张 (Paper size)**：A4，缩放 (Scale) 100%
   - **边距 (Margins)**：默认 (Default) —— 页面边距已在 HTML 的 `@page` 规则里设好，选「无 (None)」会覆盖 CSS 边距、内容顶到纸边
   - **背景图形 (Background graphics)**：✅ 勾选 —— 确保背景色和装饰线正常输出
   - **页眉和页脚 (Headers and footers)**：❌ 取消勾选 —— 避免浏览器自动加上网址、日期
4. 点击「保存」。

> 保存时的默认文件名取自 HTML 的 `<title>`：
> - 中文版 → `杨永豪_简历_202610.pdf`
> - 英文版 → `Yonghao_Yang_CV_202610.pdf`
> 版本更新时同步改 `<title>` 里的年月即可，导出文件名会自动带上。

## 📁 目录结构

```
.
├── resume_zh_academic.html   中文简历（A4 单页）
├── resume_en_academic.html   英文简历（A4 单页）
├── photo.jpeg                证件照（中文版引用）
├── README.md
└── LICENSE
```

`*.pdf` 已在 `.gitignore` 中忽略，导出的 PDF 不会被提交进仓库；投递前请确认用的是最新一次导出的文件。

## 📄 协议 (License)

本项目采用**代码与内容分离**的版权声明模式：
- **代码模板 (Template Code)**：本项目的纯 HTML 和 CSS 排版源代码基于 [MIT License](LICENSE) 协议开源。您可以自由下载、修改样式并填入您自己的信息。
- **个人内容 (Personal Content)**：简历中的所有个人信息、履历数据以及文字表述等内容均保留所有权利 (Copyright © 2026 Yonghao Yang. All rights reserved.)。请勿在未经授权的情况下复制、分发或利用我的个人履历内容。
