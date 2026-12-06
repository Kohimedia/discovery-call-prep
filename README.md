# Discovery Call Prep

Turns a booked discovery call into a short brief with agenda, labelled assumptions, and questions for Malaysian sellers.

## What it does

Discovery call prep turns a booked call into a short brief: who is on the call, what is known, what is assumed, what the call must achieve, and which questions get there. It is the agenda and questions, not research or the proposal.

## When to use

**Use when:**
- A discovery call is booked and needs an agenda.
- The seller has little time and needs key questions.
- The buyer's role or decision process is unclear.
- A proposal will follow and the call must collect its inputs.

**Do not use when:**
- The user needs pre-contact research. Use `account-research-brief`.
- The user needs a proposal. Use `proposal-drafter`.
- The user wants a demo script. This is discovery.
- The call is a renewal or support issue.

Trigger phrases: "prep me for a discovery call", "what should I ask this prospect", "agenda untuk call esok", "saya ada meeting dengan client".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/discovery-call-prep` | `.claude/skills/discovery-call-prep` |
| OpenAI Codex | `~/.agents/skills/discovery-call-prep` | `.agents/skills/discovery-call-prep` |
| OpenCode | `~/.config/opencode/skills/discovery-call-prep` | `.opencode/skills/discovery-call-prep` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/discovery-call-prep.git ~/.claude/skills/discovery-call-prep
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/discovery-call-prep.git ~/.agents/skills/discovery-call-prep
```

Older Codex builds read `~/.codex/skills/discovery-call-prep` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/discovery-call-prep.git ~/.config/opencode/skills/discovery-call-prep
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Call Snapshot
[Company, contact, role, time, length, attendees]

## Known Facts and Assumptions
[Fact | Assumption | Unknown]

## Objective
[What must be true by the end]

## Agenda
[Time-boxed sections]

## Discovery Questions
[BM / EN, grouped by theme]

## Likely Objections
[Objection | Diagnose with]

## Do Not Say
[Specific traps for this call]

## Next-Step Options
[One ask, with alternatives]
```

Worked example (fictional): Dapur Data, a Shah Alam analytics firm, has a 30-minute call with Maju Frozen Foods, a frozen-food distributor. Contact: operations director Encik Rahman; trigger: a delayed stock report.

Agenda: 3 min opening, 7 min current process, 8 min impact, 7 min decision, 5 min next step. BM questions: "Boleh cerita cara laporan stok disiapkan sekarang?" "Apa jadi bila laporan lambat?" "Siapa lagi guna laporan ini?" "Kalau kita teruskan, siapa perlu setuju?" Likely objection: "Kami dah guna Excel" — diagnose with "Apa yang paling susah bila guna Excel?" Do not say: "Kami boleh selesaikan semua dalam seminggu." Next step: offer a scoping call, not a proposal, until the decision process is clear.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 92.0) on 2026-12-06.

## Regional notes

Malaysian calls often open with brief relationship context. Use "Encik" or "Puan" where expected, and confirm whether the buyer prefers BM or English. Keep Malaysian time and confirm public holidays.

Do not record or transcribe a call without telling the participants and obtaining consent. Collect only the personal data needed for the opportunity, and do not ask for identity, health, or financial details in discovery. PDPA applies. This is not legal advice.

**Portability notes (SEA):** titles, languages, working hours, and recording rules differ by country. Keep the brief structure; verify local norms.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
