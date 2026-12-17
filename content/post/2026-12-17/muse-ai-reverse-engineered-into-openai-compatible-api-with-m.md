---
title: "Muse.ai reverse‑engineered into OpenAI‑compatible API with multimodal support"
slug: "muse-ai-reverseengineered-into-openaicompatible-api-with-multimodal-support"
description: "Muse.ai 的网页端功能已被逆向封装为标准的 OpenAI 兼容 RESTful API，提供对话、文生图、文生视频/图生视频等多模态能力，并实现多账号池轮转与 48 h 自动续期。"
date: 2026-12-17T12:07:32+05:30
tags: [OpenAI, MuseAI, API, Multimodal]
categories: ["AI", "Artificial Intelligence", "APIs", "Multimodal Models", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/245863319?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Muse.ai reverse‑engineered into OpenAI‑compatible API with multimodal support

Muse.ai 的网页端功能已被逆向封装为标准的 OpenAI 兼容 RESTful API，提供对话、文生图、文生视频/图生视频等多模态能力，并实现多账号池轮转与 48 h 自动续期。

## 🔍 Overview
- 把 Muse(muse.ai) 逆向封装为 OpenAI 兼容接口，支持对话、文生图、文生视频/图生视频、多账号池轮转与 48h 自动续期。
- 将 muse.ai 网页端的前沿多模态能力逆向工程封装为标准的 OpenAI 兼容 RESTful API。

## 🧩 How it works
- 通过无头浏览器 CDP 协议穿透、热备 WebSocket 隧道复用与动态 Session 管理，原生支持文本对话（2~3 秒级流式首字响应）、文生图、图生图编辑、文生视频、首帧图生视频。
- 支持多账号池亲和轮转、双层全自动保活（48 小时 VM 续租 + 原生 One‑Tap 30/90 天静默免密续签），并提供配套 Chrome 一键导号扩展。
- 识别 muse.ai 滚动 24 小时视频额度耗尽提示并在 5~10 秒内快速失败（不再傻等 600 秒或误点预约生成）。
- 基于最早出片时间戳智能计算账号视频冷却时长（30 分钟～6 小时阶梯递增，仅限制视频通道，不影响生图与对话），并在同一视频任务内自动换号继续生成。
- 视频选号优先挑选 24h 出片数最少的健康账号，管理台支持查看 ⏳ 冷却倒计时、24h视频计数及手动「解除视频冷却」。

## ⚙️ Key features
- `/v1/chat/completions` 与 `/v1/responses` 支持标准 `image_url` / `input_image` 真实图片上传。
- 新增 OpenAI 兼容 `GET /v1/videos/{task_id}/content` 视频流端点。
- Anthropic `/v1/messages` 纯文本接口与 `x-api-key` 鉴权。
- 多参考图逐张顺序上传确认。
- 上游过载时双账号并行竞速生视频。
- 全新侧边栏管理台 UI，支持查看冷却计时、视频计数并手动解除冷却。
- 只需更新服务，浏览器扩展（1.0.3）与油猴脚本（1.1.2）无需升级。
- 上传一张商品图，就能做出口播带货视频、剧情带货短剧和整套电商详情页。
- 生成的图片恢复原图尺寸：图片任务现在会自动打开查看器取原图（实测 1344x1792）；取不到时仍返回缩略图。

## 🚀 Availability
- 容器托管部署（`MUSE2API_MANAGED_DEPLOYMENT=1`）在本地与远端版本号一致、仅提交哈希不同时显示「同版本，提交不同」。
- 新增 `deploy/windows/muse2api.bat` 与 `muse2api.ps1` 控制脚本；修复 Chromium CDP `__Host-` 前缀 Cookie 注入丢失及浏览器回写伪造 7 天有效期问题。
- 修复公开接口 `/admin/update/check` 返回 200 导致顶栏误报「✓ 已登录」的问题；粘贴保存 API Key 时先通过 `/admin/status` 验真再覆盖，支持回车保存与任意自定义前缀密钥。
- `muse.ai/api/session` 仅续签 48 小时 `hatch_vml` 工作区租约，不延长 30 天 `hatch_sess` 主登录态。
- 现打通原生 One‑Tap 免密续签协议：当 `hatch_sess`（`<15 天`）、`hatch_native_auth_device`（`<15 天`）或 `__Host-hatch_one_tap`（`<30 天`）临期，或遇到 `HTTP 401` 时，自动按账号独立代理静默刷新 **30 天 `hatch_sess` + 90 天 `__Host-hatch_one_tap`**。
- 有效期改为 `min(hatch_vml, hatch_sess)` 并在管理台展示 `会话 30d · 免密✓`。
- 放宽助手后台检索阶段（Stop 按钮仍在时）流式等待阈值至 90 秒，防止多阶段排查在 5 秒停顿后被提前截断。
- `ensure_page` 在 `login_wait > 20s` 时支持两阶段自动重发 `Page.navigate`。
- `Store` 全面加 `RLock`、任务进度写盘节流并定时回收超期临时下载目录。
- 适配 muse.ai 2026-12 聊天视频懒加载封面卡片改版（`data-hatch-video-wrapper`），自动打开媒体查看器提取真实 `<video>` 视频流并可靠关闭弹窗。
- 提示词预授权且自动点击「改用内置通道」选项；修复「已按你上传的那张图作为第一帧生成」中文回复在附件延迟挂载前被误判为纯文字拒答的问题。

#OpenAI #MuseAI #API #Multimodal

---

*Source: [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api)*
