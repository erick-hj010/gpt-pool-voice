---
name: gpt-pool-voice
description: 用自己的 ChatGPT 免费号池令牌搭全双工语音通话网页（逆向 /realtime/wm + WebRTC），号池轮换、通话中发文字/图片、自动打断。触发：GPT语音、号池语音、免费语音通话、realtime语音、voice chat网页。
---

# GPT 号池全双工语音

官方 GPT-Live API 按分钟收费；ChatGPT 网页语音走 `/realtime/wm` + WebRTC，免费号 `access_token` 即可驱动。本技能基于开源项目 dyhhhhhh/chatgpt-web-voice（MIT），把自己的号池变成语音通话网页。

实测记录：2026-12-19 用一个正常耗材号令牌本地跑通 SDP 交换，`/realtime/wm` 返回 201 与合法 answer SDP，远端描述设置成功。媒体连通与真人通话质量未实测。

## 架构

浏览器终结 WebRTC 媒体；服务器只做号池管理、SDP 代理到 chatgpt.com、通话中图片上传、会话绑定。令牌只在服务器端，不下发浏览器。

## 部署

```bash
git clone https://github.com/dyhhhhhh/chatgpt-web-voice.git
cd chatgpt-web-voice
cp data/accounts.example.json data/accounts.json   # 填号池令牌，chmod 600
cp .env.example .env                               # 改 VOICE_AUTH_KEY 为强随机
docker compose up --build
# 打开 http://127.0.0.1:8000/voice.html
```

无 Docker：Python 3.11+ 建 venv，`pip install -r requirements.txt`，`VOICE_AUTH_KEY=强随机 uvicorn app.main:app --host 0.0.0.0 --port 8000`。

## 号池配置（一个号就能跑）

不需要号池。一个免费号就够反代：浏览器登录 chatgpt.com，打开 `https://chatgpt.com/api/auth/session`，复制返回里的 `accessToken`，填进 `data/accounts.json` 一条即可。号池只是增强：多号自动轮换、通话中失效换号重连、额度分摊；没有池子的人单号照样全双工，号死了手动换令牌。

每号一条：`email`、`access_token`、`device_id`（UUID）、`proxy`（可选出口）、`status`。令牌文件权限 600，不进 git、不进日志、不发聊天。

## 功能

- 全双工语音通话，自动打断（barge-in）
- 通话中 DataChannel 发文字（relay_message）、上传图片给模型看
- 字幕流、会话绑定、号池故障切换
- 前端通话页 static/voice.html，可换皮嵌入自己站点；对外开放必须加 VOICE_AUTH_KEY 鉴权并限流

## 验收

1. 打开通话页，点开始，浏览器授权麦克风
2. 服务器日志见 `/realtime/wm` 201，页面进入通话状态能对话
3. 通话中发一条文字、传一张图，模型有反应
4. 故意填一个失效令牌排第一，确认自动换号

## 风险（先算自己这边）

- 逆向接口：OpenAI 随时可改协议或封号，号池按耗材定位，主号永不进池
- 免费号语音额度与风控未知，批量滥用易整池回收；自用小流量
- 对外开放等于把号池借给陌生人烧，务必鉴权、限流、隔离部署，不与主资产同机
- 令牌泄露等于账号被接管，文件 600、传输走加密通道、用完即删临时副本
