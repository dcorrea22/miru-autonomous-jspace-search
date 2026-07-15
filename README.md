🌐 **English** · [Português](README.pt-BR.md)

# Miru — Autonomous J-space Search

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dcorrea22/miru-autonomous-jspace-search/blob/main/notebooks/miru_autonomous_jspace_search_colab.ipynb)

> Given a prompt and a desired answer, this project searches — **inside** a language model — for which internal concepts to swap so that the model produces that answer, and **proves the effect through a causal experiment**, not through assumption.

---

## The idea in 1 minute (for anyone)

When a language model reads the sentence *"The number of legs on the animal that spins webs is"*, it doesn't just store the words: **active concepts** form across its internal layers — something like "spider", "insect", "eight" — and they determine the final answer.

Recent research showed that these concepts can be **read midway through the computation**, as if you could peek at the model's mental draft before it speaks. The tool that performs this reading is called the **Jacobian lens**: it projects the internal state of any layer onto the vocabulary and shows, in words, what that state "is disposed to make the model say". This readable space is the **J-space**.

This project goes one step beyond reading: it **edits**. The notebook takes:

| Input | Example |
|---|---|
| `PROMPT` | `"Fact: The number of legs on the animal that spins webs is "` |
| `DESIRED` | `"6"` |

And then asks: *is there some swap of internal concepts — for instance, exchanging the coordinate of "spider" for that of "beetle" — that makes the model answer "6" instead of "8"?* The search tests thousands of candidate swaps, **one by one, on the real model**, until one passes every validation — or it keeps searching indefinitely, saving its progress.

**The project's golden rule:** no conclusion comes from passive reading. The J-space readout only *suggests* candidates; only the causal experiment (running the model with the intervention and observing the full answer) *confirms*.

---

## How it works

```mermaid
flowchart TD
    A["1 · Observe<br>Reads the prompt's J-space across layers<br>and lists the active source concepts"] --> B["2 · Propose<br>Generates vocabulary alternatives:<br>semantic neighbors, model neighbors,<br>global screening and fair enumeration"]
    B --> C["3 · Screen<br>A linear surrogate estimates the effect<br>of each swap before spending compute"]
    C --> D["4 · Intervene<br>Swaps the source↔target coordinates<br>only at prompt positions<br>and runs the real model"]
    D --> E{"5 · Validate<br>Does the whole answer equal the target?<br>Does it pass the guardrails (KL, positions,<br>no target leakage, 3/3 reproductions)?"}
    E -- "no" --> F["Expand the domain<br>more layers, more vocabulary,<br>more intensities, longer plans"]
    F --> A
    E -- "yes" --> G["6 · Report<br>Minimal plan + negative controls<br>+ coordinate audit<br>+ HTML and JSON report"]
```

### The details that matter

- **Surgical intervention.** The coordinate swap modifies only the 2D subspace spanned by the source and target concepts, only at prompt positions (never in the answer being generated), with a controlled intensity `α`.
- **No cheating.** Swapping anything directly for the desired answer would be trivial and would prove nothing. Targets that overlap the answer (`"6"`, `"six"`, prefixes…) are forbidden in the final plan — but that direct swap *is* executed as a **control**, for honest comparison in the report.
- **Persistent search.** There is no "partial success": either a whole answer equivalent to the target passes every validation, or the search continues — expanding layers, vocabulary and plan depth at each epoch. Interruptions save a checkpoint and the next run resumes where it stopped (on Colab, mount Google Drive so the checkpoint survives runtime recycling).
- **A report without overclaiming.** The result explicitly states that the route found is *one* route under the search budget — not the only one, nor "the explanation" of the model. Controls (source ablation, target addition, layers outside the workspace, leave-one-out) show how much each piece matters.

---

## Running it

The notebook is self-contained for **Google Colab with a GPU** (sized for a T4):

1. Open [`notebooks/miru_autonomous_jspace_search_colab.ipynb`](notebooks/miru_autonomous_jspace_search_colab.ipynb) in Colab (badge above).
2. Mount Google Drive (recommended — checkpoint persistence).
3. Edit **two lines**: `PROMPT` and `DESIRED`.
4. Run everything. The search runs until it validates an exact route; interrupt whenever you want and re-run to resume.

Outputs: an HTML report inside the notebook and a complete JSON artifact (`miru_autonomous_jspace_search_result.json`) with every tested plan, metrics, controls and audits — reproducible via pinned hashes of the model, the adapter and the library.

---

## Foundations and components

| Component | Role |
|---|---|
| [`jlens`](https://github.com/anthropics/jacobian-lens) (pinned commit) | Jacobian lens: transports activations from any layer into the final-layer basis and decodes them into vocabulary |
| [`returnmoe/jlens-adapters`](https://huggingface.co/returnmoe/jlens-adapters) (pinned revision) | Pre-fitted `J` matrices for the model, with provenance verified against the exact model revision |
| [`Qwen/Qwen3-0.6B`](https://huggingface.co/Qwen/Qwen3-0.6B) (pinned revision) | Target language model of the experiments |
| [`sentence-transformers`](https://sbert.net) | Proposes targets semantically close to the source concepts |
| `num2words` / `word2number` | Automatic equivalence between answer forms (`6` ≡ `six` ≡ `Six`) |

## Limits (read before drawing any conclusion)

- This is a **single-prompt** experiment: nothing here automatically generalizes to other prompts or models.
- The search may **never terminate**: no method guarantees that a route exists within the safe domain; in that case it keeps searching until manual intervention.
- Finding a route **assigns no meaning** to a coordinate and claims no unique mechanism — the report documents a reproducible causal effect, and nothing more.

## Credits

- **Research**: [*Verbalizable Representations Form a Global Workspace in Language Models*](https://transformer-circuits.pub/2026/workspace/index.html) (Anthropic, 2026) — the paper that introduces the Jacobian lens and the *probe swap* experiments this project turns into an end-to-end autonomous search.
- **[anthropics/jacobian-lens](https://github.com/anthropics/jacobian-lens)** (Apache-2.0) — reference implementation of the Jacobian lens (`jlens`), used at a pinned commit.
- **[returnmoe/jlens-adapters](https://huggingface.co/returnmoe/jlens-adapters)** (Unlicense) — pre-fitted J-Lens adapters produced with Miru Tracer, used at a pinned revision.
- **[Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B)** (Apache-2.0, Alibaba Cloud) — target model of the experiments.
- **[sentence-transformers](https://sbert.net)** (`paraphrase-multilingual-MiniLM-L12-v2`), **num2words** and **word2number** — semantic target proposals and numeric answer equivalence.
- **AI pair engineering**: the notebook was originally generated with **OpenAI Codex** and later reviewed, debugged, validated end-to-end (dependency audit, static analysis and live smoke tests of every search path) and documented with **Claude Fable 5** (Claude Code, Anthropic). All fixes and conclusions were verified by real execution.
