# kdho: a fairer error rate for Turkish speech recognition

**Saying "geldi" instead of "gelmedi" reverses the meaning. Saying "evlerden" instead of "evlerde" is a tiny slip. The standard metric (WER) counts both as the same mistake. KDHO doesn't.**

[![tests](https://github.com/yagmurtncr/kdho/actions/workflows/tests.yml/badge.svg)](https://github.com/yagmurtncr/kdho/actions/workflows/tests.yml)
[![PyPI](https://img.shields.io/pypi/v/kdho)](https://pypi.org/project/kdho/)
[![Hugging Face demo](https://img.shields.io/badge/%F0%9F%A4%97%20demo-yagmurtuncer%2Fkdho-yellow)](https://huggingface.co/spaces/yagmurtuncer/kdho)

**English** · [Türkçe](README.tr.md)

## What is this?

When a speech recognition system turns audio into text, we measure how wrong it is with the **word error rate (WER)**: every wrong word costs 1. That works for English, but Turkish builds words from a root plus a chain of suffixes, so a single word can be "almost right" or "completely wrong":

| Reference | System output | What happened | WER | KDHO |
|---|---|---|---|---|
| evlerde geldik | evlerden geldik | one case suffix differs | full error | **small error** (0.125) |
| ali eve geldi | ali eve gelmedi | meaning reversed (negation) | full error | **full error** (0.333) |
| bu kitapları ... | bu kitabı ... | same root, fewer suffixes | full error | **partial error** |

**KDHO** (*Kök ve Ek Duyarlı Hata Oranı*, Root- and Affix-Aware Error Rate) looks inside each wrong word: same root with different suffixes costs less, a different root or a flipped negation costs the full price. It is a drop-in replacement for WER, one `pip install` away, and it is also available in Hugging Face `evaluate`.

## How it works

```mermaid
flowchart LR
    A["Reference text<br/>+ system output"] --> B["Align words<br/>(like WER)"]
    B --> C{"Same word?"}
    C -- yes --> Z["cost 0"]
    C -- no --> D["Morphological analysis<br/>root + suffixes"]
    D --> E{"Different root,<br/>negation flip or<br/>unknown word?"}
    E -- yes --> F["cost 1<br/>(full error)"]
    E -- no --> G["cost λ · suffix distance<br/>(partial error)"]
    Z & F & G --> H["KDHO score<br/>0 ≤ KDHO ≤ WER"]
```

| Case | Cost |
|---|---|
| identical words | 0 |
| different roots | 1 |
| negation differs (*-mA*, *-(y)AmA*, *değil*) | 1 |
| either word cannot be analyzed | 1 |
| same root, affix difference | λ · d_M (normalized edit distance between affix tags, λ = 0.5) |

Deletions and insertions cost 1 and the cost is used inside the alignment, so **0 ≤ KDHO ≤ WER** always holds. All scores are error rates: **lower is better**.

## Does it match human judgment?

Tested on a balanced Turkish test set (7 sources × 743 utterances, 14 open ASR models):

```mermaid
xychart-beta
    title "Agreement with human meaning-change ratings (Spearman ρ, higher is better)"
    x-axis ["WER", "KDHO"]
    y-axis "Spearman ρ" 0 --> 1
    bar [0.75, 0.83]
```

```mermaid
xychart-beta
    title "Negation error ranked above a similar-looking suffix error (% of 72,800 outputs)"
    x-axis ["CER", "KDHO"]
    y-axis "%" 0 --> 100
    bar [67, 97]
```

- KDHO agrees with human ratings of how much the meaning changed better than WER (ρ 0.83 vs 0.75, 48 pairs).
- On negation errors, KDHO matches the ordering of 3 independent human raters 78 % of the time, CER 52 %.
- Across 72,800 system outputs, KDHO ranks a negation error above a character-matched suffix error 97 % of the time, CER 67 %.

## Try it

**In the browser:** [huggingface.co/spaces/yagmurtuncer/kdho](https://huggingface.co/spaces/yagmurtuncer/kdho), type a reference and a system output, see the score and the explanation.

**In Python:**

```bash
pip install kdho
```

```python
import kdho

kdho.kdho("ali eve geldi", "ali eve gelmedi")     # 0.333  negation flip → full error
kdho.kdho("evlerde geldik", "evlerden geldik")    # 0.125  one case suffix wrong → partial error

kdho.score(references, hypotheses)                # corpus level
# {'kdho': 0.113, 'wer': 0.128, 'cer': 0.070, 'n_sentences': 5200, 'n_ref_words': 61234}

kdho.score(references, hypotheses, verbalize_numbers=True, return_details=True)
# digits spelled out on both sides (48 → kırk sekiz); 'ops' counts equal/affix/root/negation/oov/deletion/insertion

for step in kdho.explain("bu kitapları yarın okumayacağım", "bu kitabı yarın okuyacağım").steps:
    print(step)
# ('equal', 'bu', 'bu', 0.0)
# ('affix', 'kitapları', 'kitabı', 0.25)
# ('equal', 'yarın', 'yarın', 0.0)
# ('negation', 'okumayacağım', 'okuyacağım', 1.0)
```

**With Hugging Face `evaluate`:** `evaluate.load("yagmurtuncer/kdho")`

**On the command line:**

```bash
kdho explain "ali eve geldi" "ali eve gelmedi"
kdho score --ref refs.txt --hyp hyps.txt --numbers --details         # one sentence per line
kdho score --jsonl outputs.jsonl --ref-key ref_norm --hyp-key hyp_norm
```

<details>
<summary><b>Options</b></summary>

| Argument | Default | Meaning |
|---|---|---|
| `lam` | 0.5 | scale of the partial affix cost (0 = ignore affix errors, 1 = proportional full cost) |
| `normalize` | True | NFC, Turkish lowercasing (I→ı, İ→i), punctuation removal; word-internal apostrophes (*Ankara'ya*) kept |
| `verbalize_numbers` | False | spell out digits in Turkish: *%50* → *yüzde elli*, *1990'da* → *bin dokuz yüz doksanda* |
| `return_details` | False | add operation counts by type |

Helpers: `kdho.normalize_text`, `kdho.turkish_lower`, `kdho.verbalize_numbers`, `kdho.number_to_words`, `kdho.substitution_cost`, `kdho.analyze`.
</details>

<details>
<summary><b>Notes</b></summary>

- Morphological analysis uses [Zeyrek](https://github.com/obulat/zeyrek) 0.1.3 (pinned). `kdho` fixes three issues of that version at import time: history-dependent analyses, a fake `Unk` analysis for unknown words, and unstable candidate order. Results are deterministic.
- Analysis is context-free; spelling variants (*olacak/olucak*) and synonyms count as full errors.
- The first call downloads NLTK's `punkt` tokenizer if it is missing. If that fails (offline, proxy), `kdho` raises a clear error instead of silently scoring every word as unanalyzable. Install it manually with `python -m nltk.downloader punkt punkt_tab`.
</details>

## Related

- [Turkish ASR Leaderboard](https://huggingface.co/spaces/yagmurtuncer/turkish-asr-leaderboard): open Turkish speech recognition models ranked with WER, CER and KDHO
- [TurkASR-Bench](https://huggingface.co/datasets/yagmurtuncer/turkasr-bench): the balanced test set used for validation

## Citation

```bibtex
@misc{kdho2026,
  title = {KDHO: A Root- and Affix-Aware Error Rate for Turkish Speech Recognition},
  year  = {2026},
  note  = {Under review}
}
```

License: Apache-2.0.
