# Agent Skills Mega-Pack

A battle-tested skill pack for AI agents: 43 original skills distilled from real agent operations, **1,993 community skills vendored from 47 repos**, design references, and working methodology. Point your agent at `skills/` and go.

## What's inside

```
skill-pack/
├── README.md
├── LICENSE                    # MIT (third-party skills keep their own licenses)
├── install.sh                 # idempotent installer
├── skills/                    # everything, in one place
│   ├── agent-logins/          # create & operate assistant-owned accounts without burning them
│   ├── coordinator-ops/       # reliable multi-agent builds: contracts, verification, recovery
│   ├── false-alarm-retraction/ # verify walls before escalating; retract disproven alarms
│   ├── book-craft/            # nonfiction manuscript editing: developmental → proof
│   ├── client-voice-copy/     # copy in the principal's voice, with voice-profile template
│   ├── intake-sweeps/         # process batches of links/repos end to end, never "done at installed"
│   ├── detached-jobs/         # detached jobs whose completion or death is always delivered
│   ├── evidence-graded-research/ # research queues with citations; identifiers never invented
│   ├── gated-modeling/        # gated 3D modeling: renders scored against the reference per phase
│   ├── persona-testing/       # blank-slate persona tests; only executed checks count as proof
│   ├── schoolwork-completion/ # assignments end to end: enumerate first, read back every answer
│   ├── service-quote-grounding/ # quotes built only from verified crew/equipment/capacity
│   ├── user-account-signins/  # sign in to the user's own accounts without cross-account mixups
│   ├── visual-look-grading/   # grade the rendered look itself, not just the numbers
│   ├── roblox-*/              # 29 Roblox/Luau skills: Luau core, data, networking, UI, security,
│                              #   performance, monetization, game design, Studio MCP, and more
│   └── community/             # 1,993 skills from 47 repos (ECC, OpenMontage, Claude Code skills,
│                              #   design systems, MCP bridges, video/avatar, SEO, Figma, Higgsfield…)
└── catalog/
    ├── third-party-skills.md  # source repos, licenses, and what each contributed
    ├── design-resources.md    # reference galleries for web design
    └── methodology.md         # distilled methods: memory, loops, context, planning, discipline
```

## The original skills

| Skill | When to reach for it |
|---|---|
| **agent-logins** | Any signup/login/verification task. Auth ladder (API → mailbox OTP → browser session → takeover), CAPTCHA preference handling, credential lifecycle (vault at creation, never re-ask), escalation ladder, field notes on major sites. Includes a working OTP-polling helper (`bin/mailbox_wait_code.py`). |
| **coordinator-ops** | Dispatching a coordinator subagent for a multi-step build. Lock/heartbeat protocol, independent verification before merge, dead-worker recovery, cheap stall detection, pause-with-expiry, incremental progress logging, deploy ritual. |
| **false-alarm-retraction** | Before relaying any "it's broken" claim from a worker/tool to a human. Verify first with an independent check; retract explicitly when later evidence contradicts you; timestamp every live status claim. |
| **book-craft** | Nonfiction manuscript work. Project law (manifesto/outline/conventions), the four-pass rewrite ladder, voice protection, quality gates, blind acquiring-editor read. |
| **client-voice-copy** | Any public-facing copy. Interview the principal section by section, draft from their verbatim words, keep factual records separate from first-person claims, propose before anything goes live. Ships a reusable voice-profile template. |
| **intake-sweeps** | A principal keeps streaming links/repos. Acceptance bar up front (cloned ≠ done), one fetch attempt then ask, security-scan third-party skills before adopting, verify each item really works, document/catalog/propagate, per-item status table. |
| **detached-jobs** | Launching anything that outlives the current turn. Survival contract up front, checkpoint file on disk, a tracked route or stale check so a dead job is never mistaken for a running one. |
| **evidence-graded-research** | Building research queues or lead lists. Every entry carries a source citation, identifiers are never synthesized, counts are verified on disk before any downstream consumer runs. |
| **gated-modeling** | Building game models from references. Gated phases (blockout → forms → validate → finish) with silhouette IoU gates, a script-checked validation pass, and texture-first finishing. |
| **persona-testing** | Testing a user-facing app. Fresh blank-slate personas with divergent intents, executed proof rows only, honest PASS / FAIL / NOT PROVEN / NOT A FEATURE verdicts. |
| **schoolwork-completion** | Completing an assignment in the mode set for it. Enumerate every question and point first, work end to end without per-part stops, read back every entered answer. |
| **service-quote-grounding** | Drafting a customer quote or proposal. Build only from the crew, equipment, and capacity verified on record; check the final draft against that record before delivery. |
| **user-account-signins** | Signing in to the user's own accounts. Check the sign-in registry first, confirm the target account before using any saved login, never retry a rejected password. |
| **visual-look-grading** | Grading visual or 3D work. Separate mechanism grade from look grade, read the actual render, verify in situ, count dimensions only as drawn entities. |
| **roblox-\*** (29 skills) | Roblox game development in Luau: language core/patterns/types, data stores, networking, NPC AI, UI, lighting, audio, physics, security, performance, monetization, game design, analytics, localization, publishing, and the Studio MCP workflow. |

## How to use it

**Just copy it.** Clone the repo and point your agent at `skills/` — the 43 original skills plus all 1,993 community skills are already here, no downloads needed. Each skill is one `SKILL.md` (some with `skill.yaml`, `references/`, or `bin/` helpers).

```bash
git clone https://github.com/darek225/agent-skills-pack.git
./install.sh                  # copies skills/ → ~/.agents/skills
./install.sh ~/my-skills      # copies to a custom location
```

`install.sh` is idempotent — re-running skips what's already installed.

**Design work.** Read `catalog/design-resources.md` before building any site, and `catalog/methodology.md` for the pre-build planning checklist.

## License notes

This pack itself is MIT (see LICENSE). The community skills in `skills/community/` are vendored from their source repos and keep **their own licenses** — most are MIT/Apache-2.0, but `calesthio/OpenMontage` is AGPL-3.0 (copyleft), `DavidHDev/canvas-ui` is MIT + Commons Clause (non-commercial restriction), and tldraw has separate commercial terms. Each vendored directory includes its source repo's README and license file. Check before commercial use.

## Who it's for

Anyone running an AI agent (Claude Code, Cursor, OpenCode, or similar) who wants operational skills that survived real use: the auth ladders, verification rituals, and editing methods that only get written down after something breaks without them.
