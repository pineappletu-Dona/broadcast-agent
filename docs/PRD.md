# broadcast-agent PRD（产品需求文档）

## 1. 产品概述

### 1.1 产品名称
broadcast-agent（口播智能体）

### 1.2 一句话描述
输入商品或爆款视频链接，5 分钟内自动生成可发布的 AI 口播带货视频。

### 1.3 目标用户
- 短视频带货个体户（1-3 人小团队）
- 电商运营人员
- MCN 机构内容生产部门

### 1.4 用户痛点
1. 写口播文案耗时，不懂爆款结构
2. 真人出镜成本高（时间、形象、表现力）
3. 视频剪辑繁琐（字幕、BGM、封面）
4. 多平台发布重复劳动

---

## 2. 核心功能

### 2.1 功能清单

| 优先级 | 功能 | 描述 | 阶段 |
|--------|------|------|------|
| P0 | 文案提取 | 输入抖音/快手视频链接，AI 提取口播文案 | MVP |
| P0 | 文案改写 | 基于爆款结构改写为原创带货文案 | MVP |
| P0 | 语音克隆 | 上传 3-10 秒音频，克隆音色生成语音 | MVP |
| P0 | 数字人视频 | 选择数字人形象 + 语音 → 生成对口型视频 | MVP |
| P0 | 视频合成 | 加字幕、BGM、封面、标题 → 输出成品 MP4 | MVP |
| P1 | 批量生成 | 一次生成 N 条差异化视频（换文案/换音色/换形象） | Web |
| P1 | 任务队列 | 异步排队生成，支持进度查看 | Web |
| P1 | 素材库 | 管理文案、音色、形象、BGM、封面模板 | Web |
| P2 | 自动发布 | 接入抖音/快手/视频号/小红书 API 或 RPA | 平台化 |
| P2 | 数据看板 | 播放量、点赞、转化、ROI 统计 | 平台化 |
| P3 | 会员体系 | 按视频数/月/年计费 | 商业化 |

### 2.2 用户旅程

```
[发现爆款] → [复制链接] → [粘贴到系统] → [AI 提取文案] → [AI 改写文案]
  → [上传/选择音色] → [选择数字人形象] → [一键生成] → [等待 2-5 分钟]
  → [预览视频] → [下载 / 发布到平台]
```

---

## 3. 技术方案

### 3.1 技术栈

| 层 | 技术 | 版本/备注 |
|----|------|-----------|
| 前端 | HTML + Vanilla JS | 先跑通，再考虑 Vue3 |
| 后端 | Node.js + Express v5 | 与 tmall-scraper 一致 |
| 数据库 | MariaDB | 任务、素材、用户 |
| 缓存/队列 | Redis + BullMQ | 异步视频生成 |
| 语音合成 | CosyVoice / GPT-SoVITS | 本地或 API |
| 数字人 | HeyGem | 本地 GPU 优先 |
| 视频处理 | FFmpeg | 字幕、BGM、合成 |
| AI 文案 | Qwen Plus / DeepSeek-V3 | API 调用 |
| 部署 | PM2 + Nginx | 阿里云 |

### 3.2 数据模型

```sql
-- 任务表
CREATE TABLE tasks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  status ENUM('pending','processing','review','done','failed'),
  source_url VARCHAR(500),        -- 原始视频链接
  extracted_text TEXT,            -- 提取的文案
  rewritten_text TEXT,              -- 改写后的文案
  voice_id INT,                   -- 音色 ID
  avatar_id INT,                  -- 形象 ID
  output_path VARCHAR(500),       -- 输出视频路径
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP NULL
);

-- 素材表
CREATE TABLE assets (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  type ENUM('voice','avatar','bgm','cover'),
  name VARCHAR(200),
  path VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 4. 竞品分析

| 竞品 | 价格 | 特点 | 劣势 |
|------|------|------|------|
| 截图中的产品 | ¥899 | 卖源码，月销 7000+ | 售后无保障，源码质量参差不齐 |
| KrLongAI | ¥799 | 成品软件，开箱即用 | 无法二次开发，依赖卖家 |
| super_agent_v2 | 免费 | 开源，社区活跃 | 需自行部署，门槛高 |
| LuoGen-agent | 免费 | 全流程覆盖 | GPL-3.0，商用需注意 |
| 剪映数字人 | 免费/付费 | 大厂产品，稳定 | 无法批量，自定义弱 |
| 腾讯智影 | 按量计费 | 云端，无需 GPU | 成本高，数据隐私 |

---

## 5. 里程碑

| 里程碑 | 时间 | 交付物 |
|--------|------|--------|
| MVP 脚本 | 第 1-2 周 | `pipeline_v1.py`：输入 → 输出成品视频 |
| Web 原型 | 第 3-4 周 | 可提交任务、查看进度、下载视频 |
| 内测版 | 第 5-6 周 | 3-5 个种子用户内测 |
| 公测版 | 第 7-8 周 | 上线，开放注册 |
| 商业化 | 第 9-12 周 | 付费套餐、推广投放 |

---

## 6. 资源需求

| 资源 | 需求 | 预估成本 |
|------|------|----------|
| GPU 服务器 | 显存 12GB+，跑 HeyGem + CosyVoice | ¥500-1000/月 |
| AI API | Qwen Plus / DeepSeek | ¥0.01-0.1/千 token |
| 域名 + SSL | 1 个 | ¥100/年 |
| 云存储 | 视频文件存储 | ¥50-200/月 |

---

_版本：v1.0 | 日期：2026-07-20_
