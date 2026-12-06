[English](README.md) | [简体中文](README.zh-CN.md)

# 火影忍者手游离线对战录像分析与标注器 (`naruto-video-labeler`)

面向《火影忍者手游》练习赛与对战录像的**纯离线视觉事件分析工具**。绝不连接游戏客户端、不注入或发送任何操控指令，仅读取本地 MP4 录像并基于视觉信号生成可复核的 JSON 时间轴事件。

## 核心能力

- **轻量离线管线**：仅依赖 Python、NumPy 与 `ffmpeg`/`ffprobe`（不强制依赖 OCR 或视频大模型）。
- **多区域视觉事件检测**：识别摇杆与技能按钮区域动态、决斗场蓝/红圈状态、血条变化与中心受击闪光，并自动合并相邻帧以抑制单帧抖动误报。
- **单角色复盘教练**：内置 `urashiki_astro_fisher`（大筒木浦式）与 `kakashi_susanoo`（须佐能乎卡卡西）两套参考画像，支持先人工绑定角色再输出中立走位、连招分支、替身博弈与斩杀建议（未人工指定角色的样本会被拒绝，防止误判）。
- **数据合规边界**：`config/dataset_sources.json` 与 `config/sample_manifest.json` 明确记录数据源政策，训练与测试素材仅限拥有者本人提供或获明确授权的录像。

## 快速开始

```bash
cd naruto-video-analyzer
PYTHONPATH=src python3 -m naruto_video_analyzer analyze   ../upload/20789.mp4 --sample-fps 12 --output report-20789.json

PYTHONPATH=src python3 -m naruto_video_analyzer assign-character   report-2097.json --character kakashi_susanoo --output report-2097-kakashi.json

PYTHONPATH=src python3 -m naruto_video_analyzer coach   report-2097-kakashi.json --character kakashi_susanoo --output coach-2097-kakashi.json
```

## 治理与合规入口

- [NOTICE.md](./NOTICE.md) — 原创声明、公开规范来源与非官方关联说明
- [CONTRIBUTING.md](./CONTRIBUTING.md) — 贡献规范与双语文档同步约定
- [SECURITY.md](./SECURITY.md) — 安全政策与漏洞反馈方式
- [CHANGELOG.md](./CHANGELOG.md) — 版本变更记录
- [LICENSE](./LICENSE) — GNU AGPLv3
