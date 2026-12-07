# Limarc 圣杯签

在线预览：<https://liaofanchengzhen.github.io/limarc-shengbei/>

打开链接自动掷筊；第一杯必为圣杯，随后抽一支签。

## 玩法

- 页面加载后自动掷筊（第一杯固定圣杯）
- 圣杯 → 取签，签纸从下方抽出
- 笑杯 / 阴杯 → 神明未允，需再掷；可返回上一签
- 支持空格 / 回车再求一签
- 支持系统分享，或复制签文

## 内容

- 36 支签，每支含：签号、签等、签题、四句签诗、解签、宜、忌
- 签库在 `index.html` 底部 `LOTS` 数组里，直接改文字即可
- 签等：上上 / 上吉 / 中吉 / 中平 / 下下

## 技术

- 单文件，无框架、无外部字体、无网络依赖
- 筊杯用 SVG + Web Animations API 做抛掷 / 翻转
- 签纸用 CSS 渐变模拟纸纹，滑出动画
- 适配手机，支持 `prefers-reduced-motion`

## 本地预览

```bash
cd shengbei
python3 -m http.server 8081 --bind 127.0.0.1
```

## 声明

杯象为引，签文为戏作，仅供一乐。
