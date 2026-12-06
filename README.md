# AI 超级智能体（yu-ai-agent）

基于 Spring AI + Spring AI Alibaba 的 AI 应用实战项目，包含一个支持 RAG 知识库与工具调用的 **AI 恋爱大师**、一个基于 ReAct 模式自主规划的 **AI 超级智能体**，以及配套的 Vue 3 前端和一个图片搜索 MCP 服务。

> 作者：张三李四

## 功能模块

- **AI 恋爱大师**：多轮对话、基于文件（Kryo）的对话记忆持久化、本地 / PgVector / 云知识库三种 RAG 方案、查询重写与多查询扩展、结构化恋爱报告、SSE 流式输出、工具调用与 MCP 服务调用。
- **AI 超级智能体（YxyManus）**：ReAct 循环推理，最多 20 步，按需选择工具完成搜索、抓取、下载、写文件、生成 PDF 等任务，直到调用终止工具结束。
- **工具集**：联网搜索（SearchAPI）、网页抓取（Jsoup）、资源下载、文件读写、终端命令、PDF 生成（iText）、终止任务。
- **MCP 图片搜索服务**：把 Pexels 图片搜索封装为标准 MCP Server，支持 SSE 与 stdio 两种接入方式。

## 系统架构

```mermaid
flowchart LR
    U[浏览器] --> FE[Vue 3 前端<br/>5173]
    FE -->|REST / SSE| BE[Spring Boot 后端<br/>8123 /api]
    BE --> LA[AI 恋爱大师 LoveApp]
    BE --> MA[AI 超级智能体 YxyManus]
    LA --> DSM[DashScope / 通义千问]
    LA --> OL[Ollama 本地模型]
    LA --> PG[(PgVector 向量库)]
    LA --> MEM[Kryo 文件对话记忆]
    MA --> T[工具集<br/>搜索 / 抓取 / 下载 / 文件 / 终端 / PDF]
    BE -->|MCP Client| MCP[图片搜索 MCP Server<br/>8127 或 stdio]
    MCP --> PX[Pexels API]
    T --> NET[第三方接口]
```

## 仓库结构

```text
yu-ai-agent/
├── src/main/java/com/yxy/yxyaiagent/
│   ├── agent/                 # BaseAgent、ReActAgent、ToolCallAgent、YxyManus
│   ├── advisor/               # 日志 Advisor、ReReading Advisor
│   ├── app/                   # LoveApp 恋爱大师应用
│   ├── chatmemory/            # 基于 Kryo 的文件对话记忆
│   ├── controller/            # AiController、HealthController
│   ├── rag/                   # 文档加载、向量存储、查询增强、重写
│   ├── tools/                 # 搜索、抓取、下载、文件、终端、PDF、终止
│   ├── config/                # CORS 配置
│   ├── constant/              # 文件路径常量
│   └── demo/                  # 四种大模型接入与 RAG 演示
├── src/main/resources/
│   ├── application.yml        # 主配置
│   ├── application-prod.yml   # 生产配置
│   ├── mcp-servers.json       # stdio MCP 服务注册
│   └── document/              # 恋爱知识库 Markdown
├── src/test/java/             # 单元测试
├── yu-ai-agent-frontend/      # Vue 3 + Vite 前端
├── yu-image-search-mcp-server/# 图片搜索 MCP 服务
└── Dockerfile                 # 后端镜像构建
```

## 技术栈

| 层次 | 选型 |
| --- | --- |
| 语言与框架 | Java 21、Spring Boot 3.4、Maven |
| AI 框架 | Spring AI 1.0、Spring AI Alibaba、LangChain4j（DashScope） |
| 模型接入 | 阿里云百炼 DashScope（qwen）、Ollama 本地模型 |
| RAG | Markdown 文档读取、Token 切分、关键词增强、PgVector、云端知识库 |
| 智能体 | ReAct、Tool Calling、多轮对话记忆、SSE |
| 工具与协议 | SearchAPI、Jsoup、iText、Kryo、Hutool、MCP |
| 前端 | Vue 3、Vue Router、Axios、EventSource（SSE） |
| 部署 | Docker、Nginx |

## 快速开始

### 环境要求

- JDK 21、Maven 3.8+
- Node.js 18+（前端）
- 可选：Ollama（本地模型）、PostgreSQL + PgVector（向量库）、Docker

### 1. 配置后端

编辑 `src/main/resources/application.yml`：

| 配置项 | 说明 |
| --- | --- |
| `spring.ai.dashscope.api-key` | 阿里云百炼 API Key，默认从环境变量 `DASHSCOPE_API_KEY` 读取 |
| `spring.ai.dashscope.chat.options.model` | 对话模型，默认 `qwen3.7-max` |
| `spring.ai.ollama.base-url` | Ollama 地址，默认 `http://localhost:11434` |
| `spring.ai.ollama.chat.model` | 本地模型，默认 `gemma3:1b` |
| `search-api.api-key` | SearchAPI 搜索密钥，默认从环境变量 `SEARCH_API_KEY` 读取 |
| `spring.ai.mcp.client.*` | MCP 客户端连接配置（默认注释） |
| `spring.ai.vectorstore.pgvector.*` | PgVector 配置（默认注释） |

密钥不需要写进代码，推荐通过环境变量注入：

```bash
# Windows PowerShell
$env:DASHSCOPE_API_KEY="你的百炼 Key"
$env:SEARCH_API_KEY="你的 SearchAPI Key"

# macOS / Linux
export DASHSCOPE_API_KEY=你的百炼Key
export SEARCH_API_KEY=你的SearchAPIKey
```

也可以直接在 `application.yml` 中把 `${...}` 占位改成自己的值，但不要提交到公开仓库。

如需启用 PgVector，先启动 PostgreSQL 并安装 vector 扩展，再取消 `vectorstore` 与 `datasource` 注释，按实际地址、账号和维度（默认 1536）填写。

### 2. 启动后端

```bash
mvn spring-boot:run
```

- 服务地址：`http://localhost:8123/api`
- 接口文档：`http://localhost:8123/api/swagger-ui.html`，Knife4j：`http://localhost:8123/api/doc.html`
- 运行产物：`tmp/`（对话记忆、下载文件、生成的 PDF）

### 3. 启动前端

```bash
cd yu-ai-agent-frontend
npm install
npm run dev
```

访问 `http://localhost:5173`，页面包括首页、AI 恋爱大师（`/love-master`）与 AI 超级智能体（`/super-agent`）。前端通过 `EventSource` 直连 `http://localhost:8123/api` 的 SSE 接口。

### 4. 启动图片搜索 MCP（可选）

先在 `ImageSearchTool` 中填入 Pexels API Key，然后二选一：

```bash
# SSE 方式，默认端口 8127
cd yu-image-search-mcp-server
mvn spring-boot:run
```

```bash
# stdio 方式：先打包，再由主应用按 mcp-servers.json 启动
cd yu-image-search-mcp-server
mvn -DskipTests package
```

SSE 方式需要在主应用 `application.yml` 中打开 `spring.ai.mcp.client.sse` 配置；stdio 方式使用 `src/main/resources/mcp-servers.json` 中登记的 jar 路径。

## 接口概览

统一前缀 `/api`。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/ai/love_app/chat/sync` | 同步对话 |
| GET | `/ai/love_app/chat/sse` | SSE 流式对话（Flux） |
| GET | `/ai/love_app/chat/server_sent_event` | SSE 流式对话（ServerSentEvent 包装） |
| GET | `/ai/love_app/chat/sse_emitter` | SSE 流式对话（SseEmitter，3 分钟超时） |
| GET | `/ai/manus/chat` | 超级智能体流式执行 |
| GET | `/health/` | 健康检查 |

对话参数：`message` 为提问内容，`chatId` 为会话标识（用于区分对话记忆）。

## 部署

### 后端镜像

```bash
docker build -t yu-ai-agent .
docker run -p 8123:8123 -e SPRING_PROFILES_ACTIVE=prod yu-ai-agent
```

生产配置写在 `application-prod.yml`，数据库与模型密钥建议通过环境变量或挂载配置注入。

### 前端镜像

```bash
cd yu-ai-agent-frontend
docker build -t yu-ai-agent-frontend .
docker run -p 80:80 yu-ai-agent-frontend
```

`nginx.conf` 已配置将 `/api/` 反向代理到 `host.docker.internal:8123`，并关闭代理缓冲以支持 SSE。部署到服务器时把代理地址改为实际后端地址。

## 常见问题

**调用模型报 401 / 鉴权失败**
检查 `spring.ai.dashscope.api-key` 是否为自己的有效密钥，模型名称是否在当前账号权限内。

**前端收不到流式消息**
确认后端已启动、端口 8123 可访问；SSE 经过 Nginx 时需关闭 `proxy_buffering`，并适当调大 `proxy_read_timeout`。

**恋爱大师回答没有引用知识库**
本地 RAG 需要 `document/` 下的 Markdown 文件；PgVector 方案需先启动数据库并写入向量数据。

**智能体只回复不调用工具**
确认工具已注册（`ToolRegistration`）且模型支持 Tool Calling；可在日志中查看工具调用请求与结果。

**MCP 服务连接失败**
SSE 方式先启动 MCP 服务（8127）再启动主应用；stdio 方式确认 jar 已打包且 `mcp-servers.json` 路径正确。

**Ollama 连接失败**
执行 `ollama pull gemma3:1b` 并确认 `http://localhost:11434` 可访问。
