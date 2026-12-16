# AI Film Skills — 手搓的 AI 影视技能集

A collection of agent skills for AI filmmaking, written and iterated by
the maintainer through real short-drama and AI-video production work.
Each skill is a self-contained `SKILL.md` that works with Claude Code,
Codex, and other SKILL.md-compatible agents.

一套在真实 AI 短剧/视频制作中手搓并反复迭代的 agent 技能集，
每个技能都是独立的 `SKILL.md`，兼容 Claude Code、Codex 等支持
SKILL.md 的 agent。

## Skills

| Skill | What it does |
|---|---|
| [cutroom-storyboard-architect-pro-3-0](skills/cutroom-storyboard-architect-pro-3-0/SKILL.md) | Turns script beats into dense, physically consistent storyboard tables: rhythm diagnosis, duration math, 180° axis, reaction shots, J/L-cuts, self-check lists. Iterated through pro → 2.0 → 3.0. |
| [单镜头反推脚本大师-3-1](skills/单镜头反推脚本大师-3-1/SKILL.md) | Reverse-engineers a single reference shot — camera movement (parallax-based push/pull detection, zoom vs. dolly), focus pulls, lighting — into an executable prompt. Iterated to 3.1. |
| [严谨文学档案分析师-v3-0](skills/严谨文学档案分析师-v3-0-anti-entropy-edition/SKILL.md) | "Zero-trust" literary analysis for adaptation: anti-hallucination rules, micro-anchoring to source text, chapter outlines, character/asset/foreshadowing audits. Iterated to v3.0 Anti-Entropy. |
| [视线阻断与王家卫美学进阶](skills/视线阻断与王家卫美学进阶/SKILL.md) | A composition system from physical soft-occlusion (foreground blocking for depth and tension) to Wong Kar-wai / Christopher Doyle style emotional occlusion through light, medium, space and time. |
| [红果短剧爆款编剧专家](skills/红果短剧爆款编剧专家/SKILL.md) | Short-drama screenwriting for the Hongguo platform: submission package format, first-10-seconds hooks, episode rhythm, reversal beats. |
| [ai-视觉艺术总监](skills/ai-视觉艺术总监/SKILL.md) | Multi-turn guided interview that builds a highly detailed image description and emits it as a structured JSON prompt. |
| [active-learning](skills/active-learning/SKILL.md) | Stops agents from giving up too early: classify the problem, de-sensitize and search GitHub/the web, screen candidates, confirm with the user, deposit proven methods into memory. |

## Install

Copy any skill folder into your agent's skills directory, e.g.
`~/.claude/skills/<skill-name>/SKILL.md`, or point your agent at the
`SKILL.md` file directly.

## Maintenance

Actively maintained. Skills are versioned and revised from production
feedback (storyboard timing, shot consistency, adaptation fidelity).
Issues and pull requests welcome.

## License

MIT
