# logiqa

Reformatted subset of **[lucasmccabe/logiqa](https://huggingface.co/datasets/lucasmccabe/logiqa)** for the
TLM / AdaptEval test-time-learning benchmark.

- **Upstream source:** https://huggingface.co/datasets/lucasmccabe/logiqa (split `train`)
- **License:** see upstream (LogiQA) — this is a derived subset; the upstream dataset's license applies.
- **Records:** 5000
- **Answer type / grading:** choice / MCQA (exact-match on the letter)
- **Format:** a JSON list of Alpaca-style records.

## Fields
- `instruction` — the prompt (for MCQA, the lettered options are included in the text)
- `input` — usually empty (retained for Alpaca-format compatibility)
- `output` — the target completion: the gold option letter (A–D)

## Provenance
Converted from the upstream HuggingFace dataset on 2026-06-23 as part of the TLM benchmark.
Sampled 5000 (seed 42). Built a multiple-choice prompt from `context`+`query`+`options`; `output` = the letter of `correct_option`. Fixes the original AdaptEval logiqa, which was mislabeled as a question-*generation* task.

This is a derivative reformatting for research/benchmarking — please cite the original
dataset authors.
