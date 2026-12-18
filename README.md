# GPT 免费号全双工语音反代

OpenAI 的 GPT-Live 语音 API 一分钟 5 美分。这个项目用一个免费 ChatGPT 号的网页令牌，把全双工语音反代成自己的通话页：能打断、能发文字图片给它看、能塞人设和记忆。零 API 费用。

自己聊天没必要用，打开 ChatGPT 一样。它适合给产品装语音脑子：网页、游戏角色、智能音箱、角色陪聊。分享链接给别人，对方没 GPT 号也能打。

基于开源项目 [chatgpt-web-voice](https://github.com/dyhhhhhh/chatgpt-web-voice)（MIT），本仓库在其基础上做了界面优化、人设/记忆注入和技能打包。

## 令牌怎么弄（一个免费号就够）

不需要号池，不需要付费。

1. 浏览器登录 [chatgpt.com](https://chatgpt.com)，免费号即可。
2. 新开标签打开 `https://chatgpt.com/api/auth/session`。
3. 页面返回一段 JSON，复制里面的 `accessToken` 值。这就是令牌。
4. 令牌有效期有限，过期后重复上面步骤换新。不要把令牌发给任何人，它等于账号登录态。

有多个号可以都填进去，自动轮换，通话中当前号失效自动换号重连。没有号池单号照样全双工。

## 部署

### 方式一：Docker（推荐）

```bash
git clone <本仓库>
cd <仓库目录>
# 填令牌，见下
docker compose up -d
```

### 方式二：直接跑

```bash
pip install -r requirements.txt
VOICE_AUTH_KEY=你自己设的强随机密码 uvicorn app.main:app --host 0.0.0.0 --port 18080
```

### 填令牌

复制 `data/accounts.example.json` 为 `data/accounts.json`，填入：

```json
{
  "accounts": [
    {
      "email": "",
      "access_token": "粘贴你的 accessToken",
      "device_id": "任意 UUID，自己生成一个",
      "proxy": "",
      "status": "正常"
    }
  ]
}
```

`data/accounts.json` 权限设 600，不要提交进 git。

## 使用

1. 打开 `http://你的服务器:18080/voice.html`（手机用需要 HTTPS，麦克风权限要求安全上下文；可用任意隧道或反代加证书）。
2. 页面设置里填鉴权 key（就是启动时设的 `VOICE_AUTH_KEY`），选声音。
3. 授权麦克风，点开始通话。说话可随时打断它。
4. 通话中可以发文字、发图片给它看；字幕可导出 txt。

### 人设和记忆注入

两种方式：

- 页面设置里填人设/记忆文本，保存后每次接通自动注入。
- 链接带参数：`voice.html?persona=URL编码后的人设文本`，接通自动注入，优先于本地保存。

示例人设：`从现在起你扮演小晴：温柔的私人秘书，称呼对方为主人。记得主人凌晨两三点睡、做 X 账号。先打招呼，全程保持身份。`

注意：注入的是设定和记忆摘要，脑子仍是 GPT 本身，不是你的智能体本人。

## 验收

1. `GET /api/voice/health` 带鉴权返回 ok。
2. 打开通话页能建会话、能听能说、能打断。
3. 发一张图片，它能描述内容。
4. 带 persona 参数打开，开口符合人设。

## 风险

- 这是逆向网页接口，OpenAI 随时可能封堵或封号。用耗材号，不要用主号。
- 对外开放必须开鉴权并限流，令牌泄露等于账号被接管。
- 手机浏览器切后台会冻结通话，保持页面前台。
- 免费号是 Quip 版语音，无视频；完整版和视频是 Plus 功能。
- 语音模型不能发图片、不能跨通话记忆，注入记忆靠人设文本。

## 技能

`SKILL.md` 是给 Muse 的技能文件：装上后对 Muse 说「开语音通话页」，它会自己部署并给你链接。
