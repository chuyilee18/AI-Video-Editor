# 项目任务路线

## 第一阶段：跑通核心流程

- [ ] Director Agent 扫描 `videos/raw/`，输出素材分析到 `output/analysis/`。
- [ ] Editor Agent 根据分析结果生成剪辑时间线到 `output/timeline/`。
- [ ] Subtitle Agent 生成并校对字幕，保存到 `output/subtitles/`。
- [ ] 渲染预览到 `output/drafts/`，记录执行信息到 `output/logs/`。
- [ ] QA Agent 检查画面、声音、字幕和导出规格。
- [ ] 人工确认后将成片输出到 `output/final/`。

## 后续阶段

- [ ] Music Agent：配乐建议、音量控制和节奏匹配。
- [ ] Cover Agent：封面选帧、标题和平台适配。
- [ ] 支持 TikTok、小红书和视频号的独立导出预设。
- [ ] 支持 FFmpeg 渲染、Whisper 字幕和 CapCut 草稿导出。

原始素材始终只读。开始实现前应先查看 `docs/architecture.md` 和 `docs/io-specification.md`。
