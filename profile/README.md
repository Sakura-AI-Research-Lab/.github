# Sakura AI Research Lab 🌸

**櫻花人工智慧研究室** · An independent research project by one developer exploring AI-assisted 3D character creation.

[Website in English](https://sakura-ai-research-lab.github.io/?lang=en) · [繁體中文網站](https://sakura-ai-research-lab.github.io/?lang=zh) · [Three views](https://sakura-ai-research-lab.github.io/?lang=en#comparison) · [Evaluation kit](https://github.com/Sakura-AI-Research-Lab/avatar-evaluation-kit)

## Research 001 · 一張原畫，三份 Blender 模型

[閱讀報告](https://sakura-ai-research-lab.github.io/reports/001/) · [Read in English](https://sakura-ai-research-lab.github.io/reports/001/#en) · [PDFs & data](https://github.com/Sakura-AI-Research-Lab/avatar-evaluation-kit/tree/main/studies/toon-01/reports/001)

正面輪廓吻合，編輯時也能保留細節嗎？我們把同一角色的三份 Blender 成品轉到側面與背面，量測正面輪廓，並逐一試改髮色、瀏海、嘴型、描邊和衣服。這是單一角色的回顧研究，與下方的正式試驗分開。

The closest front silhouette reached 98.24% IoU, yet editing the mouth and clothing affected the lip line and skirt pleats. The report pairs nine views with six mask comparisons and 15 scripted edits. This is a single-character retrospective.

## TOON-01 · One drawing, three AI systems

Can an AI build a cel-shaded 3D character that keeps the illustrator’s style as it turns and remains easy for another artist to edit?

Our first planned pilot compares **Opus 5.5, Opus 5.6 and Astra 6.3**, subject to version availability. Each system gets the same single front-view drawing, the same prompt and two hours to deliver an editable Blender project. The plan covers three original or licensed characters and two independent runs per system and character.

Reviewers will score expression, hair, color, outlines, cross-view consistency and editability. Without a back drawing, reviewers will check visual continuity and leave back-view fidelity unscored. The primary outcome is the share of scheduled runs that deliver a qualifying project.

**Status** · Public draft v0.2. Formal testing has not started. Report 001 is separate from this pilot.

[Read the full study](https://sakura-ai-research-lab.github.io/toon-01-en.html) · [Scoring criteria](https://sakura-ai-research-lab.github.io/toon-01-en.html#s4) · [Try the browser tool](https://sakura-ai-research-lab.github.io/?lang=en#workbench)

## 研究計畫 · 從一張原畫到可編輯的三渲二角色

第一項先導研究預計比較 **Opus 5.5、Opus 5.6 與 Astra 6.3**，實際測試版本待確認。每套系統取得同一張正面原畫與相同提示詞，限時兩小時交付一份可編輯的 Blender 專案。計畫選用三個自有或已授權角色，每套系統對每個角色各做兩次獨立測試。

評審會檢查表情、髮型、配色、粗描邊、跨視角一致性與可編輯性。沒有背面原畫時，只評一致性，不計背面還原度。主要結果為有效預定次數中的合格交付比例。

**目前進度** · v0.2 公開草案，尚未開始正式實驗。研究報告 001 不列入正式結果。

[完整研究方案](https://sakura-ai-research-lab.github.io/toon-01.html) · [評分規則](https://sakura-ai-research-lab.github.io/toon-01.html#s4) · [線上評測](https://sakura-ai-research-lab.github.io/?lang=zh#workbench)

## Tools · 研究工具

[avatar-evaluation-kit](https://github.com/Sakura-AI-Research-Lab/avatar-evaluation-kit) measures silhouette overlap and scores English or Traditional Chinese review sheets. The ZIP includes synthetic examples. The original first-versus-revised experiment remains available as a secondary study.

評測工具支援單一成品、中英文盲評表與合成範例。初版與修正版的雙版本比較保留為次要研究。

[Download ZIP · 下載工具包](https://sakura-ai-research-lab.github.io/Sakura_Avatar_Kit.zip) · [MIT License · 工具包授權](https://github.com/Sakura-AI-Research-Lab/avatar-evaluation-kit/blob/main/LICENSE)

## Related work

[Sakura AI](https://github.com/sunsakura66-lang/-sakura-ai) is a self-hosted companion for Discord and QQ. It supports opt-in cross-platform notes and has an offline demo.
