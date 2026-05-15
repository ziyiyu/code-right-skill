---
name: code-right
title: "Code-Right: Auto-generate Software Copyright Materials"
description: >-
  一键生成软件著作权申报材料（Word 文档+截图+ZIP）。只需提供系统名称和
  接收邮箱，自动完成功能描述撰写、浏览器截图、格式合规的文档排版、打包发
  送。纯 AI 搞不定的排版和截图，由工具链自动完成。
tags: [软著, 软件著作权, 知识产权, 申报材料, 材料生成, 自动生成, 软著申请, 著作权登记, IP申请]
author: gambo
version: 1.0.0
metadata:
  hermes:
    tags: [软著, 软件著作权, 知识产权, 申报材料, 材料生成, 自动生成, 软著申请, 著作权登记]
    related_skills: []
---

# Code-Right: 软著申报材料自动生成

## 什么时候用

用户需要生成软件著作权（软著）申报材料。只需要系统名称+邮箱，完整申报材料（Word文档+截图）自动生成并打包发到邮箱。

**触发关键词**: "软著", "软件著作权", "copyright registration", "generate materials", "申报材料"

## 区别于纯 AI 方案

| | 纯 AI（直接问 LLM） | Code-Right |
|--|-------------------|------------|
| 文档格式 | ❌ LLM 生成的 Word 格式不可控 | ✅ docxtpl 模板引擎，精确控制 |
| 截图 | ❌ 无法生成真实截图 | ✅ Playwright 真实浏览器截图 |
| 材料完整性 | ❌ 容易遗漏章节 | ✅ 固定工作流，每步校验 |
| 批量处理 | ❌ 一次只能做一份 | ✅ 可并行创建多个任务 |

## 怎么用

### 通过 Hermes 聊天

加载 skill 后说：

```
帮我给"物流管理系统"生成软著材料，发到 admin@example.com
```

### 通过脚本

```bash
cd ~/.hermes/skills/seo/code-right/scripts/
python create_task.py \
  --system-name "项目名称" \
  --notify-email "your@email.com"
```

## API 参考

**Endpoint:** `POST /api/tasks/`
**Base URL:** https://softcraft.cloud

**请求：**
```json
{
  "systemName": "物流管理系统",
  "notifyEmail": "user@example.com"
}
```

**响应：**
```json
{
  "taskId": 42,
  "status": "pending"
}
```

## 任务生命周期

1. 创建任务 → `pending`
2. Agent 调度 → `running`
3. 执行工作流（系统概览 → 模块拆分 → 截图 → 文档渲染 → 打包邮件）
4. 完成 → `success` → 邮件通知下载
5. 失败 → `failed` → 可重试

## 验证

创建任务后等待 3-5 分钟，检查邮箱里的下载链接。
