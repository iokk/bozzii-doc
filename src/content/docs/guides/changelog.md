---
title: 更新日志
description: 铂子 API 文档站点与接口能力更新记录。
---

## 2026-12-04

- **上线「铂子出图」在线工作台文档**：新增[铂子出图使用指南](/guides/bozzii-image/)，介绍如何通过统一账号登录 [https://image.bozzii.com](https://image.bozzii.com)、绑定 `ai.bozzii.com/keys` 令牌、使用 6 款预置生图模型与局部重绘编辑器，以及查看实时额度与充值入口。

## 2026-11-26

- **开放 Seedance 2.5 至标准定价与鹅组分组**：`seedance-2-5` 与 `seedance-2-5-flash` 现已接入 `标准定价`、`鹅组测试`、`鹅组开发` 分组（走按秒特价线路，按分辨率与秒数计费；仅支持公网 HTTPS 素材链接，不支持首尾帧与 Base64，详见[视频生成](/guides/videos/)）；`XSEEK官方` 分组保持火山方舟官方原版通道不变。

## 2026-11-25

- **升级视频生成至官方原版火山方舟通道**：[视频生成](/guides/videos/) 模型统一规范为 `seedance-2-5`（映射官方 `doubao-seedance-2-5-260628`）与 `seedance-2-5-flash`（映射官方 `doubao-seedance-2-5-flash-261115`），完整支持单图首帧、首尾帧、多模态参考及 Base64 小图（≥300px）。

## 2026-11-24

- **模型清单同步**：新增 Google Gemini 4 系列（`gemini-4-argon`、`gemini-4-carbon`、`gemini-4-hydrogen`、`gemini-4-neon`、`gemini-3.8-flash`）、`claude-fable-5-2` 与生图模型 `seedream-5-5`。

## 2026-11-22

- **全站文档重构**：统一品牌名称为「铂子 API」，合并冗余页面，按「快速入门 → 协议与能力 → 模型与计费 → 客户端与 SDK → 最佳实践与排错」重组结构。
- **补充网关限流与并发规范**：公开边缘与模型层温和限流参数（通用接口 `20 req/s` 突发 `60`、生图接口 `3 req/s` 突发 `15`、模型速率 `300 RPM`）。
- **实时校准模型与协议矩阵**：
  - 新增国产主力模型 `hy4`、`hy4-flash`、`mimo-v2.6-flash`、`mimo-v2.6-pro` 与 `deepseek-v4.1-flash`。
  - 新增国际主流开发测试模型 `gpt-6.2-sol`、`gpt-6.2-astra`、`grok-4.6`、`grok-4.7`；`claude-sonnet-5-5`、`claude-opus-5-5` 等支持通过 SDK / curl 与 Claude Code 直接调用。
  - 生图文档新增 `gpt-image-2.6-flare`、`gpt-image-2.6-sunburst` 与 `gemini-nano-banana-2.1` 说明。
  - 补充完整计费细则（7.30 汇率、缓存读写、长上下文阶梯、谷时半价、失败退费）、限流与超时保活参数（1,000/2,000 RPM、120s/300s/600s、10s `: PING`、100MB 请求体）以及[安全、隐私与客服支持](/guides/security-and-support/)指南。
- **修正代码示例**：修复重试示例中无差别重试 4xx 错误的逻辑，补充精准状态码过滤与 `User-Agent` 注意事项。

## 2026-11-04

- 更新模型清单、生图模型列表及接口状态说明。

## 2026-10-29

- 文档站点首次上线。
