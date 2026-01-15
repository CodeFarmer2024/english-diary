
# English Diary

## 本地开发

本文档介绍如何在本地启动和开发《English Diary》个人英语日记项目。

### 快速启动

项目提供了便捷的启动脚本：

**Linux/macOS:**
```bash
./start_docs.sh
```

**Windows:**
双击运行 `start_docs.bat`

启动后，英语日记将可以通过 `http://localhost:3000/` 访问。

如需更多信息，请查看 [LOCAL_DEVELOPMENT.md](LOCAL_DEVELOPMENT.md)。

## 部署到 GitHub Pages

本项目支持将英语日记部署到 GitHub Pages。

### 部署步骤

1. 构建项目：
```bash
cd documentation
npm run build
```

2. 部署到 GitHub Pages：
```bash
# 使用用户名部署
GIT_USER=<username> npm run deploy

# 或使用 SSH 方式
USE_SSH=true npm run deploy

# 或使用 GitHub Token
GITHUB_TOKEN=<token> npm run deploy
```

对于此项目，部署命令为：
```bash
GIT_USER=kingson4wu npm run deploy
```

部署后，英语日记将在 `https://kingson4wu.github.io/english-diary/` 可访问。

*A personal journal for daily English writing practice*

## Overview

This diary is written for **personal English learning** to improve writing skills through daily practice.

It focuses on helping users maintain a consistent habit of writing in English, tracking their progress, and building confidence in expressing thoughts and ideas in English.

No prior advanced English skills are required, just a commitment to practice regularly.

---

## Target Audience

This diary is intended for:

* English learners wanting to improve their writing skills
* Students practicing daily English composition
* Professionals developing English communication abilities
* Anyone interested in maintaining a personal English journal

---

## What This Diary Offers

* A structured platform for daily English writing practice
* Personal reflection space to express thoughts and experiences
* Progress tracking through dated entries
* Vocabulary and grammar improvement through consistent practice
* Confidence building in English expression

The emphasis is on **consistent practice and personal growth**, not perfection.

---

## Benefits of Daily English Writing

* Enhanced vocabulary retention
* Improved sentence structure and grammar
* Better fluency in expressing ideas
* Increased confidence in English communication
* Personal reflection and mindfulness benefits

Regular practice leads to gradual but significant improvement in English proficiency.

---

## Structure

The diary is organized by dates and topics:

1. Daily entries with timestamps
2. Themed sections for different topics
3. Vocabulary highlights from each entry
4. Personal reflections and learning points

Each entry builds writing skills progressively, using everyday experiences and observations as prompts.

---

## Status

This project is a **personal learning tool**.

Content consists of your own daily entries and reflections.

Consistent practice is encouraged for best results.

---

## Learning Philosophy

> Consistency beats perfection in language learning.

This diary encourages regular practice the way athletes approach training:
with dedication, patience, and focus on gradual improvement.


---


