# EverOS 接口使用说明

EverOS 是一个 local-first memory runtime：对外提供 HTTP API，对内把 conversations、files、agent trajectories 写成可读 Markdown，再同步 SQLite 与 LanceDB 索引。默认服务地址如下：

```bash
BASE=http://127.0.0.1:18003
```

如需启动服务：

```bash
cd /mnt/disk_1_4t/kathy/EverOS
.venv/bin/everos server start --host 127.0.0.1 --port 18003 --root /home/kathy/EverOS/.everos
```

当前服务运行在 tmux：

```bash
tmux attach -t everos_server
```

## 配置

主要配置文件：

```text
/mnt/disk_1_4t/kathy/EverOS/.everos/everos.toml
```

当前建议配置：

```toml
[llm]
model = "kimi-k2.6"
base_url = "https://api.moonshot.cn/v1"

[multimodal]
model = "moonshot-v1-32k-vision-preview"
base_url = "https://api.moonshot.cn/v1"

[embedding]
model = "Qwen/Qwen3-Embedding-4B"
base_url = "http://127.0.0.1:18001/v1"

[rerank]
provider = "vllm"
model = "Qwen/Qwen3-Reranker-4B"
base_url = "http://127.0.0.1:18002"
```

API key 只放在本地配置里，不要提交到 Git。

### 需要配置 OSS 吗？

不需要。多模态文件有三种传法：

| 方式 | 是否需要 OSS | 适合场景 |
|---|---:|---|
| `base64` | 否 | 小文件、本地快速测试 |
| `file://` | 否 | 文件已在 EverOS 服务所在机器上 |
| `http(s)://` URL | 可选 | 大文件、生产环境、对象存储或公网可访问文件 |

OSS/S3/MinIO 只是为了生成可访问 URL，例如 presigned URL。EverOS 本身不要求配置 OSS。

## 通用约定

大多数接口返回统一 envelope：

```json
{
  "request_id": "string",
  "data": {}
}
```

常用 scope 字段：

| 字段 | 默认 | 说明 |
|---|---|---|
| `app_id` | `default` | 应用隔离 |
| `project_id` | `default` | 项目隔离 |
| `session_id` | 无 | 一段对话或一次 agent run |
| `user_id` | 无 | 用户记忆 owner |
| `agent_id` | 无 | agent 记忆 owner |

`user_id` 和 `agent_id` 通常二选一：用户记忆用 `user_id`，agent 记忆用 `agent_id`。

## 运维接口

### GET /health

检查服务是否存活。

```bash
curl "$BASE/health"
```

期望返回：

```json
{"status":"ok"}
```

### GET /metrics

Prometheus 格式指标。

```bash
curl "$BASE/metrics"
```

## 记忆接口

### POST /api/v1/memory/add

写入一批消息。EverOS 会先放入 session buffer；如果边界检测触发，会立刻抽取并写入 Markdown 记忆。

```bash
TS=$(($(date +%s) * 1000))

curl -X POST "$BASE/api/v1/memory/add" \
  -H 'Content-Type: application/json' \
  -d "{
    \"session_id\": \"demo-001\",
    \"app_id\": \"default\",
    \"project_id\": \"default\",
    \"messages\": [
      {
        \"sender_id\": \"alice\",
        \"role\": \"user\",
        \"timestamp\": $TS,
        \"content\": \"I love climbing in Yosemite every spring.\"
      }
    ]
  }"
```

响应：

```json
{
  "request_id": "...",
  "data": {
    "message_count": 1,
    "status": "accumulated"
  }
}
```

`status` 含义：

| 值 | 说明 |
|---|---|
| `accumulated` | 已进入 buffer，尚未抽取 |
| `extracted` | 本次已触发抽取并写入记忆 |

### POST /api/v1/memory/flush

强制把某个 session buffer 抽取成记忆。对话结束或测试时建议调用。

```bash
curl -X POST "$BASE/api/v1/memory/flush" \
  -H 'Content-Type: application/json' \
  -d '{
    "session_id": "demo-001",
    "app_id": "default",
    "project_id": "default"
  }'
```

响应：

```json
{
  "request_id": "...",
  "data": {
    "status": "extracted"
  }
}
```

`status` 可能是：

| 值 | 说明 |
|---|---|
| `extracted` | 有待处理消息，已完成抽取 |
| `no_extraction` | buffer 为空 |

### POST /api/v1/memory/search

语义搜索记忆。用户轨道搜 episodes/profile，agent 轨道搜 cases/skills。

```bash
curl -X POST "$BASE/api/v1/memory/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "user_id": "alice",
    "app_id": "default",
    "project_id": "default",
    "query": "Where do I like to climb?",
    "method": "hybrid",
    "top_k": 5,
    "include_profile": true
  }'
```

常用字段：

| 字段 | 说明 |
|---|---|
| `user_id` / `agent_id` | 二选一 |
| `query` | 搜索问题 |
| `method` | `keyword`、`vector`、`hybrid`、`agentic` |
| `top_k` | 返回数量；默认 `-1` 使用服务端策略 |
| `include_profile` | 用户搜索时同时返回 profile |
| `filters` | 过滤条件 |

搜索 agent 记忆：

```bash
curl -X POST "$BASE/api/v1/memory/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "agent_id": "codex",
    "query": "How did I fix the parser bug?",
    "method": "hybrid",
    "top_k": 5
  }'
```

### POST /api/v1/memory/get

分页列出某类记忆，不做语义排序。

```bash
curl -X POST "$BASE/api/v1/memory/get" \
  -H 'Content-Type: application/json' \
  -d '{
    "user_id": "alice",
    "memory_type": "episode",
    "page": 1,
    "page_size": 20,
    "sort_order": "desc"
  }'
```

`memory_type` 可选：

| 类型 | owner |
|---|---|
| `episode` | `user_id` |
| `profile` | `user_id` |
| `agent_case` | `agent_id` |
| `agent_skill` | `agent_id` |

## 多模态写入

多模态仍然走 `/api/v1/memory/add`，区别是 `content` 从字符串变成数组。

支持类型：

| type | 格式 |
|---|---|
| `text` | 普通文本 |
| `image` | PNG、JPG、GIF、WebP、SVG |
| `pdf` | PDF |
| `audio` | MP3、WAV 等 |
| `doc` | DOC、DOCX、PPT、PPTX、XLS、XLSX |
| `html` | HTML |
| `email` | EML、MSG |

### HTML base64 测试

```bash
HTML_B64=$(printf '<html><body><h1>Release</h1><p>Version 9.9.9 ships Dark Mode.</p></body></html>' | base64 -w0)
TS=$(($(date +%s) * 1000))

curl -X POST "$BASE/api/v1/memory/add" \
  -H 'Content-Type: application/json' \
  -d "{
    \"session_id\": \"mm-html-001\",
    \"messages\": [{
      \"sender_id\": \"alice\",
      \"role\": \"user\",
      \"timestamp\": $TS,
      \"content\": [{
        \"type\": \"html\",
        \"base64\": \"$HTML_B64\",
        \"ext\": \"html\",
        \"name\": \"notes.html\"
      }]
    }]
  }"
```

然后：

```bash
curl -X POST "$BASE/api/v1/memory/flush" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"mm-html-001"}'

curl -X POST "$BASE/api/v1/memory/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "user_id": "alice",
    "query": "Dark Mode 9.9.9",
    "method": "hybrid",
    "top_k": 5
  }'
```

### 本地文件

服务端能读到的文件可以用 `file://`：

```json
{
  "type": "pdf",
  "uri": "file:///absolute/path/to/report.pdf"
}
```

Office 文件：

```json
{
  "type": "doc",
  "uri": "file:///absolute/path/to/slides.pptx"
}
```

Office 解析需要 LibreOffice：

```bash
libreoffice --version
```

### URL 文件

普通 URL 或 OSS/S3 presigned URL 都可以：

```json
{
  "type": "image",
  "uri": "https://example.com/whiteboard.png",
  "name": "whiteboard.png"
}
```

## OME 接口

### POST /api/v1/ome/trigger

手动触发 Offline Memory Evolution 策略，例如反思、聚类、profile/skill 精炼。

```bash
curl -X POST "$BASE/api/v1/ome/trigger" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "reflect_episodes",
    "timeout": 120,
    "force": true
  }'
```

响应：

```json
{
  "status": "ok",
  "name": "reflect_episodes"
}
```

## Knowledge Wiki 接口

Knowledge Wiki 是可编辑、可溯源的 Markdown 知识库，支持文档上传、分类、主题拆分和检索。

### POST /api/v1/knowledge/documents

上传文档并抽取 topic。

```bash
curl -X POST "$BASE/api/v1/knowledge/documents" \
  -F "file=@/absolute/path/to/doc.md" \
  -F "title=Demo Document" \
  -F "source_type=file" \
  -F "category_id=engineering" \
  -F "app_id=default" \
  -F "project_id=default"
```

响应包含：

| 字段 | 说明 |
|---|---|
| `doc_id` | 文档 ID |
| `category_id` | 分类 |
| `topic_count` | 拆出的 topic 数 |
| `md_path` | Markdown source of truth 路径 |
| `original_file_path` | 原始文件保存路径 |

### GET /api/v1/knowledge/documents

分页列出文档。

```bash
curl "$BASE/api/v1/knowledge/documents?page=1&page_size=20&app_id=default&project_id=default"
```

### GET /api/v1/knowledge/documents/{doc_id}

查看文档详情和 topic 列表。

```bash
curl "$BASE/api/v1/knowledge/documents/<doc_id>"
```

### PUT /api/v1/knowledge/documents/{doc_id}

替换整个文档。

```bash
curl -X PUT "$BASE/api/v1/knowledge/documents/<doc_id>" \
  -F "file=@/absolute/path/to/new-doc.md" \
  -F "title=New Title" \
  -F "source_type=file" \
  -F "category_id=engineering"
```

### PATCH /api/v1/knowledge/documents/{doc_id}

只更新 metadata。

```bash
curl -X PATCH "$BASE/api/v1/knowledge/documents/<doc_id>" \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Updated Title",
    "category_id": "engineering"
  }'
```

### DELETE /api/v1/knowledge/documents/{doc_id}

删除文档及其 topic。

```bash
curl -X DELETE "$BASE/api/v1/knowledge/documents/<doc_id>"
```

### GET /api/v1/knowledge/topics/{topic_id}

查看单个 topic。

```bash
curl "$BASE/api/v1/knowledge/topics/<topic_id>"
```

### POST /api/v1/knowledge/search

搜索知识库 topic。

```bash
curl -X POST "$BASE/api/v1/knowledge/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "How does cascade sync Markdown to LanceDB?",
    "method": "hybrid",
    "top_k": 10,
    "include_content": true,
    "category_id": "engineering"
  }'
```

`method` 可选：

```text
keyword, vector, hybrid
```

### GET /api/v1/knowledge/categories

列出知识库分类。

```bash
curl "$BASE/api/v1/knowledge/categories"
```

## 所有接口总表

| Method | Path | 用途 |
|---|---|---|
| `GET` | `/health` | 健康检查 |
| `GET` | `/metrics` | Prometheus 指标 |
| `POST` | `/api/v1/memory/add` | 写入文本或多模态消息 |
| `POST` | `/api/v1/memory/flush` | 强制抽取 session buffer |
| `POST` | `/api/v1/memory/search` | 搜索用户或 agent 记忆 |
| `POST` | `/api/v1/memory/get` | 分页列出某类记忆 |
| `POST` | `/api/v1/ome/trigger` | 手动触发 OME 策略 |
| `POST` | `/api/v1/knowledge/documents` | 上传知识文档 |
| `GET` | `/api/v1/knowledge/documents` | 列出知识文档 |
| `GET` | `/api/v1/knowledge/documents/{doc_id}` | 获取文档详情 |
| `PUT` | `/api/v1/knowledge/documents/{doc_id}` | 替换文档 |
| `PATCH` | `/api/v1/knowledge/documents/{doc_id}` | 更新文档 metadata |
| `DELETE` | `/api/v1/knowledge/documents/{doc_id}` | 删除文档 |
| `GET` | `/api/v1/knowledge/topics/{topic_id}` | 获取 topic |
| `POST` | `/api/v1/knowledge/search` | 搜索知识库 |
| `GET` | `/api/v1/knowledge/categories` | 列出分类 |

## Swagger / OpenAPI

默认不暴露 Swagger。需要时用 DEV 模式启动：

```bash
ENV=DEV .venv/bin/everos server start --host 127.0.0.1 --port 8000 --root /home/kathy/EverOS/.everos
```

然后访问：

```text
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/openapi.json
```

