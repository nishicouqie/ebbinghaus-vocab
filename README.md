# 艾宾浩斯单词本 (ebbinghaus-vocab)

基于艾宾浩斯遗忘曲线的背单词网页应用。单文件、纯静态、无需后端，数据保存在浏览器本地。

## 在线访问

**https://nishicouqie.github.io/ebbinghaus-vocab/**

手机、平板、电脑浏览器直接打开即可，建议「添加到主屏幕 / 收藏夹」方便下次访问。

## 特性

- 单文件 HTML，零外部依赖（无 CDN、无字体外链），也可离线打开
- 学习进度、单词本数据保存在浏览器 localStorage，不上传服务器
- 自适应手机端布局
- 四类卡片（认识 / 默写 / 填空 / 变形）· 1·2·4·7·15 间隔 + 30 天终检
- 可选「当日反复练」：模糊 / 不认识的词当天随机回炉，位置每次不同、不与上一张相邻，评「认识」才放过
- 「数据」页统计：任意区间折线图（7/30/90 天 / 全部 / 自定义）、六种指标独立开关、固定带宽 LOESS 平滑曲线（防过拟合）、趋势线、均值线、环比对比、每日明细表、热力图、后续七天预测
- 「设置」独立成页：主题、每日新词上限、终检、回炉、键位、朗读、云同步、备份
- 可选 GitHub 云同步（私有仓库 / Gist 双向合并）、edge-tts 朗读桥接、MD / Word / PDF 导出

## 版本

- 最新版：`vocab-v58.html`（v5.8），`index.html` 为同内容副本，线上直接访问即可
- 历史版本：`vocab-v2.html` … `vocab-v57.html`，仅作归档

## 说明

- 数据存在各自浏览器的本地存储中，换设备或清理浏览器数据不会自动同步
- 源文件为 index.html，修改后重新提交即可自动更新页面
## 本地开发

```bash
git clone https://github.com/nishicouqie/ebbinghaus-vocab.git
cd ebbinghaus-vocab
# 修改 index.html 后：
git add -A && git commit -m "说明" && git push
```
