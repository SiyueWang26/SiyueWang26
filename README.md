# Wang Siyue

I work on **LLM agents for software engineering**. I’m interested in how agents find relevant code, choose tests and use their context budget.

## [TraceGuide](https://github.com/puffktenking-art/enhanced-mini-swe-agent) · Repository repair

Can a coding agent read less and still fix the issue? Our NLP course team built on [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) to guide the agent toward relevant symbols and tests while keeping terminal feedback available.

**My contributions**

- Added [confidence-aware code hints and limits on follow-up searches](https://github.com/puffktenking-art/enhanced-mini-swe-agent/commit/55e80e5d4db86181badf16016888279149dc70c5).
- Implemented [adaptive guidance and a four-way evaluation runner](https://github.com/puffktenking-art/enhanced-mini-swe-agent/commit/29c7f24857a2cc571ae9e0fb320709df83cb0efa), then added [ablation variants and tests](https://github.com/puffktenking-art/enhanced-mini-swe-agent/commit/e4aecf83fb4abcff37bc1e9b08691870b9ebc37c).
- Extended the [evaluation dashboard](https://github.com/puffktenking-art/enhanced-mini-swe-agent/commit/6a734b7460527b9031d53904a7f7c366b95c29bc) to compare model calls and token use alongside solved issues.

**Team results** · Same model (Muse Ember 1.1) and per-issue budget for both systems.

| SWE-bench | mini-SWE-agent | TraceGuide | Resource use vs. baseline |
| --- | ---: | ---: | --- |
| [Lite](https://github.com/puffktenking-art/enhanced-mini-swe-agent/blob/main/docs/results/Lite-Muse-300.csv) | 210 / 300 | **212 / 300** | ~30% fewer tokens |
| [Verified](https://github.com/puffktenking-art/enhanced-mini-swe-agent/blob/main/docs/results/Verified-Muse-%E6%B1%87%E6%80%BB.csv) | 402 / 500 | **398 / 500** | 19.9% lower estimated cost |

The trade-off depended on the benchmark. We solved two more issues on Lite and four fewer on Verified. On Lite, setup time also increased, so token savings didn’t translate into faster runs.

[Experiment notes (中文)](https://github.com/puffktenking-art/enhanced-mini-swe-agent/blob/main/docs/FINAL_RESULTS_ZH.md) · [My commits](https://github.com/puffktenking-art/enhanced-mini-swe-agent/commits/main/?author=SiyueWang26)
