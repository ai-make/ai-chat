# AI 对话

基于 Node.js Express + 原生 HTML 的 AI 对话应用，后端对接智谱AI GLM API，支持流式响应。

## 快速开始

```bash
# 1. 安装依赖
npm install

# 2. 配置 API Key
cp .env.example .env
# 编辑 .env，填入你的智谱AI API Key
# 获取 Key：https://open.bigmodel.cn/usercenter/apikeys

# 3. 启动服务
npm start
```

打开 http://localhost:3000 开始对话。

## 配置

| 环境变量 | 说明 | 默认值 |
|---------|------|--------|
| `API_KEY` | 智谱AI API Key | — |
| `API_BASE_URL` | API 地址 | `https://open.bigmodel.cn/api/paas/v4/chat/completions` |
| `API_MODEL` | 模型 | `glm-4-flash` |
| `REQUEST_TIMEOUT` | 请求超时（毫秒） | `30000` |

## 项目结构

```
├── server/
│   └── index.js      # Express 后端
├── public/
│   └── index.html    # 前端对话界面
├── .env.example      # 配置模板
└── package.json
```