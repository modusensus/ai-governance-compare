---
title: Embodied AI compared — who governs the robot itself
type: compare
evidence: graded per item, sources below
verified: 2026-12-05
---

# Embodied AI compared — who governs the robot itself

English · [中文](07-embodied-ai-zh.md)

> One question: **when intelligence leaves the screen and sits in a machine that moves, who regulates the machine — and how far does the AI rule reach into it?**
> Short answer: **the EU governs the product**: binding machinery safety law, with the AI Act deliberately stepped back so the machinery route carries the AI requirements. **China governs the conduct**: a cross-cutting ethics guideline for robot R&D, with no penalty and no approval gate. Neither side has a robot act. — **C**
>
> Evidence grades (defined in [`00-overview.md`](00-overview.md)): **A** primary text, checked live; **B** other official source or a direct reading of the primary text; **C** our own comparison or inference, or not yet checked.

## 1. The table

| Dimension | EU | China | Grade |
|---|---|---|---|
| Robot-specific instrument | none | none | A |
| What governs the robot | **Regulation (EU) 2023/1230** on machinery — applies from **2027-01-14**, repealing Directive 2006/42/EC | **Ethical Guidelines for the Development of Intelligent Robots** (MOST, 2026-11-30) | A |
| Legal force | binding regulation; market surveillance, withdrawal and recall | **guideline only** — released for the reference of research institutions and researchers, no penalty, no filing, no approval gate | A |
| Where the AI rule sits | AI Act **Annex I Section B** since Regulation (EU) 2026/1744; the AI Act's high-risk chapter does not apply directly, its Article 2(2) layer does | no AI law yet; the guideline sits beside the sectoral measures (generative AI, labelling, anthropomorphic services) | A / B |
| Learned or self-evolving safety function | must be listed in Annex I; **third-party conformity assessment** | high-autonomy robots need a **dedicated human-oversight mechanism**, with the boundary between autonomous decision and human supervision written down | A |
| Identity disclosure | not a machinery requirement; the AI Act's Article 50 transparency applies to AI systems interacting with people | **explicit**: an easily recognisable marker, and no concealment of non-human nature or deliberate imitation of a human identity | A |
| Emotional attachment | not addressed | **explicit**: assess attachment, dependence and difficulty of exit; provide an exit and termination mechanism; must not optimise for longer use or stronger attachment | A |
| Enforcement today | market surveillance from 2027-01-14 | ethics review where the research falls inside its scope; otherwise none | A |

## 2. Five observations

1. **The EU regulates the object; China regulates the conduct.** A robot placed on the EU market must pass a conformity assessment as machinery. A robot developed in China is asked to follow a guideline — and the binding duties that do reach it arrive through other instruments: personal information, data security, content labelling, ethics review. — **C**
2. **The EU deliberately removed the AI Act from the machine.** Before the Digital Omnibus, an AI-enabled machine faced two parallel compliance tracks for the same product. Regulation (EU) 2026/1744 moved the machinery regulation into Section B so that one route carries both, with the AI requirements to be written into the machinery annex by delegated act. That is a simplification, not a deregulation: the third-party assessment for self-evolving safety functions survives. — **B**
3. **China defined the terms first.** The 2026 guideline is the first national text to define 智能机器人, 具身智能 and 人—机器人交互, and it makes the robot's **degree of autonomy the basis for risk grading and supervision intensity** — a hook a binding rule could later hang on. — **A**
4. **On emotional interaction the two sides have swapped instincts.** The EU's transparency duty tells you that you are talking to a machine and stops; China's robot guideline, like its anthropomorphic-services measures before it, goes after **the relationship** — attachment, dependence, exit. Neither is stricter across the board; they aim at different objects. — **C**
5. **Neither side has a robot act, and that is the honest state of the field.** The EU's route is product safety plus sectoral law; China's is ethics guidance plus sectoral measures, with a comprehensive AI law still at the preparatory-review stage. A claim that the EU passed an AI robotics act is describing a proposal or a press summary, not an instrument. — **C**

## 3. What it means in practice

- **Shipping a robot into the EU**: the compliance file is a machinery file from 2027-01-14. A learned safety function needs a notified body, not a self-declaration. — **B**
- **Building a robot in China**: the guideline is the reference text for ethics review, but the enforceable duties are still PIPL, the Data Security Law, the Cybersecurity Law and the labelling measures. — **B**
- **Watching brief**: the delegated acts that write the AI Act's Chapter III Section 2 requirements into Annex III of the machinery regulation, and the first Chinese AI law draft. Both would move this comparison. — **C**

## 4. Limits and unverified ⚠

- The machinery card is written against the 2023 original plus Regulation (EU) 2026/1744's recitals; the **consolidated** text after amendment has not been secured. The Section A → Section B move is quoted from the amendment's own recital, not from a consolidated annex. ⚠
- [ ] The delegated acts amending Annex III of Regulation (EU) 2023/1230 have not been located. Until they are adopted, the mapping between the two texts is stated in recitals only. ⚠ [gap:not_located]
- [ ] China's 人形机器人与具身智能标准体系（2026 版）, reported in the press as a MIIT-led standards framework, has not been checked against an official text and is **not** used in this comparison. ⚠ [gap:not_located]
- [ ] The guideline carries no implementing notice; how it is used in ethics review is not yet documented. ⚠ [gap:interpretation_missing]

## 5. Sources

- EU, Regulation (EU) 2023/1230 on machinery (EUR-Lex ELI): https://eur-lex.europa.eu/eli/reg/2023/1230/oj/eng
- EU, Regulation (EU) 2026/1744, the Digital Omnibus on AI (EUR-Lex ELI): https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng
- CN, release notice for the Ethical Guidelines for the Development of Intelligent Robots (MOST, 2026-11-30): https://www.most.gov.cn/kjbgz/202611/t20261130_197735.html
- CN, full text of the guideline (PDF): https://www.most.gov.cn/kjbgz/202611/P020261116341873899756.pdf
- Cards: [machinery regulation](../eu/machinery-regulation.md) · [the Chinese guideline](../cn/intelligent-robot-ethics-guideline.md) · [AI Act](../eu/ai-act.md) · [anthropomorphic interaction services](../cn/ai-anthropomorphic-interaction-measures.md)
