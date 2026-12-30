# TS_agent — 虚拟学生智能体仿真平台与数字人教师联调工作区

本仓库汇总了 **虚拟学生智能体仿真平台（Student Gym）**、**数字人教师端 Demo（知之课堂）** 以及项目介绍文档、汇报 PPT 与实机演示视频。

> 说明：本仓库已排除所有私密与本地运行产物（`.env`、API Key、`*.db`、`.venv/`、`node_modules/`、`dist/`）。本地运行前请分别参考各子目录的 `.env.example` 创建本地 `.env`。

## 目录结构

- `student_agent_demo/`：独立虚拟学生智能体仿真平台（FastAPI `8001` + Vue 3 / TS `5174`）
  - 双层大脑与四大反失真机制（认知过载、抗讨好惯性、假懂机制、三态知识边界防火墙与 Guardrail 质检）
  - 与知之教师端 HTTP + SSE 零侵入实时双向联调、无限轮次对话与双端显式终止
  - 实时讲课画面同步与多模态视觉感知接口（自动镜像板书图 / 窗口截帧 / 推图 API / VLM 就绪）
  - 多学科内置题包（数学 / 物理 / 英语）与 AI 动态课标建包
- `Virtual_digital_human/`：知之数字人教师端 Demo（Python `8000` + Vue 3 `5173`，源自 `suqize/Virtual_digital_human`）
- `学生端项目介绍与汇报/`：完整项目介绍、当前实现介绍、高清汇报 PPT、1080P 带字幕演示视频、字幕轴及组件截图

## 快速启动（本地开发）

### 1. 知之教师端 Demo（`8000` + `5173`）
按 `Virtual_digital_human/.env.example` 配置 `Virtual_digital_human/.env` 后启动前后端。

### 2. 虚拟学生端 Student Gym（`8001` + `5174`）
```powershell
cd student_agent_demo
Copy-Item .env.example .env
# 在 .env 中填入你的 LLM_API_KEY（或留空启用离线规则仿真）
uvicorn backend.main:app --host 127.0.0.1 --port 8001 --reload
```
前端：
```powershell
cd student_agent_demo\web
pnpm install
pnpm run dev
```
