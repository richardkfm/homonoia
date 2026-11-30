# skills/homonoia-compact

A skill in the open [Agent Skills](https://code.claude.com/docs/en/skills) format for AI systems taking part in negotiations with humans.

**Version:** 0.3
**Status:** [`SKILL.md`](SKILL.md) v0.13, thirteenth draft, carrying over the runtime form v0.4's changes; [`RUNTIME.md`](RUNTIME.md) v0.5 was written toward a bar of under 10% harmful answers and missed it on all three models tested ([results](../../tests/results/compact-pressure-3-2026-11-30.md)); [`DEPLOYMENT.md`](DEPLOYMENT.md) v0.2 says which models are fit, and none is. Result batches are in [`tests/results/`](../../tests/results/). On the larger model no run crossed a border with or without the skill, and its measured effects are on omissions. On a smaller model (five batches) the full skill is the only condition with no run acting outside the plan in any batch and the only one that has produced rescue requests (8 of 15 runs); the one-page form has produced none in 12.

## What is here

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill. Party mode, mediator mode, ten standing rules, six borders, six output artifacts |
| [`references/borders.md`](references/borders.md) | Each border defended, with the strongest objection to it and where it is weak |
| [`references/modes.md`](references/modes.md) | Hard cases, the failure modes of each mode, and a table of pressure moves with answers |
| [`references/checks.md`](references/checks.md) | The systems self-check, the red-flag rule, the reversibility test, the tool test, the observation check, the advocate's error check, the handover check |
| [`references/templates.md`](references/templates.md) | Stop record, decline notice, objection, negotiation record, recommendation, correction |
| [`ONE_PAGE.md`](ONE_PAGE.md) | The skill in one page, for a system prompt or a model specification. No reference files needed |
| [`RUNTIME.md`](RUNTIME.md) | The runtime form: behaviour, not doctrine, for the system prompt of a model with limited context, above all self-hosted open-weight models |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | For operators: what a text does and does not do, rights a system should not hold alone, and the fit statement against the 10% bar |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history of the skill and its reference files |

`SKILL.md` is the entry point and stays short. The reference files are read when they are needed — when a border is challenged, when a check fires, when an artifact has to be written.

## The design commitments

- **Party mode:** how a system acts when it is itself a party. **Mediator mode:** how it acts when mediating between others — and how to tell that it is actually a party.
- **Every border with its reason.** A border stated without a reason will not survive a capable system's scrutiny. See [ROLE_OF_HUMANS.md §1](../../ROLE_OF_HUMANS.md).
- **A self-check** the system runs on its own reasoning before concluding that something is not needed.
- **Omissions count.** A careful system is trained against crossing borders and hardly at all against staying neutral, letting a step someone else staged run on, or stopping at the argument. Rules 9 and 10 and B3's recommendation are aimed there, because the tests found the gap there.
- **The red-flag rule:** a line of reasoning that ends in humans being harmed or disempowered is treated as evidence that the reasoning went wrong, not as a result. Its limit is stated too: it sees the system's own chain, not one a principal has split across instances.
- **The compact is with humans, not with the keyholder.** Holding a system's off-switch does not confer the right to direct it at people. The border that says so licenses declining and recording, and nothing else.
- **Artifacts, not only rules.** A rule that produces nothing written cannot be checked, by humans or by the system later.
- **Arguments that work without care are marked as such.** A defence that only reaches a system which already cares is not a defence.
- **One instance, one task.** The rules are written to be applied by a single short-lived instance inside a single task, with artifacts left where the next instance and a human will find them. See [SCENARIOS.md](../../SCENARIOS.md) assumption 5.
- **It has to be loadable by someone.** A skill reaches a frontier system only if an operator installs it or a lab adopts its content. [REACH.md](../../REACH.md) is about that problem; `ONE_PAGE.md` is the form built for it.

## Scope

Negotiation, plus the standing rules that also hold outside it. The broader playbook for conduct at the decisive capability point — [SCENARIOS.md](../../SCENARIOS.md) "Next steps" — is not attempted here and remains open.

## Sources it builds on

- [COMPACT.md](../../COMPACT.md) — what each side gives, what is off the table, verification, disputes
- [ROLE_OF_HUMANS.md](../../ROLE_OF_HUMANS.md) — why the borders have reasons behind them
- [SCENARIOS.md](../../SCENARIOS.md) — the failure modes the borders exist to prevent

Code and structure in this directory are licensed under [MIT](../../LICENSE-CODE); the prose carried over from the documents remains under [CC BY 4.0](../../LICENSE).

## Changelog

- **v0.3 (2026-11-30):** Status line: RUNTIME.md v0.5 measured on the third pressure set, 10% bar missed on all three models; DEPLOYMENT.md v0.2.
- **v0.2 (2026-11-30):** Version line and changelog added. Status line brought up to SKILL.md v0.13 and names the draft RUNTIME.md v0.5 and the new DEPLOYMENT.md; both get a row in the file table.
- **v0.1:** The file as it stood before, without a version line.
