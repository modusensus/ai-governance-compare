---
title: 人工智能法案第 50 条：透明度义务
jurisdiction: EU
authority: 欧洲议会与欧盟理事会
published: 2024-06-13
effective: 2024-08-01
applies: 2026-08-02
status: in-force
source: https://eur-lex.europa.eu/eli/reg/2024/1689/oj https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng
evidence: A
retrieved: 2026-10-11
verified: 2026-10-11
---

# 人工智能法案第 50 条：透明度义务

中文 · [English](ai-act-transparency.md)

> Regulation (EU) 2024/1689（AI Act）第 50 条，**2026-08-02 起适用**。欧盟版的「AI 内容要标出来、跟 AI 说话要让你知道」。

## 一句话是什么

欧盟 AI Act 里专门管「标识与告知」的一条：满足特定情形时，AI 系统的提供者和部署者必须让用户知道「你在跟 AI 打交道」或「这段内容是 AI 生成的」。

## 管谁、管什么

- 义务主体：**提供者（provider）** 与 **部署者（deployer）**。
- 覆盖四类情形：
  1. **与 AI 直接交互**（如聊天机器人）——必须告知用户对象是 AI；
  2. **合成内容**——AI 生成的音频、图像、视频、文本需带**机器可读标记**（machine-readable marking）；
  3. **深度伪造（deep fake）**——必须披露内容系人工生成或篡改；
  4. **情感识别 / 生物特征分类系统**——须向受影响者告知。

## 时间线

| 时间 | 事件 |
|---|---|
| 2024-06-13 | 法规公布（Regulation (EU) 2024/1689） |
| 2026-07-20 | 欧委会发布第 50 条解释性指南 |
| 2026-08-02 | 第 50 条透明度义务开始适用 |
| **2026-12-02** | **已到期**——宽限期结束：2026-08-02 之前已投放市场的生成式系统，此后必须完成第 50(2) 条的机器可读标记（该宽限期由「AI 综合修正案」引入） |

## 罚则

违反第 50 条义务适用 AI Act **第 99 条第 4 款**：最高 **1500 万欧元或上一财年全球年营业额 3%**（取高者）。

## 2026 年修正

AI Act 已由 **Regulation (EU) 2026/1744**（Digital Omnibus on AI，即「AI 综合修正案」）修正，自 2026-07-27 起生效。第 50 条本身仍自 2026-08-02 起适用；本次修正改的是上表中机器可读标记的宽限期。详见 [`ai-act.md`](ai-act.md)。

## 与中国的对照

- 中国对应的是《人工智能生成合成内容标识办法》＋强制性国标 GB 45438—2025，走「**显式标识 + 隐式标识**」双轨。
- 逐维度对照见 [`../compare/01-ai-labeling.md`](../compare/01-ai-labeling.md)。

## 待核实 / TODO

- [x] 补 EUR-Lex 上第 50 条与第 99 条的原文链接 — https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- [x] 核实 2026-12-02 过渡截止的准确表述与适用范围 — 已核实：由 Regulation (EU) 2026/1744 引入，针对 2026-08-02 前已投放市场的系统
- [x] 补欧委会解释性指南的官方链接与要点摘要 — https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-transparency-obligations
- [x] 核实罚则适用档位与百分比 — 第 99 条第 4 款：1500 万欧元或全球年营业额 3%

## 原文引证

- `Providers shall ensure that AI systems intended to interact directly with natural persons are designed and developed in such a way that the natural persons concerned are informed that they are interacting with an AI system` — 第 50(1) 条——与自然人互动须告知 (snapshot: `snapshots/eu/ai-act.txt`)
- `Providers of AI systems, including general-purpose AI systems, generating synthetic audio, image, video or text content, shall ensure that the outputs of the AI system are marked in a machine-readable format and detectable as artificially generated or manipulated.` — 第 50(2) 条——合成内容须带机器可读标记 (snapshot: `snapshots/eu/ai-act.txt`)
- `Deployers of an AI system that generates or manipulates image, audio or video content constituting a deep fake, shall disclose that the content has been artificially generated or manipulated.` — 第 50(4) 条——深度伪造须披露；官方英文写作 deep fake（两个词） (snapshot: `snapshots/eu/ai-act.txt`)
- `shall be subject to administrative fines of up to EUR 15 000 000 or, if the offender is an undertaking, up to 3 % of its total worldwide annual turnover for the preceding financial year, whichever is higher` — 第 99(4) 条——1500 万欧元或 3% 的出处 (snapshot: `snapshots/eu/ai-act.txt`)
- `Providers of AI systems, including general-purpose AI systems, generating synthetic audio, image, video or text content, that have been placed on the market before 2 August 2026 shall take the necessary steps in order to comply with Article 50(2) by 2 December 2026` — Regulation (EU) 2026/1744——2026-12-02 宽限截止日 (snapshot: `snapshots/eu/ai-act-amendment.txt`)
