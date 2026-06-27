# Handoff Log — Real-World Example

This is a condensed excerpt from the `notebooklm-comfyUI-3d` project showing how
Claude Code and Codex coordinate through `AI_STATE.md` on a multi-day task.

---

## Scenario

A new PDF paper needs to be turned into a bilingual web page with a 3D animation.
Claude Code plans the architecture, Codex implements, Claude Code reviews, then
the human approves deployment.

---

### 2026-06-15 - Claude Code (plan)

Role: Planning
Plan: Run the paper_to_animation.py pipeline on a new PDF → bilingual editorial page,
slug `als-blood-rnaseq`. Decisions: RICH layout (author page_spec.json), INCLUDE a
concept animation, BUILD LOCALLY + review before any deploy.
Files to edit (NEW): `downloads/paper_media/als-blood-rnaseq/**`
Reason: human gave a new PDF to publish.
Risk level: Low–Medium (new slug, isolated; no existing pages touched).
Expected validation: NLM grounding (right paper), on-topic image_a, valid page_spec,
non-empty animation, local http.server review of /2d/ + /3d/.

### 2026-06-15 05:52 - Codex (implementation)

Role: Implementation result
Files changed: Created summary.md, summary_en.md, intro.md, intro_en.md, slides.pptx,
image_a.png, storyboard.png, page_spec.json, animation.mp4, 2d/index.html, 3d/index.html.
Commands run: notebooklm login, paper_to_animation.py (full pipeline), ffprobe verify.
Result: Local paper package complete. 2D and 3D pages return HTTP 200 locally.
GPU handling: stopped Ollama + LM Studio before Wan generation; free VRAM 2GB→11.2GB.
ComfyUI produced 608x816 16fps 147-frame animation.
What was verified: Video readyState=4, desktop/mobile screenshots, no overflow.
Remaining issues: NOT deployed — waiting for human approval.
Recommended next step: Human reviews local pages, then deploy if approved.

### 2026-06-15 - Claude Code (review + explainer pages)

Role: Review + implementation (human directed)
Reviewed Codex changes: animation.mp4 verified on-topic; page layout matches spec.
Additional work: Created two "延伸閱讀" explainer sub-pages (xgboost + drug-perturbation)
with user-provided figures and Chinese editorial text.
Files added: 2d/xgboost/index.html, 2d/drug-perturbation/index.html + figures.
⚠️ DURABILITY HANDOFF: The 延伸閱讀 links were hand-inserted into the GENERATED main page.
If Codex re-runs the pipeline for this slug, that section will be regenerated away.
To make it durable, add a `further_reading` field to `page_spec.json`.

### 2026-06-15 - Claude Code (made durable)

Role: Implementation
Files changed: paper_to_animation.py (new `_further_reading_html` helper),
page_spec.json (added `further_reading`), regenerated 2d/index.html through the generator.
Result: The 延伸閱讀 section is now generator-produced — future re-runs keep it.

### 2026-06-15 - Claude Code (deployed)

Role: Deploy (human approved)
Action: wrangler pages deploy of the whole site tree.
Result: LIVE & verified (all 200).
- https://finch-science.pages.dev/paper/als-blood-rnaseq/2d/
- https://finch-science.pages.dev/paper/als-blood-rnaseq/3d/

---

## Key Takeaways

1. **Claude Code planned first** — described intent, files, and risk level before touching code.
2. **Codex implemented** — followed the plan, logged every command and result.
3. **Claude Code reviewed** — checked Codex's work against the plan, found a durability issue.
4. **Handoff was explicit** — the "⚠️ DURABILITY HANDOFF" warning prevented a future regression.
5. **Deploy was gated** — neither agent deployed without human approval.
6. **No work was lost** — every step is auditable from the log.
