# 🚀 Caption Writer Bot

> A lightweight, low-latency bot built to handle rapid, on-demand copywriting and visual abstraction directly inside chat interfaces.

<p align="center">
  <img src="assets/hero-screenshot.png" alt="Project Screenshot/GIF" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-FF6C37?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google-gemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" />
</p>

---

## 📋 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Impact & Results](#impact--results)
- [Technical Decisions](#technical-decisions)

## 🔍 Overview
**The Problem:** Quickly generating high-engagement, vibe-centric captions for ad-hoc posts requires breaking workflow to brainstorm or prompt standard AI tools.

**The Solution:** A dedicated Telegram bot that takes image attachments and instantly returns single, concise, high-engagement captions using advanced abstract visual prompting.

**My Approach (Vibe Coding):** This project was built entirely through AI-assisted development (vibe coding), architecting the logic and generating the code through precise natural language prompting without writing code manually.

## ✨ Key Features
- **Instant Interface Flow:** The bot monitors chat for image attachments, immediately downloading target files via an HTTP request loop into a localized cloud directory.
- **Abstract Visual Prompting:** Utilizes Gemini 2.5 Flash to bypass literal object descriptions, instead capturing the visual mood and abstract concept to deliver trend-aware, emoji-rich captions.
- **Low-Latency Execution:** Built strictly for speed, ensuring sub-second response times for rapid social media deployment.

## 🏗️ Architecture / Workflow

```mermaid
graph TD
    A[Telegram Image Attachment] --> B(Download to Cloud Directory)
    B --> C{Gemini 2.5 Flash Node}
    C -->|Abstract Visual Matrix Prompt| D(Extract Mood & Tone)
    D --> E[Clean String Output]
    E --> F[Instant Telegram Response]
```

## 📸 Screenshots

| Image Upload | Bot Response |
|----------------|----------------|
| <img src="assets/screenshot1.png" width="400"> | <img src="assets/screenshot2.png" width="400"> |

## 📊 Impact & Results
- 📈 Provided immediate, high-quality copywriting assets on the go without heavy app interfaces.
- ⚙️ Redefined image-to-text outputs from boring literal descriptions to highly engaging social narratives.

## 🧠 Technical Decisions & Challenges
*   **Abstract Prompt Matrix:** Standard multimodal models inherently list objects (e.g., "A dog sitting on grass"). Solving this required strict negative prompting guardrails barring descriptive writing, forcing the model to focus purely on the "vibe" and tone.

---

> ⚠️ **Note:** This repository is a Project Showcase. As this involves proprietary systems and active automation pipelines, the source code is kept private. This README serves as a technical case study of the architecture and implementation.
