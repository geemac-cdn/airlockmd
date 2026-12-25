# How AirlockMD was built

AirlockMD 1.0.0 went from kickoff to release in about two weeks: 11 to 26 November 2026.
AirlockMD is human-designed and created using a custom software development framework. I wrote and approved a specification, and an AI
development system I designed, **CADSS 6.5**, built the program from it. Along the way I
answered the system's questions and did the hand tests.

This note explains how that works, and what it produced.

## The specification is the source of truth

Everything starts from one Software Design Document (SDD). At release 1.0.0 it held
**193 numbered clauses** in about 42,000 words. Each clause is a testable "shall"
statement, for example what Save does when a dialog is open, which Markdown features are
supported, or how fast typing must stay.

Every new version began as a revision of the SDD, never as a code change. Before any
planning, an automated SDD check read each revision for gaps and contradictions with
behaviour already built. Rules I learned the hard way are written into the planning
checklist. Two examples: "read every new *shall* sentence literally and
application-wide", and "never state what a library emits without running it".

## Roles, and why the auditor is a different vendor

CADSS splits the work into roles, each a separate AI agent with its own instructions:

| Role | Does | Model |
|---|---|---|
| Planner | Turns the SDD into small, ordered *runbooks*, each owning specific clauses and files | Claude |
| Coder | Implements one runbook in its own working copy | Claude Sonnet |
| Test-writer | Writes tests for the same runbook in parallel, including adversarial ones | Claude Sonnet |
| Auditor | Reads the change against the clauses it claims to satisfy, and passes or holds it | GPT (via Codex), never the coder's vendor |
| Fixer | Steps in when a runbook is stuck | Claude |

The auditor rule is deliberate. A model checking its own family's work tends to share
its blind spots, so the auditor always comes from a different vendor than the coder.

A thin driver runs the whole thing. It reads only exit codes and result files, runs fast
gates on every change and slow gates before a merge, and keeps at most two runbooks in
flight. When an agent hits a real decision, the runbook *parks* with a multiple-choice
question for me, and the rest of the work carries on.

## From 0.2 to 1.0

AirlockMD shipped 17 numbered releases in two weeks, from 0.2.0 on 13 November to 1.0.0
on 26 November. Features arrived in rounds: the core editor and preview first, then
formatting buttons, pictures, diagrams, export, math, the coloured editor, and finally
a quality round. In total, **98 runbooks** were planned, built, audited and merged.

## The technology

- **Engine:** Rust, compiled to WebAssembly. Markdown parsing uses `pulldown-cmark`, and
  math uses `math-core`. The engine handles parsing, the safety rules and export.
- **Interface:** React, with Mermaid for diagrams.
- **Delivery:** everything is bundled into **one HTML file under 3 MB**. The file carries
  a Content Security Policy that forbids every network connection, so the privacy
  promise is enforced by the browser, not just by good intentions.

## What 1.0.0 passed

| Check | Result |
|---|---|
| Automated tests | 3,817 passed across Chromium, Firefox and WebKit, with no failures, retries or skips |
| Engine line coverage | 97 % |
| Accessibility (axe) | 0 violations in all three engines, across 11 application states |
| Reproducible build | Two clean builds produce identical files |
| Component list | Every bundled package and crate listed with its licence (SBOM); licences checked by a gate |
| Regression against 0.9.4 | 102 link and image addresses and 14 sample documents give identical output |

## Checking the manual against the program

A manual that's wrong is worse than none. So after the release, I had every statement in
the User Guide checked against the released file. There were **781 testable statements**.
They were verified by scripted probes in Chrome, hand checks in Edge and Firefox,
automated runs in Firefox and WebKit, and an independent audit by a second AI vendor.
Three statements were wrong and a few dozen were imprecise. All of them were corrected
before the guide shipped.

## What I'd point out to anyone doing this

- **The specification is the product.** Most of my time went into making the SDD
  precise. In the 1.0.0 round, all seven questions the system asked me were about
  evidence, not about code.
- **Independent audit is not optional.** A reviewer from a different vendor is the
  cheapest protection against blind spots that coder and reviewer would otherwise
  share.
- **Gates, not opinions, decide what merges.** Tests, coverage, accessibility, licences
  and reproducibility all run automatically. A human signs off at the end.

## Version 1.1.0

AirlockMD 1.1.0 was built on 22 and 23 December 2026 with **CADSS 6.6**, the next version
of the system. The specification grew from 193 to 208 clauses. Fifteen were new, and four
older ones were reopened, because saving back to a file needed a rule that 1.0.0 had
forbidden. Three automated checks of the specification found eleven blocking gaps before
any code was written. Eight runbooks followed.

| Check | Result |
|---|---|
| Automated tests | 4,510 passed across Chromium, Firefox and WebKit |
| Accessibility (axe) | 0 violations in all three engines |
| Reproducible build | Two clean builds produce identical files |
| Engine | Unchanged from 1.0.0, apart from its version number |

Version 1.1.0 was not published on its own; its changes are part of 1.2.0.

Automated tests can't operate a browser's real Open and Save windows, so I tested those by
hand in a real browser before release.

## Version 1.2.0

AirlockMD 1.2.0 was built on 24 and 25 December 2026, also with CADSS 6.6. The specification
grew to 219 clauses: eleven new ones for the dark appearance and contrast themes, and one
reopened for the new wording in the status bar. The automated check of the specification found
one blocking gap before any code was written. Seven runbooks followed.

| Check | Result |
|---|---|
| Automated tests | 4,720 passed across Chromium, Firefox and WebKit |
| Accessibility (axe) | 0 violations in all three engines, in light and in dark |
| Reproducible build | Two clean builds produce identical files |
| Engine | Unchanged from 1.0.0, apart from its version number |

The most stubborn problem was not in the program. One test measures how fast typing is, and it
failed whenever two parts of the build ran their tests at the same time. With one at a time it
passes with room to spare.
