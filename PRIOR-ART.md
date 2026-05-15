---
title: Prior-art literature assessment — the /trip skill
date: 2026-05-14
status: training-knowledge survey (cutoff January 2026); live web verification pending
purpose: Document what already exists, what's adjacent but different, and what appears genuinely novel about the /trip skill. Forkable evidence of the lineage research conducted before public release.
---

# Prior-art literature assessment — the /trip skill

> **Important constraint on this assessment**: this survey was conducted via training-knowledge inventory (cutoff January 2026). Live web search was not available at the time the assessment was run. Real verification against ACM Digital Library, Google Scholar, and arXiv is recommended before any published claims of novelty. The verdict below should be treated as a soft claim pending that verification.

## 1. What exists

The **tools-for-thought lineage** is thick, well-mapped, and old. Every published methodology for personal knowledge work sits in a tradition that runs roughly:

- **Vannevar Bush**, *"As We May Think"* (*The Atlantic*, 1945) — the Memex.
- **Doug Engelbart**, *"Augmenting Human Intellect: A Conceptual Framework"* (SRI report, 1962); the 1968 "Mother of All Demos."
- **Ted Nelson**, *Computer Lib / Dream Machines* (1974); Project Xanadu.
- **Niklas Luhmann's Zettelkasten** (mid-20th-century practice); codified for English readers by **Sönke Ahrens**, *How to Take Smart Notes* (2017).
- **Tiago Forte**, *Building a Second Brain* (book, 2022); the PARA method.
- **Andy Matuschak**, working notes (especially "Evergreen notes should be atomic"); the Quantum Country mnemonic-medium work with **Michael Nielsen** (2019–2020).

These ancestors all share an emphasis on persistence, atomicity, and associative linking. **None of them are phase-structured methodologies for AI-assisted synthesis.** They are *substrate* and *philosophy* for the kind of vault the /trip skill operates on.

**The Roam Research / networked-thought community** (Conor White-Sullivan, ~2019–2021) popularized bidirectional links and the daily-note loop. Roam's culture produced a thick informal practice but no formally phased synthesis methodology.

**The closest current prior art for LLM-maintained personal knowledge bases is Andrej Karpathy's "LLM Wiki" gist (2024–2025)**. Karpathy proposes three operations — *ingest*, *query*, *lint* — over a markdown vault, with the LLM as bookkeeper rather than RAG-at-query-time engine. This is exactly the substrate the /trip skill assumes. **The most important contemporary citation.** Karpathy's pattern is *structural* (how the vault is maintained), not *procedural* (how a synthesis pass is conducted). The /trip skill is downstream of it.

**NotebookLM** (Google, 2023/2024) is a product, not a methodology — community write-ups emphasize "thinking with sources" but no phased arc.

**Maggie Appleton's** "The Expanding Dark Forest and Generative AI" (2023) and earlier digital-garden writing are influential framing pieces but not phased methodologies.

**Michael Nielsen's** "Augmenting Long-term Memory" (2018) and the Quantum Country work are about spaced repetition as a cognitive tool, not LLM synthesis. Relevant ancestor for the "integration" phase's logic but not the trip arc.

## 2. What's adjacent but different

**Wallas's four-stage model of creative thinking** (Graham Wallas, *The Art of Thought*, 1926): *preparation → incubation → illumination → verification*. **This is the single most important adjacent piece of prior art.** The /trip skill's arc (set → come-up → plateau → peak → comedown → afterglow → integration) is structurally homologous to Wallas:

| Wallas (1926) | /trip phases |
|---|---|
| Preparation | Phase 0 (set) + Phase 1 (come-up) + Phase 2 (plateau) |
| Incubation | Compressed into context-loading across Phases 1–2 |
| Illumination | Phase 3 (peak) |
| Verification | Phase 4 (comedown) |
| *(not in Wallas)* | Phase 5 (afterglow) + Phase 6 (integration) |

**How it differs**: Wallas described an organic cognitive process. The /trip skill is a prompt protocol for an agent. The seven phases are operationalized as token-bounded prompts with explicit critical-filtering toggles; Wallas's stages are descriptive psychology.

**Csikszentmihalyi's flow research** (*Flow*, 1990) and **Steven Johnson's "slow hunch"** (*Where Good Ideas Come From*, 2010) describe the phenomenology of insight emergence. Descriptive, not procedural.

**Liminal Thinking** (Dave Gray, 2016) — six-stage process for belief change. Adjacent in being phased; different domain.

**Holotropic Breathwork** (Stanislav Grof, formalized ~1976 after his Spring Grove LSD work was curtailed) is the **closest non-pharmacological precedent for borrowing the trip arc.** Grof explicitly built the breathwork protocol on the phase structure he had mapped clinically with LSD. **How it differs from /trip**: Holotropic Breathwork keeps the modality experiential — the practitioner enters an altered state via hyperventilation, music, and bodywork. The /trip skill does the opposite: it explicitly disclaims the altered state and borrows only the *shape* of the arc as scaffolding for a prompt sequence. Grof is the right ancestor to cite for the move "borrow the phase structure, drop the pharmacology"; /trip extends that move one step further — drop the experience entirely; keep only the cognitive scaffold.

**Alex Soojung-Kim Pang's *The Distraction Addiction*** (2013) and the "contemplative computing" thread argue for mindful relationships to technology. Adjacent in spirit; different in method.

**Daniel Kahneman's System 1 / System 2** (*Thinking, Fast and Slow*, 2011) — descriptive dual-process theory; the /trip skill's "critical filtering off / on" toggling is loosely homologous (peak = System-1-like associative; comedown = System-2-like verification) but the skill never depends on Kahneman's framing.

**Academic HCI / CSCW on AI-assisted writing and ideation**: Through ~2024, ACM CHI and IUI accepted a growing body of work on LLM-assisted creative writing, brainstorming, and sensemaking. **What appears not to exist in that literature is a published, phased, replicable methodology that mirrors the /trip arc.** HCI work tends toward (a) empirical studies of how people use these tools, (b) interface proposals, and (c) one-shot prompting strategies. Multi-phase protocols with deliberate critical-filtering toggles and a follow-up integration window are not standard. *Treat as a soft claim until verified with a real ACM Digital Library search.*

**Chain-of-thought, ReAct, Tree-of-Thoughts** (Wei et al. 2022; Yao et al. 2022, 2023) — staged or branching prompt strategies, but for *reasoning tasks*, not synthesis over a personal vault, and they don't borrow phase structure from outside computing.

**Garry Tan's Skill Files / GBrain framing** (2026) — relevant for the *shape* of "skill as method call," justifies the /trip skill being a /trip skill rather than an essay. Not prior art for the methodology's content.

## 3. What doesn't appear to exist

Based on training-knowledge inventory only (no live web verification this run), no prior art for:

- **A formally phased, replicable methodology for AI-assisted synthesis on a personal markdown knowledge base.** Karpathy's LLM Wiki gives operations (ingest / query / lint). Forte's PARA gives organization. Ahrens's Zettelkasten gives note discipline. Nobody appears to have published a multi-phase protocol with explicit critical-filtering toggles and a follow-up integration window for the *synthesis act itself.*
- **Use of the LSD trip's clinical phase structure as a non-pharmacological cognitive methodology for knowledge work.** Grof's Holotropic Breathwork is the closest, and it stays experiential.
- **The "trip" framing applied to synthesis or research work.** "Research as exploration" / "research as journey" metaphors exist; the specific clinical-trip arc applied to knowledge work appears unclaimed.
- **A documented methodology that pairs an LLM synthesis act with a calendared +24h / +7d / +30d integration check.** Genuinely uncommon. Spaced-repetition tools (Anki, the mnemonic medium) do scheduled reinforcement of *facts*. No known methodology schedules reinforcement of *synthesis frames*.

## 4. Verdict

**The /trip skill is best characterized as: a novel methodology in a thin field, sitting on a thick lineage.**

The field — *formal, phased, replicable methodologies for AI-assisted synthesis on a personal knowledge base* — is thin. Karpathy occupies the structural slot. The /trip skill occupies a procedural slot that nobody else, to the training-cutoff knowledge surveyed, has formally claimed. **That is a real contribution.**

The lineage drawn from is thick and well-known. The contribution is the *combination*:

- Karpathy's substrate
- Wallas-style phasing, operationalized as prompt protocol
- The specific arc borrowed from clinical psychedelic research
- Grof's "borrow shape, drop modality" precedent (extended one step further)
- A structured integration window (MAPS-protocol-style)

The combination, not any single component, is what's novel.

**What it is not**:

- Not a reinvention of Zettelkasten or PARA — those organize; this synthesizes.
- Not a reinvention of Karpathy's LLM Wiki — that maintains; this is a specific procedure run *on top of* a maintained wiki.
- Not a reinvention of chain-of-thought / Tree-of-Thoughts — those are reasoning patterns inside a single inference; this is a multi-session protocol with human integration between phases.
- Not a reinvention of Holotropic Breathwork — that stays experiential; this stays procedural.

## 5. Recommended citations / acknowledgments

For the public release of the /trip skill, the "Lineage" section should credit:

- **Vannevar Bush**, "As We May Think" (1945) — the Memex.
- **Doug Engelbart**, "Augmenting Human Intellect" (1962).
- **Niklas Luhmann's Zettelkasten**, codified by **Sönke Ahrens**, *How to Take Smart Notes* (2017).
- **Tiago Forte**, *Building a Second Brain* (2022) — the popular PARA framing.
- **Andy Matuschak**, "Evergreen notes should be atomic" and related working notes.
- **Andrej Karpathy**, LLM Wiki gist (2024–2025) — *the substrate this skill assumes; the single most important contemporary citation.*
- **Graham Wallas**, *The Art of Thought* (1926) — *the four-stage model of creative thinking; the structural ancestor of any phased synthesis methodology.*
- **Steven Johnson**, *Where Good Ideas Come From* (2010) — the "slow hunch" framing.
- **Stan Grof**, Holotropic Breathwork (formalized ~1976) — *the methodological precedent for "borrow the phase structure, drop the pharmacology." The /trip skill extends Grof's move one step further by dropping the experience as well.*
- The clinical-psychedelic research already credited in the skill (Spring Grove, Hopkins, Imperial College, MAPS, the MDMA-couples-therapy lineage).

## 6. Differentiation language

Sentences usable in the public methodology document:

- *"The /trip skill assumes the substrate Karpathy described — a persistent, LLM-maintained wiki — and adds a procedure for the synthesis act that LLM-Wiki-style systems leave to the user's improvisation."*
- *"Where Wallas (1926) described the four stages of creative thought as descriptive psychology, /trip operationalizes a similar arc as a prompt protocol with explicit critical-filtering toggles and a token-bounded peak."*
- *"Where Holotropic Breathwork borrows the LSD phase structure and keeps the experiential modality, /trip borrows the phase structure and drops the experience entirely. The agent doesn't trip; only the prompt sequence has phases."*
- *"Where most contemporary AI tools treat synthesis as a single inference, /trip treats it as a five-to-seven-phase protocol that spans 30 days — the artifact is produced at hour zero, but the methodology isn't complete until the integration check at day 30."*
- *"Zettelkasten and PARA organize notes; LLM Wiki maintains them; /trip is a procedure run on top, for the moment when you want a vault to produce something it hasn't produced before."*

## Caveats before publishing claims of novelty

The verdict above is a soft claim. To strengthen it before publishing:

1. Re-run real web searches against ACM Digital Library, Google Scholar, and arXiv for: *"AI-assisted synthesis," "LLM ideation methodology," "personal knowledge base + LLM,"* especially papers from 2024–2026.
2. Verify the Karpathy LLM Wiki gist URL and date.
3. Search the Roam / Obsidian / Tana / Logseq community spaces for community-formalized methodologies that might be doing something similar under different naming.
4. Specifically search *"incubation methodology LLM"* and *"phased prompting personal knowledge base"* — the queries most likely to surface a competing claim.

If those searches surface prior art that wasn't visible in this survey, update this document and the SKILL.md lineage section. If they don't, the novelty claim is publishable.
