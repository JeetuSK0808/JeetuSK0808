# Jeetu SK

Student researcher and open-source contributor, working across formal methods, ML
infrastructure, data tooling, and developer tools.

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
| [nxtg-ai/forge-orchestrator](https://github.com/nxtg-ai/forge-orchestrator/pull/152) | 168 | Cut truncated quality-gate output on a character boundary, so a test runner's check marks can't crash the gates. Shipped in v1.8.5 with credit in the release notes. Plus [#153](https://github.com/nxtg-ai/forge-orchestrator/pull/153), [#157](https://github.com/nxtg-ai/forge-orchestrator/pull/157) and [#158](https://github.com/nxtg-ai/forge-orchestrator/pull/158), clippy cleanups across the TUI and CLI tests. |
| [charmbracelet/x](https://github.com/charmbracelet/x/pull/1070) | 341 | Converted LSP incremental-sync positions to byte offsets in powernap, so edits on lines with non-ASCII text land in the right place. |
| [jsdelivr/globalping-probe](https://github.com/jsdelivr/globalping-probe/pull/442) | 223 | Computed MTR jitter the way mtr itself does, so the probe's jitter numbers match mtr's. |
| [taosdata/driver-go](https://github.com/taosdata/driver-go/pull/378) | 99 | Kept float query parameters exact when TDengine's Go driver interpolates them into SQL. |
| [orch8-io/engine](https://github.com/orch8-io/engine/pull/446) | 74 | Kept the local time when a `business_days_only` schedule skips a DST weekend. |
| [dynotx/liminal-orm](https://github.com/dynotx/liminal-orm/pull/287) | 59 | Fixed apostrophes in dropdown names breaking the generated revision files. |
| [healx/lig3dlens](https://github.com/healx/lig3dlens/pull/35) | 52 | Marked exactly one center per k-means cluster, the member nearest its centroid. |
| [ing-systems/queue-file](https://github.com/ing-systems/queue-file/pull/26) | 37 | Wrote the shrunk file length to the header when clearing the queue. |
| [8monkey-ai/hebo-gateway](https://github.com/8monkey-ai/hebo-gateway/pull/298) | 27 | Left cached tokens out of `input_tokens` on the Anthropic-style `/messages` endpoint, so prompt-cache usage isn't counted twice. |
| [getyourguide/dataframe-expectations](https://github.com/getyourguide/dataframe-expectations/pull/132) | 13 | Matched substrings literally on pandas and Polars, so regex characters in an expected substring don't change the check. |
| [Iterable/api-client](https://github.com/Iterable/api-client/pull/30) | — | Read zone-less date strings as UTC, so they don't shift with the local time zone. |
| [finmars-platform/finmars-core](https://github.com/finmars-platform/finmars-core/pull/206) | — | Used QuantLib's ActualActual (ISDA) for ACT/ACT ISDA accruals and coupons, with correct leap-year handling. |
| [VoidenHQ/voiden](https://github.com/VoidenHQ/voiden/pull/682) | — | Stripped only matching quotes from `.env` values, so an unmatched quote in a value is preserved. |
| [raws-labs/srig-python](https://github.com/raws-labs/srig-python/pull/2) | — | Kept bytes past the requested count in the serial read buffer, and ([#3](https://github.com/raws-labs/srig-python/pull/3)) decoded UTF-8 across serial-data frames. |
| [ix-infrastructure/Ix](https://github.com/ix-infrastructure/Ix/pull/1239) | 1.4k | Anchored CLI ignore patterns that contain a path separator before their last segment, so they no longer match paths too broadly. |
| [RailtownAI/railtracks](https://github.com/RailtownAI/railtracks/pull/1942) | 238 | Inlined local `$defs` references in a tool's JSON schema, so nested Pydantic models reach the tool schema the model sees. |

**[teorth/optimizationproblems](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3AJeetuSK0808) — 16 merged PRs** (401 ★). Terence Tao's
collaborative repository of open mathematical problems. My contributions are new and
consolidated results on **Ramsey multiplicity constants** (for K₄, K₅, K₆, with
certified upper bounds) and **off-diagonal Ramsey numbers** R(3,k) — including a new
lower bound R(3,37) ≥ 276 — plus a consistency checker for the repo's constants and
independent exact replays of other contributors' new bounds.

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
| [linedesk/linedesk](https://github.com/linedesk/linedesk/pull/304) | 40 | #304 — give the real closing time for businesses open past midnight or 24 hours |
| [laminlabs/lamindb](https://github.com/laminlabs/lamindb/pull/4116) | 434 | #4116 — find artifacts saved with the first-last content hash |
| [laminlabs/lamindb-setup](https://github.com/laminlabs/lamindb-setup/pull/1449) | — | #1449 — hash full file content to match the S3 ETag |
| [dedalus-labs/hollywood](https://github.com/dedalus-labs/hollywood/pull/143) | 18 | #143 — group negated comparisons in the expression engine |
| [arthur-ai/arthur-common](https://github.com/arthur-ai/arthur-common/pull/280) | — | #280 — keep labels containing "value" intact when binding columns |
| [oodle-ai/oodle-cli](https://github.com/oodle-ai/oodle-cli/pull/66) | — | #66 — keep the whole part of fractional day counts in relative times |
| [blindpaylabs/blindpay-cli](https://github.com/blindpaylabs/blindpay-cli/pull/29) | — | #29 — round fees to whole cents and basis points |
| [getprobo/mcpgen](https://github.com/getprobo/mcpgen/pull/7) | — | #7 — escape titles and descriptions in generated code |
| [mapped/action-vtl](https://github.com/mapped/action-vtl/pull/277) | — | #277 — check newer releases before adding the `latest` Docker tag |

## A few things I've built

- **[CLARA](https://github.com/JeetuSK0808/clara)** — a passive Certificate-Transparency
  monitor (open source, MIT) that flags look-alike domains impersonating charities while
  sorting legitimate local chapters aside.
- **[Mathlas](https://mathlas.vercel.app)** — a library of 1,000+ Lean-checked
  mathematical counterexamples.

---

*Contributions span the latter half of 2026 and are ongoing. Every link above is a
real, public pull request — merged where it says merged, open where it says open.*
