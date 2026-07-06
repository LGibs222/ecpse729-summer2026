# Fable 5 Playbook — ECPSE 729

A plan for (1) baking the Fable 5 usage strategies into this project's workflow permanently, and (2) spending the remaining Fable 5 access window on the work that benefits most from it. The durable, machine-read version of the policy lives in `CLAUDE.md`; this file is the human reference and the worklist.

## The five effort levels

One habit: **start low, earn your way up the dial.**

| Level | ~Cost / hard task | What it's for | In this repo |
|---|---|---|---|
| **LOW** | $5.50 | Your default. Chat, docs, reviews, drafts. Already beats Opus at max. | Link swaps, copy edits, rebuilds, routine module updates |
| **MED** | $7 | Volume work: builds, synthesis, analysis. | Drafting a full module body, syncing rubrics to pages |
| **HIGH** | $10 | Hard problems: debugging, specs, framing research, first builds. | Build/layout bugs, framing a new page type or feature |
| **XHIGH** | $13 | Big autonomous runs: refactors, migrations, overnight builds. | Whole-site audits, `build.py` refactors, semester rollover |
| **MAX** | $19.50 | One-way doors: architecture and plans. The calls you can't redo. | Course-structure decisions, next-semester architecture |

## The five rules

1. **Run everything on Fable 5 · LOW.** On LOW it already beats Opus at max, at half the cost per task. Out of credits (or access cut): **Opus 4.8 · HIGH** until it's back.
2. **Tag in rivals for the big reviews.** Codex (ChatGPT OAuth) and Gemini (Google OAuth) ride along free for adversarial second opinions on anything complicated. Both handle huge context (Gemini ~1M tokens, Codex 400K in-tool). *This repo already does this — the Codex accessibility/maintainability punch list in `NEXT_STEPS.md` is the model. Repeat that pattern for any full-site review.*
3. **Rent Einstein for the scope.** Open hard projects on HIGH or MAX for the first ~20% — the framing and spec that sets all the quality — then drop back to LOW for the execution.
4. **Own your context window.** Compact after every finished task; keep one cached thread per project (re-reads cost $1/M instead of $10). `CLAUDE.md` is the durable context that makes fresh threads cheap — keep it current.
5. **Fan out with subagents.** Parallel work goes to subagents. They inherit your model and effort, so **set the dial before you spawn.** Natural fits here: one subagent per module page for reviews, per-handout consistency checks.

## Spend-it-before-it's-gone worklist

While Fable 5 access lasts, prioritize the work only a top model does well — plans, specs, and audits that cheaper models can then *execute*. Each item below produces a durable artifact so nothing is lost at cutoff.

**MAX — one-way doors (do these first):**
1. **Semester rollover architecture.** Decide how Summer 2027 gets built: what's parameterized in `build.py` (dates, URLs, module lock states), what gets archived, what carries over. Output: a `ROLLOVER.md` spec any model can execute next spring.
2. **Course-structure review.** One pass over all four modules for pedagogical arc, assignment load balance, and rubric alignment — the structural calls that are painful to change mid-semester.

**XHIGH — big autonomous runs:**
3. **Full-site adversarial audit.** Fan out subagents (one per module page + one for home/modules/handouts) checking accessibility, link integrity, cross-page consistency, and mobile layout; then get a Codex or Gemini second opinion on the findings (rule 2). Output: a prioritized punch list, like the original Codex review.
4. **`build.py` hardening.** Refactor for the rollover spec (extract semester config, dead-code cleanup, stub-vs-body warnings). Framed at high effort, executed at LOW.

**HIGH — specs that de-risk later work:**
5. **Content QA checklist.** A per-module checklist (links live, rubric matches page, Brightspace URLs current, video posters present) so routine semester maintenance is a LOW-effort task on any model.

**After cutoff:** default to **Opus 4.8 · HIGH**, keep the same dial habit (plan on the fallback's top setting, execute lower), and work from the specs above — the quality was already bought.
