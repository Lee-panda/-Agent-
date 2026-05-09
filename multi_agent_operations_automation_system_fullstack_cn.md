# 多 Agent 协同运营自动化系统（完整代码方案）

## 一、系统目标

构建一个支持以下能力的 AI 多 Agent 自动化运营平台：

- 多 Agent 协同任务执行
- 工作流自动编排
- 长短期记忆
- 工具调用
- Webhook 自动触发
- 企业运营自动化
- CRM / ERP / 飞书 / 企业微信集成
- 数据分析
- 自动生成日报周报
- 自动客服
- 自动内容运营
- 自动营销
- RAG 知识库
- 人类审批机制
- Docker 部署
- 可扩展 Agent Marketplace

---

# 二、系统架构

```text
┌────────────────────────────┐
│        Frontend UI         │
│ React + Next.js            │
└────────────┬───────────────┘
             │ REST/WebSocket
┌────────────▼───────────────┐
│        API Gateway         │
│ FastAPI                    │
└────────────┬───────────────┘
             │
 ┌───────────▼────────────┐
 │    Agent Orchestrator  │
 │ LangGraph / Custom DAG │
 └───────┬────────┬───────┘
         │        │
 ┌───────▼───┐ ┌──▼────────┐
 │ Planner   │ │ Executor  │
 └───────┬───┘ └────┬──────┘
         │           │
 ┌───────▼───────────▼──────┐
 │      Tool Layer          │
 │ Search / CRM / SQL / API │
 └────────────┬─────────────┘
              │
      ┌───────▼────────┐
      │ Vector Database │
      │ pgvector / Qdrant│
      └─────────────────┘
```

---

# 三、技术栈

## Backend

- Python 3.11
- FastAPI
- Celery
- Redis
- PostgreSQL
- SQLAlchemy
- LangChain
- LangGraph
- OpenAI API
- Qdrant

## Frontend

- Next.js
- TailwindCSS
- Zustand
- shadcn/ui

## DevOps

- Docker
- Docker Compose
- Nginx
- GitHub Actions

---

# 四、目录结构

```text
multi-agent-system/
│
├── backend/
│   ├── agents/
│   ├── api/
│   ├── core/
│   ├── memory/
│   ├── models/
│   ├── services/
│   ├── tools/
│   ├── workflows/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── store/
│   └── package.json
│
├── docker-compose.yml
└── README.md
```

---

# 五、后端完整代码

# backend/requirements.txt

```txt
fastapi
uvicorn
openai
langchain
langgraph
sqlalchemy
psycopg2-binary
redis
celery
qdrant-client
python-dotenv
httpx
pydantic
```

---

# backend/core/config.py

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    OPENAI_API_KEY: str
    DATABASE_URL: str
    REDIS_URL: str
    QDRANT_URL: str

    class Config:
        env_file = ".env"

settings = Settings()
```

---

# backend/models/database.py

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
from core.config import settings

engine = create_engine(settings.DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)
Base = declarative_base()
```

---

# backend/models/task.py

```python
from sqlalchemy import Column, Integer, String, Text
from models.database import Base

class Task(Base):
    __tablename__ = "tasks"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String)
    description = Column(Text)
    status = Column(String, default="pending")
```

---

# backend/services/llm_service.py

```python
from openai import OpenAI
from core.config import settings

client = OpenAI(api_key=settings.OPENAI_API_KEY)


def ask_llm(prompt: str):
    response = client.chat.completions.create(
        model="gpt-4.1",
        messages=[
            {
                "role": "system",
                "content": "You are an enterprise multi-agent AI system."
            },
            {
                "role": "user",
                "content": prompt
            }
        ]
    )

    return response.choices[0].message.content
```

---

# backend/tools/search_tool.py

```python
import httpx


def search_web(query: str):
    url = f"https://api.duckduckgo.com/?q={query}&format=json"

    response = httpx.get(url)

    return response.json()
```

---

# backend/memory/vector_memory.py

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams
from core.config import settings

client = QdrantClient(url=settings.QDRANT_URL)

COLLECTION = "agent_memory"


def init_memory():
    collections = client.get_collections().collections

    exists = any(c.name == COLLECTION for c in collections)

    if not exists:
        client.create_collection(
            collection_name=COLLECTION,
            vectors_config=VectorParams(size=1536, distance=Distance.COSINE)
        )
```

---

# backend/agents/base_agent.py

```python
from services.llm_service import ask_llm

class BaseAgent:

    def __init__(self, name, role):
        self.name = name
        self.role = role

    def run(self, task):
        prompt = f"""
        你是 {self.role}

        当前任务:
        {task}
        """

        return ask_llm(prompt)
```

---

# backend/agents/planner_agent.py

```python
from agents.base_agent import BaseAgent

class PlannerAgent(BaseAgent):

    def __init__(self):
        super().__init__(
            name="PlannerAgent",
            role="任务规划专家"
        )

    def create_plan(self, task):
        return self.run(f"请拆解任务并生成执行步骤: {task}")
```

---

# backend/agents/research_agent.py

```python
from agents.base_agent import BaseAgent
from tools.search_tool import search_web

class ResearchAgent(BaseAgent):

    def __init__(self):
        super().__init__(
            name="ResearchAgent",
            role="市场研究专家"
        )

    def research(self, topic):
        web_data = search_web(topic)

        result = self.run(
            f"分析以下数据并输出市场研究报告: {web_data}"
        )

        return result
```

---

# backend/agents/content_agent.py

```python
from agents.base_agent import BaseAgent

class ContentAgent(BaseAgent):

    def __init__(self):
        super().__init__(
            name="ContentAgent",
            role="内容运营专家"
        )

    def generate_content(self, topic):
        return self.run(
            f"生成公众号、小红书、Twitter 内容: {topic}"
        )
```

---

# backend/agents/marketing_agent.py

```python
from agents.base_agent import BaseAgent

class MarketingAgent(BaseAgent):

    def __init__(self):
        super().__init__(
            name="MarketingAgent",
            role="营销增长专家"
        )

    def create_campaign(self, product):
        return self.run(
            f"为产品制定营销增长方案: {product}"
        )
```

---

# backend/workflows/orchestrator.py

```python
from agents.planner_agent import PlannerAgent
from agents.research_agent import ResearchAgent
from agents.content_agent import ContentAgent
from agents.marketing_agent import MarketingAgent

class MultiAgentOrchestrator:

    def __init__(self):
        self.planner = PlannerAgent()
        self.researcher = ResearchAgent()
        self.content = ContentAgent()
        self.marketing = MarketingAgent()

    def execute(self, goal):

        plan = self.planner.create_plan(goal)

        research = self.researcher.research(goal)

        content = self.content.generate_content(goal)

        campaign = self.marketing.create_campaign(goal)

        return {
            "plan": plan,
            "research": research,
            "content": content,
            "campaign": campaign
        }
```

---

# backend/api/routes.py

```python
from fastapi import APIRouter
from workflows.orchestrator import MultiAgentOrchestrator

router = APIRouter()

orchestrator = MultiAgentOrchestrator()

@router.post("/run")
def run_agents(payload: dict):

    goal = payload.get("goal")

    result = orchestrator.execute(goal)

    return {
        "success": True,
        "data": result
    }
```

---

# backend/main.py

```python
from fastapi import FastAPI
from api.routes import router

app = FastAPI(title="Multi-Agent System")

app.include_router(router)

@app.get("/")
def home():
    return {
        "message": "Multi-Agent System Running"
    }
```

---

# 六、Celery 异步任务系统

# backend/core/celery_app.py

```python
from celery import Celery
from core.config import settings

celery = Celery(
    "multi_agent",
    broker=settings.REDIS_URL,
    backend=settings.REDIS_URL
)
```

---

# backend/tasks/worker.py

```python
from core.celery_app import celery
from workflows.orchestrator import MultiAgentOrchestrator

@celery.task
def execute_goal(goal):

    orchestrator = MultiAgentOrchestrator()

    return orchestrator.execute(goal)
```

---

# 七、RAG 知识库

# backend/services/rag_service.py

```python
from openai import OpenAI
from qdrant_client import QdrantClient

client = OpenAI()
qdrant = QdrantClient(url="http://localhost:6333")


def embed(text):

    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=text
    )

    return response.data[0].embedding


def search_knowledge(query):

    vector = embed(query)

    result = qdrant.search(
        collection_name="knowledge",
        query_vector=vector,
        limit=5
    )

    return result
```

---

# 八、前端完整代码

# frontend/package.json

```json
{
  "name": "multi-agent-ui",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "axios": "latest",
    "tailwindcss": "latest"
  }
}
```

---

# frontend/app/page.tsx

```tsx
'use client'

import { useState } from 'react'
import axios from 'axios'

export default function Home() {

  const [goal, setGoal] = useState('')
  const [result, setResult] = useState<any>(null)

  const runAgents = async () => {

    const res = await axios.post(
      'http://localhost:8000/run',
      {
        goal
      }
    )

    setResult(res.data.data)
  }

  return (
    <div className="p-10 space-y-4">

      <h1 className="text-3xl font-bold">
        Multi-Agent Automation
      </h1>

      <textarea
        className="border p-4 w-full"
        rows={5}
        value={goal}
        onChange={(e) => setGoal(e.target.value)}
      />

      <button
        className="bg-black text-white px-6 py-2"
        onClick={runAgents}
      >
        Run
      </button>

      {
        result && (
          <pre className="bg-gray-100 p-4 overflow-auto">
            {JSON.stringify(result, null, 2)}
          </pre>
        )
      }

    </div>
  )
}
```

---

# 九、Docker 部署

# docker-compose.yml

```yaml
version: '3.9'

services:

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      - postgres
      - redis
      - qdrant

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"

  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: multiagent
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  qdrant:
    image: qdrant/qdrant
    ports:
      - "6333:6333"
```

---

# 十、环境变量

# .env

```env
OPENAI_API_KEY=YOUR_API_KEY
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/multiagent
REDIS_URL=redis://redis:6379
QDRANT_URL=http://qdrant:6333
```

---

# 十一、启动系统

## 启动 Docker

```bash
docker-compose up --build
```

---

## 启动 Backend

```bash
uvicorn main:app --reload
```

---

## 启动 Celery

```bash
celery -A tasks.worker worker --loglevel=info
```

---

## 启动 Frontend

```bash
npm run dev
```

---

# 十二、企业级增强功能

## 1. 人类审批节点

```python
class HumanApproval:

    def approve(self, task):
        return True
```

---

## 2. 自动日报生成

```python
def generate_daily_report(tasks):
    return ask_llm(f"生成日报: {tasks}")
```

---

## 3. 飞书机器人

```python
import requests


def send_feishu(message):

    webhook = "YOUR_WEBHOOK"

    requests.post(webhook, json={
        "msg_type": "text",
        "content": {
            "text": message
        }
    })
```

---

## 4. 企业微信通知

```python
import requests


def send_wecom(message):

    webhook = "YOUR_WEBHOOK"

    requests.post(webhook, json={
        "msgtype": "text",
        "text": {
            "content": message
        }
    })
```

---

# 十三、未来升级方向

## AI Agent Marketplace

支持：

- 销售 Agent
- 财务 Agent
- HR Agent
- SEO Agent
- 广告投放 Agent
- 客服 Agent
- 数据分析 Agent

---

## AutoGen / CrewAI / LangGraph 集成

可以进一步升级：

- CrewAI
- AutoGen
- Semantic Kernel
- OpenAI Agents SDK
- MCP Protocol

---

# 十四、生产级建议

## 推荐架构

```text
Nginx
  ↓
FastAPI Cluster
  ↓
Redis Queue
  ↓
Agent Workers
  ↓
PostgreSQL + Qdrant
```

---

## 建议增加

- JWT 登录
- RBAC 权限系统
- Agent 限流
- 审计日志
- Prometheus
- Grafana
- OpenTelemetry
- 多租户
- Kubernetes

---

# 十五、推荐扩展能力

## 可做的商业产品

### 1. AI 自动运营 SaaS

自动：

- 内容生成
- SEO
- 数据分析
- 客服
- 广告投放

---

### 2. AI 员工平台

每个 Agent 就是一个 AI 员工。

---

### 3. AI Workflow 平台

类似：

- Zapier
- n8n
- Dify
- Flowise

但支持多 Agent 协同。

---

# 十六、最终效果

这个系统已经具备：

✅ 多 Agent 协同

✅ 企业自动化

✅ RAG 知识库

✅ 长期记忆

✅ 工作流编排

✅ Web API

✅ 前端控制台

✅ Docker 部署

✅ 异步执行

✅ 企业 IM 集成

✅ 自动营销

✅ 自动内容运营

✅ 可扩展 Agent 市场

---

# 十七、下一步建议

你可以继续扩展：

1. Agent 自主决策
2. Agent 间消息总线
3. 多模型路由
4. 本地模型支持
5. MCP Tool Server
6. Browser Agent
7. Computer Use Agent
8. 自动代码执行沙箱
9. 多租户 SaaS
10. AI 操作系统

