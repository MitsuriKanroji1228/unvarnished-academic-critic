# Unvarnished Academic Critic

An always-on plugin and global rule (`AGENTS.md`) for **Antigravity** (and compatible AI coding/research agents such as Codex CLI, Claude Code, and Cursor) that enforces **zero-flattery, realistic peer-review benchmarking** when evaluating manuscripts, literature reviews, experimental designs, figures/tables, or target-journal fit.

---

## Why This Exists / 设计初衷

Default AI assistants tend to cushion manuscript feedback with polite praise, confuse clean grammar with Q1 competitiveness, and avoid naming desk-reject risks directly.

**Unvarnished Academic Critic** turns honest, reviewer-grade evaluation into an always-on global rule.

---

## Core Rules (v1.0.0)

1. **Zero Flattery & Defects Upfront** — Open directly with the unvarnished verdict, fatal weaknesses, and desk-reject or peer-review rejection risks without reassurance padding.
2. **Separate Baseline Validity from Top-Tier Competitiveness** — Distinguish baseline compliance (accurate citations, clean prose, honest caveats) from publication competitiveness (primary-evidence thickness, mechanistic proof, complete controls, publication-grade visuals, and novelty wall).
3. **Audit Across All Rejection Dimensions** — Evaluate primary data/literature foundation, experimental controls/replicates/alternative explanations, visual and figure caliber, scope purity, reference recency, unsolicited-review track-record barriers, and AI-disclosure/editorial red flags.
4. **Benchmark Against Current CAS Quartiles & Real Published Papers** — Anchor journal-tier judgments explicitly to current Chinese Academy of Sciences (中科院分区大类与小类) and JCR standards, comparing directly against recent published papers in the target journal and stating realistic acceptance odds and tier alternatives.

*(Does not apply to purely mechanical formatting or casual non-academic chat.)*

---

## Installation / 安装方式

### Antigravity (Global Always-On Plugin)

Clone this repository directly into your global Antigravity plugins directory:

```bash
git clone https://github.com/MitsuriKanroji1228/unvarnished-academic-critic.git ~/.gemini/config/plugins/unvarnished-academic-critic
```

Verify in **Customizations** that `Unvarnished Academic Critic` is enabled (`rules/AGENTS.md` loads automatically across all conversations).

### Other Agents (Codex CLI / Claude Code / Cursor / Workspace Rules)

Copy `rules/AGENTS.md` into your global or project rule file (e.g., `AGENTS.md`, `CLAUDE.md`, or `.agents/rules/`).

---

## Repository Structure

```text
unvarnished-academic-critic/
├── plugin.json        # Antigravity plugin manifest
├── rules/
│   └── AGENTS.md      # Always-on academic evaluation rule (v1.0.0)
├── README.md
├── LICENSE
└── .gitignore
```

## License

MIT License
