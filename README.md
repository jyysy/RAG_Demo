# RAG Demo - 智能医疗档案检索系统

<div align="center">

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.128+-green.svg)
![React](https://img.shields.io/badge/React-19-61dafb.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)

基于 RAG (检索增强生成) 技术的语义检索系统，支持医疗档案的智能分类与语义搜索。

</div>

---

## 目录

- [项目介绍](#项目介绍)
- [功能特性](#功能特性)
- [技术架构](#技术架构)
- [项目结构](#项目结构)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [配置指南](#配置指南)
- [API 文档](#api-文档)
- [前端开发](#前端开发)
- [测试](#测试)
- [部署](#部署)
- [常见问题](#常见问题)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 项目介绍

RAG Demo 是一个基于向量检索的智能医疗档案检索系统。它能够将医疗档案文档进行向量化处理，并支持语义化的相似度搜索，帮助用户快速定位所需的健康记录信息。

### 核心功能

- **文档向量化**: 将文本内容转换为高维向量，支持 OpenAI 和 DashScope Embedding API
- **语义检索**: 基于向量相似度，快速找到与查询最相关的文档片段
- **智能分类**: 自动识别血压、血糖、血脂、心率、体重、体温等健康指标类别
- **双存储后端**: 支持本地 FAISS 向量库和阿里云 OSS Vector Bucket 云端存储
- **可视化界面**: 医疗风格的深色主题 UI，配有光柱和粒子特效

### 适用场景

- 医院电子病历检索
- 健康档案管理系统
- 医学研究资料查询
- 保险理赔资料审核

---

## 功能特性

| 功能 | 描述 |
|------|------|
| **语义检索** | 基于向量的相似度搜索，快速定位相关内容 |
| **智能分类** | 自动识别血压、血糖、血脂、心率、体重、体温等健康指标 |
| **双存储后端** | 支持本地 FAISS 和阿里云 OSS Vector Bucket |
| **双 Embedding** | 支持 OpenAI 和 DashScope API 两种向量模型 |
| **医疗风格 UI** | 深色主题、动画效果、光柱特效，提升用户体验 |
| **文件上传** | 支持拖拽上传 .txt 和 .json 格式的医疗记录 |
| **响应式设计** | 适配桌面端和移动端设备 |

---

## 技术架构

### 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         前端 (React + TypeScript)                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  App.tsx (主应用)                                         │  │
│  │  ├── 智能档案检索页签                                     │  │
│  │  ├── 上传医疗记录页签                                     │  │
│  │  └── Three.js 特效 (光柱 + 粒子)                          │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│                    Vite Proxy (/api -> :8000)                   │
└──────────────────────────────┼───────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────┐
│                    后端 (FastAPI)                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  API Routes                                              │  │
│  │  ├── GET  /health        → 健康检查                      │  │
│  │  ├── POST /upload        → 文件路径上传                  │  │
│  │  ├── POST /upload-file   → 文件流上传                    │  │
│  │  └── POST /query         → 语义检索                      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│              ┌───────────────┼───────────────┐                  │
│              ▼               ▼               ▼                  │
│        ┌──────────┐   ┌──────────────┐  ┌──────────────┐       │
│        │ Embedding │   │ Text Process │  │ Vector Store │       │
│        │ Module    │   │ Module       │  │ Module       │       │
│        └──────────┘   └──────────────┘  └──────────────┘       │
│              │               │               │                  │
│              ▼               ▼               ▼                  │
│        ┌──────────┐   ┌──────────┐   ┌──────────────┐          │
│        │ OpenAI   │   │ Chunking │   │ FAISS / OSS  │          │
│        │DashScope │   │ Parsing  │   │ Vector Index │          │
│        └──────────┘   └──────────┘   └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### 技术栈

#### 后端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| **Python** | 3.9+ | 编程语言 |
| **FastAPI** | 0.128+ | Web 框架 |
| **FAISS** | 1.7.4+ | 向量相似度搜索 |
| **OpenAI SDK** | 1.52.0+ | Embedding 模型调用 |
| **阿里云 OSS SDK** | latest | 云端向量存储 |
| **python-dotenv** | 1.0.0+ | 环境变量管理 |
| **uvicorn** | 0.40+ | ASGI 服务器 |
| **pytest** | 9.0+ | 测试框架 |

#### 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| **React** | 19.2.0 | UI 框架 |
| **TypeScript** | 5.9 | 类型安全 |
| **Vite** | 7.2 | 构建工具 |
| **Tailwind CSS** | 3.4 | 样式框架 |
| **Three.js** | 0.182 | 3D 图形 |
| **Framer Motion** | 12.23 | 动画库 |
| **Axios** | 1.13 | HTTP 客户端 |
| **Lucide React** | 0.562 | 图标库 |

---

## 项目结构

```
RAG_Demo(前端+后端)/
├── RAG Demo/                           # 项目主目录
│   ├── RAG Demo/                       # 后端项目 (Python)
│   │   ├── app.py                      # FastAPI 应用入口
│   │   ├── requirements.txt            # Python 依赖列表
│   │   ├── conftest.py                 # pytest 配置文件
│   │   ├── test.txt                    # 测试数据文件
│   │   ├── core/                       # 核心模块
│   │   │   ├── __init__.py
│   │   │   ├── config.py               # 配置加载模块
│   │   │   ├── embedding.py            # 向量化模块
│   │   │   ├── text_processing.py      # 文本处理模块
│   │   │   ├── vector_store_local.py   # FAISS 向量存储
│   │   │   └── api/
│   │   │       ├── __init__.py
│   │   │       └── router.py           # API 路由定义
│   │   ├── tests/                      # 测试用例
│   │   │   ├── test_app.py             # 主测试文件 (1000+ 行)
│   │   │   └── test_integration.py     # 集成测试
│   │   └── frontend/                   # 前端项目 (React)
│   │       ├── package.json            # Node 依赖配置
│   │       ├── vite.config.ts          # Vite 配置文件
│   │       ├── tailwind.config.js      # Tailwind 配置
│   │       ├── tsconfig.json           # TypeScript 配置
│   │       ├── index.html              # HTML 入口
│   │       ├── postcss.config.js       # PostCSS 配置
│   │       └── src/                    # 源代码
│   │           ├── main.tsx            # 应用入口
│   │           ├── App.tsx             # 主应用组件
│   │           ├── App.css             # 主样式文件
│   │           ├── index.css           # 全局样式
│   │           ├── assets/             # 静态资源
│   │           ├── components/         # React 组件
│   │           │   ├── LightPillar.tsx      # 光柱特效
│   │           │   ├── LightPillar.css
│   │           │   └── ParticleBackground.tsx # 粒子背景
│   │           └── services/           # 服务层
│   │               └── api.ts          # API 调用封装
│   └── data/                           # 数据目录
│       └── faiss.index                 # FAISS 索引文件
└── logs/                               # 日志目录
    └── (日志文件)
```

---

## 环境要求

| 环境 | 版本要求 | 说明 |
|------|----------|------|
| **Python** | 3.9 或更高 | 建议使用 Python 3.10 或 3.11 |
| **Node.js** | 18 或更高 | 建议使用 LTS 版本 |
| **pip** | latest | Python 包管理器 |
| **npm** | 9 或 latest | Node 包管理器 (或使用 yarn/pnpm) |
| **操作系统** | Windows 10+/Linux/macOS | 跨平台支持 |

### 磁盘空间要求

- 最小: 500 MB (仅代码)
- 推荐: 2 GB+ (包含依赖和向量索引)

---

## 快速开始

### 方式一：完整安装 (推荐)

#### 1. 克隆项目

```bash
# 克隆仓库
git clone <repository-url>

# 进入项目目录
cd "RAG Demo(前端+后端)"
```

#### 2. 后端配置

```bash
# 进入后端目录
cd RAG Demo/RAG Demo

# 创建 Python 虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 安装 Python 依赖
pip install -r requirements.txt

# 创建 .env 配置文件
copy .env.example .env  # Windows
# 或
cp .env.example .env    # Linux/macOS
```

#### 3. 配置环境变量

编辑 `.env` 文件，根据您的需求配置以下选项：

**使用本地 FAISS (默认)**

```env
# Embedding 配置
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=your_openai_api_key_here
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIM=1536

# 向量存储配置 (本地 FAISS)
VECTOR_STORE_BACKEND=faiss
VECTOR_STORE_INDEX_PATH=data/faiss.index

# 应用配置
CHUNK_SIZE=500
CHUNK_OVERLAP=50
TOP_K=5
```

**使用阿里云 OSS**

```env
# Embedding 配置
EMBEDDING_PROVIDER=dashscope
DASHSCOPE_API_KEY=your_dashscope_api_key_here
EMBEDDING_MODEL=text-embedding-v3存储配置 (阿里

# 向量云 OSS)
VECTOR_STORE_BACKEND=oss
OSS_ACCESS_KEY_ID=your_oss_access_key_id
OSS_ACCESS_KEY_SECRET=your_oss_access_key_secret
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
OSS_BUCKET_NAME=your_bucket_name
OSS_REGION=cn-hangzhou
ALIBABA_CLOUD_ACCOUNT_ID=your_account_id
```

#### 4. 启动后端服务

```bash
# 在虚拟环境中启动
python app.py
```

后端服务将在 `http://localhost:8000` 启动。

#### 5. 启动前端开发服务器

```bash
# 新开一个终端窗口
cd RAG Demo/RAG Demo/frontend

# 安装前端依赖
npm install

# 启动开发服务器
npm run dev
```

前端服务将在 `http://localhost:5173` 启动。

#### 6. 访问应用

打开浏览器访问 http://localhost:5173，即可使用 RAG Demo 系统。

---

### 方式二：仅后端运行

如果您只需要测试 API 功能：

```bash
# 同样在 RAG Demo/RAG Demo 目录下
python app.py

# 使用 curl 测试
curl http://localhost:8000/health
```

---

### 方式三：Docker 部署 (即将支持)

```bash
# 敬请期待
```

---

## 配置指南

### 环境变量详解

#### Embedding 配置

| 环境变量 | 默认值 | 是否必填 | 说明 |
|----------|--------|----------|------|
| `EMBEDDING_PROVIDER` | `openai` | 是 | Embedding 提供商，可选值: `openai`, `dashscope` |
| `OPENAI_API_KEY` | - | 条件必填 | OpenAI API Key (使用 OpenAI 时必填) |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | 否 | OpenAI API 基础 URL |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | 否 | Embedding 模型名称 |
| `EMBEDDING_DIM` | `1536` | 否 | 向量维度，需与模型匹配 |
| `DASHSCOPE_API_KEY` | - | 条件必填 | DashScope API Key (使用 DashScope 时必填) |

#### 向量存储配置

| 环境变量 | 默认值 | 是否必填 | 说明 |
|----------|--------|----------|------|
| `VECTOR_STORE_BACKEND` | `faiss` | 是 | 存储后端，可选值: `faiss`, `oss` |
| `VECTOR_STORE_INDEX_PATH` | `data/faiss.index` | 条件必填 | FAISS 索引文件路径 (使用 FAISS 时) |

#### 阿里云 OSS 配置

| 环境变量 | 默认值 | 是否必填 | 说明 |
|----------|--------|----------|------|
| `OSS_ACCESS_KEY_ID` | - | 条件必填 | 阿里云 Access Key ID (使用 OSS 时必填) |
| `OSS_ACCESS_KEY_SECRET` | - | 条件必填 | 阿里云 Access Key Secret (使用 OSS 时必填) |
| `OSS_ENDPOINT` | `oss-cn-hangzhou.aliyuncs.com` | 否 | OSS 服务端点 |
| `OSS_BUCKET_NAME` | `my-rag-bucket` | 否 | OSS Bucket 名称 |
| `OSS_REGION` | `cn-hangzhou` | 否 | 阿里云区域 |
| `ALIBABA_CLOUD_ACCOUNT_ID` | - | 条件必填 | 阿里云 Account ID (使用 OSS 时必填) |

#### 应用配置

| 环境变量 | 默认值 | 是否必填 | 说明 |
|----------|--------|----------|------|
| `CHUNK_SIZE` | `500` | 否 | 文本分块大小 (字符数) |
| `CHUNK_OVERLAP` | `50` | 否 | 分块重叠大小 (字符数) |
| `TOP_K` | `5` | 否 | 返回结果数量 |
| `INDEX_NAME` | `rag-index` | 否 | 索引名称 |

### 配置示例文件

```env
# ============ Embedding 配置 ============
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=sk-your-openai-api-key
OPENAI_BASE_URL=https://api.openai.com/v1
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIM=1536

# ============ 向量存储配置 ============
VECTOR_STORE_BACKEND=faiss
VECTOR_STORE_INDEX_PATH=data/faiss.index

# ============ 应用配置 ============
CHUNK_SIZE=500
CHUNK_OVERLAP=50
TOP_K=5
INDEX_NAME=rag-index
```

### 注意事项

1. **API Key 安全**: 不要将包含真实 API Key 的 `.env` 文件提交到版本控制系统
2. **维度匹配**: `EMBEDDING_DIM` 必须与使用的 Embedding 模型维度一致
3. **重叠设置**: `CHUNK_OVERLAP` 必须小于 `CHUNK_SIZE`
4. **路径设置**: 确保 `VECTOR_STORE_INDEX_PATH` 指定的目录存在

---

## API 文档

### Base URL

```
http://localhost:8000
```

### 接口列表

#### 1. 健康检查

检查服务是否正常运行。

- **URL**: `/health`
- **Method**: `GET`
- **Response**: `200 OK`

**请求示例:**

```bash
curl http://localhost:8000/health
```

**响应示例:**

```json
{
  "status": "healthy",
  "message": "RAG Demo API is running"
}
```

---

#### 2. 上传文件路径

上传服务器本地文件路径，进行向量化存储。

- **URL**: `/upload`
- **Method**: `POST`
- **Content-Type**: `application/json`

**请求参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `file_path` | string | 是 | 服务器上的文件路径 |
| `metadata` | object | 否 | 文件元数据 |

**请求示例:**

```bash
curl -X POST http://localhost:8000/upload \
  -H "Content-Type: application/json" \
  -d '{"file_path": "test.txt"}'
```

**响应示例:**

```json
{
  "filename": "test.txt",
  "chunks": 10,
  "message": "File uploaded and indexed successfully"
}
```

---

#### 3. 上传文件流

通过文件流方式上传文件。

- **URL**: `/upload-file`
- **Method**: `POST`
- **Content-Type**: `multipart/form-data`

**请求参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `file` | File | 是 | 要上传的文件 |

**请求示例:**

```bash
curl -X POST http://localhost:8000/upload-file \
  -F "file=@/path/to/your/file.txt"
```

**响应示例:**

```json
{
  "filename": "file.txt",
  "chunks": 15,
  "message": "File uploaded and indexed successfully"
}
```

---

#### 4. 语义检索查询

基于语义进行向量相似度搜索。

- **URL**: `/query`
- **Method**: `POST`
- **Content-Type**: `application/json`

**请求参数:**

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `query` | string | 是 | - | 查询文本 |
| `top_k` | integer | 否 | 5 | 返回结果数量 |

**请求示例:**

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "最近三个月的血糖变化趋势", "top_k": 5}'
```

**响应示例:**

```json
{
  "query": "最近三个月的血糖变化趋势",
  "top_k": 5,
  "category": "血糖",
  "results": [
    {
      "score": 0.8923,
      "text": "2024年1月15日 空腹血糖 6.2mmol/L",
      "metadata": {
        "source": "test.txt",
        "chunk_id": 0,
        "category": "血糖"
      }
    },
    {
      "score": 0.8671,
      "text": "2024年2月20日 餐后血糖 7.8mmol/L",
      "metadata": {
        "source": "test.txt",
        "chunk_id": 3,
        "category": "血糖"
      }
    }
  ]
}
```

---

### 错误响应

所有接口的错误响应格式如下:

```json
{
  "detail": "错误描述信息"
}
```

**常见错误码:**

| HTTP 状态码 | 说明 |
|-------------|------|
| 400 | 请求参数错误 |
| 401 | 未授权，API Key 无效 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |
| 503 | 服务不可用 (如向量存储未初始化) |

---

## 前端开发

### 开发环境

```bash
# 进入前端目录
cd frontend

# 安装依赖
npm install

# 启动开发服务器 (热重载)
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview

# 代码检查
npm run lint
```

### 前端配置

#### Vite 配置

前端通过 Vite 配置了 API 代理，将 `/api` 请求转发到后端:

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

#### Tailwind 配置

系统使用医疗风格的配色方案:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#60A5FA',   // 天蓝色
        secondary: '#2DD4BF', // 青色
        background: '#0F172A', // 深蓝黑
        surface: '#1E293B',   // 表面色
      },
    },
  },
};
```

### 主要组件

| 组件 | 文件 | 功能 |
|------|------|------|
| **App.tsx** | `src/App.tsx` | 主应用，包含两个主要页签 |
| **LightPillar** | `src/components/LightPillar.tsx` | Three.js 医疗风格光柱特效 |
| **ParticleBackground** | `src/components/ParticleBackground.tsx` | 粒子背景动画 |
| **API 服务** | `src/services/api.ts` | Axios API 封装 |

---

## 测试

### 运行后端测试

```bash
# 进入后端目录
cd RAG Demo/RAG Demo

# 激活虚拟环境
venv\Scripts\activate  # Windows
# 或
source venv/bin/activate  # Linux/macOS

# 运行所有测试
pytest tests/ -v

# 运行特定测试文件
pytest tests/test_app.py -v

# 运行特定测试用例
pytest tests/test_app.py::test_health_check -v

# 生成测试覆盖率报告
pytest tests/ --cov=.
```

### 测试覆盖

项目包含全面的测试用例:

- **配置测试**: 环境变量加载和校验
- **文本处理测试**: 文件解析和分块功能
- **API 测试**: 所有接口的单元测试
- **集成测试**: 端到端功能测试

---

## 部署

### 生产环境部署

#### 1. 构建前端

```bash
cd frontend
npm run build
```

构建产物位于 `dist/` 目录。

#### 2. 配置生产环境

创建 `.env.production` 文件:

```env
# 使用生产环境 API
OPENAI_API_KEY=your_production_api_key
VECTOR_STORE_BACKEND=oss
# ... 其他生产配置
```

#### 3. 使用 Gunicorn 部署后端

```bash
pip install gunicorn
gunicorn -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000 app:app
```

#### 4. Nginx 配置示例

```nginx
server {
    listen 80;
    server_name your_domain.com;

    # 前端静态文件
    location / {
        root /path/to/frontend/dist;
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api/ {
        proxy_pass http://localhost:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Docker 部署 (即将支持)

```dockerfile
# 敬请期待
```

---

## 常见问题

### Q1: 启动时提示缺少环境变量

**问题**: 启动后端时提示 `ValueError: 缺少必填环境变量`

**解决方案**:
1. 确保已创建 `.env` 文件
2. 检查 `.env` 文件中的 API Key 是否正确
3. 确认使用的存储后端所需的配置已填写完整

```bash
# 检查环境变量是否加载
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('OPENAI_API_KEY'))"
```

---

### Q2: FAISS 索引文件不存在

**问题**: `faiss.index` 文件不存在或损坏

**解决方案**:
首次运行时会自动创建空的 FAISS 索引文件。如果需要重新初始化:

```bash
# 删除旧索引
rm -rf data/faiss.index

# 重新启动服务
python app.py
```

---

### Q3: API Key 无效或限额不足

**问题**: 调用 Embedding API 时返回 401 或 429 错误

**解决方案**:
1. 确认 API Key 正确且未过期
2. 检查 API 调用配额是否用尽
3. 确认网络连接正常

---

### Q4: 跨域 (CORS) 问题

**问题**: 前端请求被浏览器阻止

**解决方案**:
前端已配置 Vite 代理，无需额外配置 CORS。如有特殊需求，可在 `app.py` 中添加 CORS 中间件:

```python
from fastapi.middleware.cors import add_cors

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

### Q5: 向量搜索结果为空

**问题**: 查询返回的结果为空或很少

**解决方案**:
1. 确认已上传文件并成功建立索引
2. 尝试增加 `TOP_K` 值获取更多结果
3. 检查查询文本是否与索引内容相关

---

### Q6: 内存占用过高

**问题**: FAISS 索引占用大量内存

**解决方案**:
1. 减小 `CHUNK_SIZE` 减少单个块的大小
2. 使用 `faiss` 的索引压缩功能
3. 考虑使用阿里云 OSS 作为存储后端

---

### Q7: Windows 下虚拟环境激活失败

**问题**: `venv\Scripts\activate` 报错

**解决方案**:
```powershell
# 使用 PowerShell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\venv\Scripts\Activate.ps1
```

---

## 贡献指南

欢迎贡献代码！请遵循以下步骤:

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

---

## 更新日志

### v1.0.0 (2024)

- 初始版本发布
- 支持本地 FAISS 和阿里云 OSS 两种存储后端
- 支持 OpenAI 和 DashScope 两种 Embedding
- 完整的 API 接口和测试用例
- 医疗风格 UI 界面

---

## 许可证

本项目采用 MIT 许可证开源。

---

## 联系方式

- 项目维护者: [Your Name]
- 邮箱: [your.email@example.com]
- Issues: [GitHub Issues](https://github.com/your-repo/issues)

---

<div align="center">

**感谢使用 RAG Demo!**

Made with care for healthcare applications.

</div>
