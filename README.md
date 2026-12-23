---
dg-home: true
dg-publish: true
---
# 介绍

这是凌燕整理的高中（存疑）知识点仓库。

目前已上传生物、物理两科的必修一。数学、化学还在制作和审查中（所以不要翻阅），做好后会陆续传上来，其他学科暂时没有计划。

数学、物理、英语会尽量多扩展一些课外内容；生物和化学受阶段所限，能扩展的空间不大。

# 使用方法
## 1. 在线浏览

在线网站（由 Quartz 构建，支持双链、图谱与全文搜索）：
**https://hl-lyat25.github.io/Knowledge-project/**

也可从各科欢迎页直接开始：

- [数学（函数外的内容完成度极低）](https://hl-lyat25.github.io/Knowledge-project/math/总言/欢迎)
- [英语](https://hl-lyat25.github.io/Knowledge-project/english/欢迎)
- [物理](https://hl-lyat25.github.io/Knowledge-project/physics/总/欢迎)
- [生物](https://hl-lyat25.github.io/Knowledge-project/biology/总/欢迎)
- [化学（有待审查）](https://hl-lyat25.github.io/Knowledge-project/chemistry/总/欢迎)

## 2. 离线包

笔记按 Obsidian 兼容的格式写成，建议用 [Obsidian](https://obsidian.md) 打开。

1. 到 [Releases](https://github.com/hl-lyat25/Knowledge-project/releases) 里下载需要的科目 zip
2. 解压到合适的目录
3. 首次使用时，在 Obsidian 的“管理仓库”中选择“打开本地仓库”，指向刚解压的目录

之后就可以正常看了。

# 本地构建（Quartz）

本站网页由 [Quartz](https://quartz.jzhao.xyz) 从 `content/` 目录中的笔记自动生成。如需在本地构建或预览：

```bash
npm install                 # 安装依赖
npx quartz plugin install   # 安装 Quartz 插件（首次构建前必须）
npx quartz build --serve    # 构建并启动本地预览，默认 http://localhost:8080
```

- 边写边看：`npx quartz build --serve --watch`，笔记改动会自动重建
- 仅构建：`npx quartz build`，静态产物输出到 `public/` 目录
- 推送到 `main` 分支后，GitHub Actions 会自动重新构建并发布到 [GitHub Pages](https://hl-lyat25.github.io/Knowledge-project/)

# 注意事项

- 仓库内容有 AI 参与整理
- 部分图片取自教材、教辅和科普网站，如有侵权请告知，我会尽快删除
- 本仓库以 [GPLv3](LICENSE) 协议分发