# 做书工具（翻页书）

2026-12-26 在 GitHub 上按「最新、好用、用的人多」挑的，做空间/软件里的翻页书效果用。

## 首选：StPageFlip + react-pageflip（一套）

- StPageFlip：https://github.com/Nodlik/StPageFlip
  - 931 星，2026-12-24 还在更新；专门做真实翻书效果；MIT 许可，免费能用。
- react-pageflip：https://github.com/Nodlik/react-pageflip
  - 766 星，2026-12-20 更新；上面那个的 React 版，做 Muse 空间正好用；MIT 许可。

## 没选的

- android-PageFlip（1745 星）：安卓 Java 的，做网页空间用不上。
- flipbook-js（27 星）：轻量，但用的人少，没写明许可。
- 2025-2026 年新出的几个翻页库：太新，星数个位数，没人验证过，不敢用。

## 用法

做翻页书/笔记空间时，先用 react-pageflip；要更细的控制再下沉到 StPageFlip 本体。

## 美观方面（2026-12-26 补）

- 3d-book-image-css-generator：https://github.com/scastiel/3d-book-image-css-generator
  - 658 星，2026-12-22 更新，MIT。把一张封面图做成立体书：有书脊、有页边厚度、有光影，还能导出 CSS 直接嵌进页面。做书的封面展示、书架上立着的书，用它。
- virtual-bookshelf：https://github.com/petargyurov/virtual-bookshelf
  - 445 星，2026-12-20 更新。纯 CSS/HTML/JS 做的书架，一排书脊立在架子上。没写明许可，借鉴样式可以，整段搬代码要小心。
- Zaya：https://github.com/ibra-kdbra/Zaya
  - 52 星，2026-12-16 更新，MIT。把 PDF 做成真实翻书体验的阅读器，纸感和阴影做得细。

## 美观样式补充（2026-12-26，孙龙说第一个立体书挺好，又找了一轮）

这一轮找到的都是小项目，星数不高，适合借鉴样子，不适合整套照搬：

- book-flip：https://github.com/shiarauzo/book-flip
  - 10 星，2026-12-23 更新。3D 书打开时页面弯曲的动作做得很顺，WebGL 实现。
- animated-book-slider-threejs：https://github.com/pakagronglb/animated-book-slider-threejs
  - 12 星，2026-12-09 更新。3D 书滑动展示，画面冲击力强。
- book-slider-3d：https://github.com/shreejai/book-slider-3d
  - 13 星。3D 书翻页带声音。
- casebound：https://github.com/OthmanAdi/casebound
  - 1 星。精装硬壳书摆在书架上，滚动有重量感，书能抽出来转着看。样子好，太新。

结论：美观主力还是 3d-book-image-css-generator（立体封面）+ virtual-bookshelf（书架样子），上面几个当灵感参考。

## 孙龙亲自挑中的（2026-12-26）

- leafthrough：https://github.com/dmtrbrl/leafthrough
  - 演示（看效果）：https://dmtrbrl.github.io/leafthrough/
  - 演示 three 版：https://dmtrbrl.github.io/leafthrough/three.html
  - 真实 3D 翻页杂志，three.js + TypeScript，页面弯曲像真纸。孙龙看过演示后说把这个存进库。
