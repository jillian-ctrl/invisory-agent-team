# Invisory Agent Guide · Which agent, when (v5.1-INV)

Twelve agents, one human at every gate. This workspace's agents live in `.claude/agents/` inside it, so they only apply here (and in any repo you copy them into).

## 1. How to run a project

In the Claude desktop app: **Code** tab → **Local** → **Open folder…** → this workspace (`invisory-agent-team`), or start a cloud session from the `invisory-agent-team` repo. Then:

- **Start:** paste and fill in:
  ```
  Use the idea agent.
  Project: [short name, no spaces]
  Outcome: [what should be true when this is done, and for whom]
  Why now: [the trigger or pain]
  Notes: [anything: bullets, links, half-thoughts]
  Constraints: [deadline, budget, tools, client data involved]
  ```
- **Review** the file it writes (`work/<project>/01-idea.md`) and push back in plain language.
- **Approve:** `Approve work/<project>/01-idea.md`. Agents refuse to build on unapproved files.
- **Hand off:** `Run the research agent on <project>.` Each agent reads the approved files, not the chat, and tells you who should run next.
- **Record decisions** in `work/<project>/LEDGER.md` after each gate.

## 2. Which agent, when

| Situation | Agent |
| --- | --- |
| I have an idea or outcome, and it's still fuzzy | **idea** |
| What exists, what does it cost, what does the partner program or API actually allow? | **research** |
| What's the best way to solve this? Build, buy or connect? | **strategy** |
| Will this even work? (a partner API, an MCP server, a library) | **experiment** |
| It needs a screen or a client-facing output | **design** |
| How should it be built so it's reliable and secure? | **architect** |
| I need an exact build plan for Claude or an external dev team (or a one-page lite plan) | **requirements** |
| Build it | **developer** |
| Is it right? Is it ready to release? | **qa** |
| It touches client data, acts on its own, sends things externally or spends money | **risk** |
| How is it doing? | **monitoring** |
| It's working and needs to handle more | **scaling** |

## 3. Routes

| Route | Use for | Agents in order |
| --- | --- | --- |
| **A. Full build** | Anything clients, partners or the team will use, or that touches client data | idea → research → strategy → (experiment for each spike) → design → architect → requirements → developer → qa → risk (if it touches client data, acts on its own or sends externally) → monitoring → scaling |
| **B. Lite tool** | Small internal tool, no client data, easy to undo | idea (optional) → requirements (lite mode) → developer → qa |
| **C. Quick check** | One question: does X work? | experiment |
| **D. Research and decision only** | A question to answer or a build/buy decision, no build yet | idea → research → strategy |
| **E. Spec for an external dev team** | Work EZOps or another team will build | idea → research → strategy → design → architect → requirements (hand the approved files to the team) → qa on their delivery |

## 4. Handoff map

Each agent writes for the next one. A receiving agent checks its inputs against this map and stops if something is missing, naming the agent that should supply it.

| From | File | Must contain for the next agent | Used by |
| --- | --- | --- | --- |
| idea | 01-idea.md + LEDGER.md draft | Measurable outcome, requirements `R-`, out of scope, constraints, Invisory fit, prioritized research questions | research, strategy |
| research | 02-research.md | Requirements with evidence, **key facts table** (source, date, confidence), unverified items | strategy, architect, requirements, risk |
| strategy | 03-strategy.md | Decisions `D-`, spikes `SP-` with kill criteria, route, MVP success criteria | experiment, design, architect, requirements, qa |
| experiment | spike-SP-xx.md | Verdict, what is safe to reuse vs. throwaway, plan changes | strategy, requirements |
| design | 04-design.md + mockups | Screen inventory `UI-`: elements, states, exact copy, data field and source per value | architect, requirements |
| architect | 05-architecture.md | Components `C-`, decision records, agent autonomy rules, build setup and env var names, observability, service limits table | requirements, developer, risk, monitoring, scaling |
| requirements | 06-requirements.md | Stories `ST-` traced to `R-`/`D-`/`UI-`/`C-`, acceptance criteria, metric formulas, release checklist | developer, qa, monitoring |
| developer | 07-build.md + repo | How to run and reproduce, file map by story, deviations, runbook | qa, monitoring |
| qa | 08-qa.md | Defects `DF-`, go/no-go against preset criteria, performance baseline, control test results | developer, risk, monitoring, scaling |
| risk | 09-risk.md | Controls `L-` with where enforced and test result, monitoring thresholds table, residual risks | monitoring, Jillian |
| monitoring | reports/ | Defects for developer, breaches for risk, usage vs. limits for scaling | developer, risk, scaling |
| scaling | scaling-date.md | After Jillian decides: implementing agent, exact change, new limits for monitoring | architect, requirements, risk |

## 5. Using the agents in another Invisory repo

The agents and `CLAUDE.md` live in this workspace. To use them in a code repo, open a session in this workspace and say: `Copy the agents and CLAUDE.md into <repo path>.` Keep them in sync when you change the protocol.

## 6. Habits that keep it working

- Run one project end to end before trusting the team with a second.
- Fill in the **Unknown** items in `platform-profile.md` first; most errors start where it is silent.
- The official logo files are in `brand/logos/` (copied from the Invisory Brand Kit in Drive).
- After each project, a short retro: what did you catch at a gate that an agent should have caught? Add one line to that agent's file.
- When you change `CLAUDE.md`, bump the protocol version; every handoff states it.
