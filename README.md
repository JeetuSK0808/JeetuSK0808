# Jeetu SK

Student researcher and open-source contributor, working across formal methods, ML
infrastructure, data tooling, and developer tools. I founded
[The Quintessential Gate](https://thequintessentialgate.vercel.app), a nonprofit that
measures — and helps fix — email-spoofing risk for charities.

Most of what I do shows up as pull requests to other people's projects. Here is the
real record, with status.

## Merged pull requests

Fixes that maintainers have reviewed and merged into their projects.

| Project | ★ | What I fixed |
|---|--:|---|
| [cvc5/cvc5](https://github.com/cvc5/cvc5/pull/13109) | 1.4k | A correctness bug in the finite-field split solver — it decoded wrapping bitsums into bits. (cvc5 is a widely used SMT theorem prover.) |
| [HarnessRouter](https://github.com/HarnessRouter/harnessrouter/pull/691) | 4.6k | Priced Gemini "thinking" tokens as output so cost accounting is correct. |
| [imgix/imgix.js](https://github.com/imgix/imgix.js/pull/464) | 961 | Encoded `ix-params` in `srcset` candidates so responsive-image URLs stay valid. |
| [insitro/redun](https://github.com/insitro/redun/pull/138) | 609 | Counted whole days when formatting time deltas in the workflow engine. |
| [Photoroom/datago](https://github.com/Photoroom/datago/pull/177) | 129 | Kept WebDataset files with compound extensions in the same sample. |
| [Stedi/jsonata-rs](https://github.com/Stedi/jsonata-rs/pull/197) | — | Counted `$substring`'s start index in characters, not bytes, when no length is given. |
| [Runware/runware-python](https://github.com/Runware/runware-python/pull/8) | — | Decoded streamed text incrementally so multi-byte characters split across chunks aren't corrupted. |
| [FastJVM/coga](https://github.com/FastJVM/coga/pull/1236) | — | Gave recurring firings that share a period bucket their own period keys. |
| [platformatic/kafka](https://github.com/platformatic/kafka/pull/549) | 433 | Wrote and read the message indexes in Confluent's Protobuf wire format, with a fallback for payloads in the old format. |
| [cloudquery/plugin-sdk-python](https://github.com/cloudquery/plugin-sdk-python/pull/438) | — | Passed plain values to Arrow for list columns, so one non-empty list no longer fails the whole table sync. |

**[teorth/optimizationproblems](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3AJeetuSK0808) — 13 merged PRs** (401 ★). Terence Tao's
collaborative repository of open mathematical problems. My contributions are new and
consolidated results on **Ramsey multiplicity constants** (for K₄, K₅, K₆, with
certified upper bounds) and **off-diagonal Ramsey numbers** R(3,k) — including a new
lower bound R(3,37) ≥ 276 — plus a consistency checker for the repo's constants.

## In review

Open pull requests awaiting maintainer review.

| Project | ★ | Pull request |
|---|--:|---|
| [luminal-ai/luminal](https://github.com/luminal-ai/luminal/pull/703) | 3.1k | #703 — fix `min`/`argmin` on integer tensors containing 0 or the minimum value |
| [materialsproject/matbench](https://github.com/materialsproject/matbench/pull/364) | 230 | #364 — a new materials-property benchmark submission |
| [stanford-centaur/pono](https://github.com/stanford-centaur/pono/pull/698) | 136 | #698 — encode Btor2 `saddo`/`smulo` correctly in the model checker |
| [mintlify/components](https://github.com/mintlify/components/pull/271) | 116 | #271 — keep indentation when copying highlighted code |
| [Qovery/qovery-cli](https://github.com/Qovery/qovery-cli/pull/815) | 85 | #815 — quote env values so Heroku-style imports round-trip |
| [CodSpeedHQ/codspeed-rust](https://github.com/CodSpeedHQ/codspeed-rust/pull/214) | 76 | #214 — divide walltime round-times as floats to keep sub-nanosecond precision |
| [dynotx/liminal-orm](https://github.com/dynotx/liminal-orm/pull/287) | 57 | #287 — fix apostrophes in dropdown names breaking generated files |
| [laminlabs/lamindb](https://github.com/laminlabs/lamindb/pull/4116) | 434 | #4116 — find artifacts saved with the first-last content hash |
| [laminlabs/lamindb-setup](https://github.com/laminlabs/lamindb-setup/pull/1449) | — | #1449 — hash full file content to match the S3 ETag |
| [dedalus-labs/hollywood](https://github.com/dedalus-labs/hollywood/pull/143) | 18 | #143 — group negated comparisons in the expression engine |
| [AxiomMath/axiom-lean-engine](https://github.com/AxiomMath/axiom-lean-engine/pull/12) | 192 | #12 — don't treat the prime in names like `h'` as a char literal |
| [arthur-ai/arthur-common](https://github.com/arthur-ai/arthur-common/pull/280) | — | #280 — keep labels containing "value" intact when binding columns |
| [oodle-ai/oodle-cli](https://github.com/oodle-ai/oodle-cli/pull/66) | — | #66 — keep the whole part of fractional day counts in relative times |
| [blindpaylabs/blindpay-cli](https://github.com/blindpaylabs/blindpay-cli/pull/29) | — | #29 — round fees to whole cents and basis points |
| [getprobo/mcpgen](https://github.com/getprobo/mcpgen/pull/7) | — | #7 — escape titles and descriptions in generated code |
| [mapped/action-vtl](https://github.com/mapped/action-vtl/pull/277) | — | #277 — check newer releases before adding the `latest` Docker tag |

## A few things I've built

- **[The Quintessential Gate](https://thequintessentialgate.vercel.app)** — a national
  study (303,444 U.S. nonprofits measured, 83% exposed to donor-impersonation fraud;
  [published open-access with a DOI](https://doi.org/10.5281/zenodo.23853297)) and a free
  one-record fix.
- **[CLARA](https://github.com/JeetuSK0808/clara)** — a passive Certificate-Transparency
  monitor (open source, MIT) that flags look-alike domains impersonating charities while
  sorting legitimate local chapters aside. Part of The Quintessential Gate.
- **[Mathlas](https://mathlas.vercel.app)** — a library of 1,000+ Lean-checked
  mathematical counterexamples.

---

*Contributions span the latter half of 2026 and are ongoing. Every link above is a
real, public pull request — merged where it says merged, open where it says open.*
