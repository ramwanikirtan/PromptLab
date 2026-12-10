<div align="center">

# 🧪 PromptLab

### A reproducible research platform for measuring how prompt engineering shapes AI-generated creative writing

*Eight prompting strategies · Multiple LLM families · A dual evaluation pipeline that pairs LLM-as-judge scoring with deterministic computational-stylistics metrics*

<br>

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-reference_impl.-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-research_prototype-8A2BE2)
![Thesis](https://img.shields.io/badge/BSc_thesis-University_of_Debrecen_2026-0B5FFF)

[Research Question](#-research-question) · [Key Findings](#-key-findings) · [Method](#-methodology) · [Architecture](#-system-architecture) · [Quick Start](#-quick-start) · [Reproducibility](#-reproducibility) · [Limitations](#-limitations--threats-to-validity) · [Roadmap](#-roadmap) · [Cite](#-citation)

</div>

---

## 📌 TL;DR

Large language models are statistically biased toward the *most probable* continuation, which is precisely the opposite of what creative writing rewards. **PromptLab** is the experimental instrument built for a BSc thesis at the University of Debrecen to ask a focused question: *how much of that gap can be closed through prompt design alone, and does the answer depend on the model?*

The platform runs any combination of **8 prompt strategies × multiple LLMs** on a fixed creative brief, then scores every output twice:

| Evaluation arm | What it captures | Reproducible? |
|---|---|---|
| 🧑‍⚖️ **LLM-as-judge** (5 rubric dimensions, 1–10) | Coherence, creativity, voice stability, style adherence, ending impact | Near-deterministic (judge at `temperature = 0`, JSON mode) |
| 📐 **Deterministic metrics** (no LLM involved) | Lexical diversity, style match, coherence proxies | Fully deterministic, identical on every run |

Using both arms matters because the literature shows LLM judges correlate poorly with expert human judgements of *creativity* specifically (Chakrabarty et al., 2024), while mathematical metrics alone only capture a narrow slice of writing quality.

---

## 🎯 Research Question

> **RQ.** To what extent does prompt strategy affect the measurable quality of LLM-generated short fiction, and is that effect consistent across model families?

**Sub-questions**

1. **RQ1:** Do structured, persona-based, example-based, and self-refinement prompts outperform a zero-shot baseline?
2. **RQ2:** Does the size of that improvement depend on the underlying model?
3. **RQ3:** Do subjective (LLM-judge) and objective (lexical) quality signals agree?

**Hypotheses drawn from prior work**

| # | Hypothesis | Grounding |
|---|---|---|
| H1 | Structured prompting improves narrative coherence over simple instructions | Suh et al. (2024); Wei et al. (2022) |
| H2 | Persona prompting shifts *surface* style more reliably than *deep* stylometric signature | Mikros (2025); Gero et al. (2022) |
| H3 | Prompt effectiveness varies across model families | Ismayilzada et al. (2024); Schulhoff et al. (2024) |
| H4 | Self-refinement raises lexical richness, but is not guaranteed to improve overall quality | Madaan et al. (2023); Huang et al. (2024) |

---

## 🔬 Key Findings

> Results below come from the primary experimental run: **one fixed story brief, GPT-4o-mini and Gemini 2.0 Flash, 8 variants, temperature 0.8**. They are best read as a *proof of the instrument working and a first signal*, not as general claims. See [Limitations](#-limitations--threats-to-validity).

### 1. Prompt strategy had a large effect on judged quality

```mermaid
xychart-beta
    title "LLM-as-judge average score (1-10) by prompt variant"
    x-axis ["V0 Zero-Shot", "V1", "V2", "V3 Persona"]
    y-axis "Average score" 5 --> 10
    bar [6.3, 7.5, 8.5, 8.6]
    bar [7.1, 8.3, 9.0, 9.0]
```

*First bar series: GPT-4o-mini. Second bar series: Gemini 2.0 Flash.*

| Variant | GPT-4o-mini | Gemini 2.0 Flash | Gap |
|---|:---:|:---:|:---:|
| V0 Zero-Shot (baseline) | 6.30 | 7.10 | +0.80 |
| V1 | 7.50 | 8.30 | +0.80 |
| V2 | 8.50 | 9.00 | +0.50 |
| V3 Persona (Ishiguro) | 8.60 | **9.00** | +0.40 |

- **GPT-4o-mini:** best variant improved on baseline by **+2.30 points (+36.5 %)**.
- **Gemini 2.0 Flash:** best variants improved on baseline by **+1.90 points (+26.8 %)**.
- The highest single-metric score in the study was **Creativity = 10**, from Persona × Gemini 2.0 Flash.

### 2. The model mattered too

Gemini 2.0 Flash outscored GPT-4o-mini on every variant tested, and the **gap was widest at the zero-shot baseline** (0.80) and narrowest under Persona (0.40). One reading is that stronger prompting narrows the distance between models; this is a hypothesis for follow-up, not a finding.

### 3. Objective and subjective signals broadly agreed

Deterministic lexical diversity showed a moderate positive association with judge scores. Self-refinement (V7), Persona (V3), and Visual-Grounded (V6) prompts all produced richer vocabulary distributions than the zero-shot baseline.

### 4. Consistent with the "surface vs. depth" literature

Persona prompting lifted creativity and tone, but voice consistency was high rather than uniformly best, in line with Mikros (2025): style imitation is stronger on the surface than in deep stylometric structure.

---

## 🧭 Methodology

### Experimental design

A controlled, factorial design. Everything is held constant except the factors under study.

| | |
|---|---|
| **Independent variables** | Prompt variant (8 levels) × model family |
| **Held constant** | Story idea, genre, style, POV, tone, target length, temperature, shared system preamble |
| **Story brief** | *"A time traveler repeatedly returns to the same night in Budapest and realises the city remembers him even when people do not."* |
| **Parameters** | Literary science fiction · dark, introspective, poetic · first person · melancholic · 900 words · `T = 0.8` |
| **Judge** | GPT-4o-mini, JSON mode, `T = 0` |

Every variant shares one `systemInstructions` preamble, so differences in output can be attributed to *how the task is framed* rather than to differences in baseline instructions.

### The eight prompt strategies

| ID | Strategy | Mechanism | Literature anchor |
|:--:|---|---|---|
| **V0** | Zero-Shot | Direct instruction; control condition | Brown et al., 2020 |
| **V1** | One-Shot | One exemplar paragraph | Brown et al., 2020 |
| **V2** | Few-Shot | Three stylistic opening lines | Brown et al., 2020; Mikros, 2025 |
| **V3** | Persona | Author identity (Kazuo Ishiguro) with reference quotations | Gero et al., 2022; Suh et al., 2024 |
| **V4** | Structured Outline | Hidden plan: opening image, tension, 3 beats, closing image | Wei et al., 2022 |
| **V5** | Decomposition | Three labelled sequential writing stages | Schulhoff et al., 2024 |
| **V6** | Visual-Grounded | Concrete scene anchor opens the narrative | Ward, 1994; Gero et al., 2022 |
| **V7** | Multi-Agent / Self-Refinement | Draft → rewrite with explicit revision criteria | Madaan et al., 2023 |

Full verbatim prompt texts are in **Appendix A.1** of the thesis.

### The dual evaluation pipeline

```mermaid
flowchart LR
    A[Story brief<br/>+ config] --> B[Prompt Engine<br/>V0 – V7]
    B --> C1[OpenAI<br/>GPT-4o-mini · GPT-3.5-turbo]
    B --> C2[Google<br/>Gemini 2.0 Flash]
    B --> C3[Hugging Face<br/>Llama-3.2-3B-Instruct]
    C1 --> D[Generated story]
    C2 --> D
    C3 --> D
    D --> E1[LLM-as-Judge<br/>5 rubric metrics]
    D --> E2[Deterministic metrics<br/>MSTTR + Yule's K]
    E1 --> F[Overall score<br/>mean of 6 metrics]
    E2 --> F
    F --> G[(Results store<br/>+ visual comparison)]

    style E1 fill:#fde8e8,stroke:#d33
    style E2 fill:#e6f4ea,stroke:#2a8
    style F fill:#e8eefc,stroke:#36c
```

**Arm 1: LLM-as-judge.** Five dimensions, each 1–10, with a rationale: *Coherence · Creativity · Character Consistency · Style Adherence · Ending Impact* (rubric in Appendix A.2). Method grounded in Zheng et al. (2023) and Gu et al. (2024), with position-bias concerns from Shi et al. (2024) acknowledged.

**Arm 2: deterministic metrics.** Pure functions of the text, no model in the loop:

| Category | Metric | Definition | Why it is included |
|---|---|---|---|
| Lexical diversity | **TTR** | `\|V\| / N` | Simple baseline; length-sensitive |
| | **MSTTR** | Mean TTR over 100-word segments | Corrects TTR length bias |
| | **Yule's K** | `10⁴ · (Σfᵢ² − N) / N²` | Whole-distribution view; lower = richer |
| | **MTLD** | `N / factors`, forward + backward, threshold 0.72 | Most length-robust diversity measure |
| Style match | **TF cosine similarity** | cos between term-frequency vectors | Vocabulary alignment with a reference style |
| | **Stylometric distance** | Euclidean over sentence length, word length, TTR, punctuation | Stylistic fingerprint distance |
| Coherence | **Inter-sentence Jaccard** | `\|A∩B\| / \|A∪B\|` on adjacent sentences | Thematic continuity proxy |
| | **Flesch Reading Ease** | Classical readability formula | Prose accessibility proxy |

The main experiment loop folds **MSTTR + Yule's K** into a 0–10 *lexical diversity* score. The standalone **PromptEvaluation** module computes **all eight** metrics.

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph UI["Presentation layer · React + Tailwind"]
        L[Layout.tsx]
        F[StoryConfigForm.tsx]
        C[ComparisonPanel.tsx<br/>leaderboard · deep dive]
        S[SideBySidePanel.tsx<br/>head-to-head deltas]
        V[EvaluationCharts.tsx<br/>Radar · Grouped Bar · Leaderboard]
    end

    subgraph SVC["Services layer · TypeScript"]
        P[promptEngine.ts<br/>createPrompt · getJudgePrompt]
        O[openaiService.ts<br/>orchestration loop · lexical diversity]
        D[dbService.ts<br/>localStorage persistence]
    end

    subgraph EXT["External providers"]
        A1[OpenAI API]
        A2[Gemini API]
        A3[HF Inference Providers]
    end

    subgraph PE["PromptEvaluation · standalone"]
        H[evaluation.html + app.js<br/>Chart.js]
        PY[evaluate.py<br/>stdlib-only reference]
    end

    UI --> SVC
    P --> O
    O --> D
    O --> EXT
    PE -. cross-validates .- O

    style PE fill:#f3f0ff,stroke:#7c4dff
```

### Design decisions worth noting

- **Single source of truth for types.** `types.ts` defines `VariantId`, `ModelId`, and `EvaluationMetrics`; every service and component consumes the same shapes.
- **Fault-isolated experiment loop.** `runExperiment` iterates every model × variant pair; a failure in one pair is recorded and the rest continue.
- **Two independent implementations of the metrics.** The browser tool (JavaScript) and `evaluate.py` (Python standard library only) implement the same algorithms. Agreement between them is a built-in correctness check.
- **Versioned persistence.** `migrateRun` back-fills fields added in later versions so older saved experiments remain loadable.
- **Zero backend.** The entire platform is a static front end, which keeps setup friction close to zero for other researchers.

### Interface

| View | Purpose |
|---|---|
| **Run Experiment** | Configure brief, genre, style, POV, tone, length, temperature (0–2), deterministic mode (forces `T = 0`), models, and variants |
| **Results History** | Browse saved experiment sessions |
| **Compare Variants** | Side-by-side story reader with colour-coded metric deltas |
| **Deep Dive Explorer** | Leaderboard, radar chart, grouped metric chart, and full judge rationale |
| **Open Manual Evaluation** | Launches the standalone, LLM-free PromptEvaluation module |

<!-- Add screenshots here, e.g.:
<p align="center">
  <img src="docs/images/run-experiment.png" width="48%" />
  <img src="docs/images/leaderboard.png" width="48%" />
</p>
<p align="center">
  <img src="docs/images/evaluation-charts.png" width="48%" />
  <img src="docs/images/score-heatmap.png" width="48%" />
</p>
-->

---

## 🚀 Quick Start

**Prerequisites:** Node.js 18+ and API keys for the providers you want to test.

```bash
# 1. Clone
git clone https://github.com/ramwanikirtan/PromptLab.git
cd PromptLab

# 2. Install
npm install

# 3. Configure keys (local only, never commit this file)
cat > .env.local << 'EOF'
OPENAI_API_KEY=sk-...
GOOGLE_API_KEY=...
HUGGINGFACE_API_KEY=hf_...
EOF

# 4. Run
npm run dev        # http://localhost:3000
```

**Standalone, LLM-free evaluation** (no API keys needed)

```bash
# Browser tool: open from the sidebar, or directly at
#   http://localhost:3000/PromptEvaluation/evaluation.html

# Python reference implementation (standard library only)
python PromptEvaluation/evaluate.py
```

**Production build:** `npm run build` produces static files deployable to Vercel or Netlify.

> ⚠️ **Security note.** Keys are injected into the browser bundle at build time and the OpenAI client runs with `dangerouslyAllowBrowser`. This is appropriate for a local research tool and **not** for a public deployment. For anything hosted, move provider calls behind a thin server-side proxy.

---

## ♻️ Reproducibility

Reproducibility is a first-class design goal, since commercial models change without notice (Chen et al., 2023).

| Mechanism | Detail |
|---|---|
| Fixed experimental brief | All parameters held constant across conditions |
| Deterministic mode | One checkbox forces `temperature = 0` for generation |
| Judge pinned | Judge runs at `T = 0` in JSON mode with a published rubric (Appendix A.2) |
| Model-free metrics | MSTTR, Yule's K, MTLD, TF-cosine, stylometric distance, Jaccard, Flesch depend only on the text |
| Cross-language verification | JS and Python implementations should agree on identical input |
| Persisted raw outputs | Each run stores the prompt, story, scores, and judge rationale |
| Published prompts | Verbatim prompt texts for all 8 variants in the thesis appendix |

**Recommended practice when extending the study:** record the exact model identifier and date for each run, and repeat each condition several times to estimate variance.

---

## ⚠️ Limitations & Threats to Validity

Being explicit about what the data can and cannot support:

| Threat | Description | Mitigation / next step |
|---|---|---|
| **Single prompt brief** | One topic and genre; no evidence yet for other forms | Add a brief set across genres |
| **Single run per cell** | No variance estimates or significance testing; sampling at `T = 0.8` is stochastic | Repeat *n* ≥ 5 per cell; report CIs |
| **Judge bias** | LLM judges show position, verbosity, and self-preference biases; weak agreement with experts on creativity | Add a second judge family; human rating subset |
| **Judge = generator family** | GPT-4o-mini both writes and judges some outputs | Use a judge from an independent family |
| **Partial model coverage** | Primary run covers 2 of 4 integrated models (GPT-3.5-turbo and Llama-3.2-3B pending) | Complete the full matrix |
| **Length confound** | Lexical metrics interact with output length even after MSTTR/MTLD | Report length-matched comparisons |
| **Metric validity** | Lexical diversity is a proxy for richness, not for literary quality | Treat as one signal, never as ground truth |

---

## 🗺 Roadmap

- [ ] Complete the 4-model matrix (GPT-3.5-turbo, Llama-3.2-3B) and add a 70B-class model to test **prompt strategy × model scale**
- [ ] Repeated trials with confidence intervals and non-parametric significance tests
- [ ] Multi-judge ensemble with agreement statistics (e.g., Krippendorff's α)
- [ ] Human annotation sub-study to calibrate the judge
- [ ] Torrance-style creativity checklist as an additional rubric (Chakrabarty et al., 2024)
- [ ] Additional genres: poetry, screenplay, dialogue
- [ ] Prompt version control and shareable experiment configs
- [ ] Server-side proxy for safe public hosting
- [ ] Automated prompt optimisation loops (search over prompt space, scored by the dual pipeline)

---

## 📚 Selected References

1. Vaswani et al. (2017). *Attention Is All You Need.* NeurIPS.
2. Brown et al. (2020). *Language Models are Few-Shot Learners.* NeurIPS.
3. Wei et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in LLMs.* NeurIPS.
4. Schulhoff et al. (2024). *The Prompt Report.* arXiv:2406.06608.
5. Zheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS.
6. Chakrabarty et al. (2024). *Art or Artifice? LLMs and the False Promise of Creativity.* CHI.
7. Ismayilzada et al. (2024). *Evaluating Creative Short Story Generation in Humans and LLMs.* arXiv:2411.02316.
8. Madaan et al. (2023). *Self-Refine.* NeurIPS.
9. Huang et al. (2024). *Large Language Models Cannot Self-Correct Reasoning Yet.* ICLR.
10. Peeperkorn et al. (2024). *Is Temperature the Creativity Parameter of LLMs?* ICCC.

The complete bibliography (38 entries) is in the thesis.

---

## 📄 Citation

```bibtex
@thesis{ramwani2026promptlab,
  author  = {Ramwani, Kirtan},
  title   = {Prompt Optimisation for Enhancing AI-Generated Creative Writing with Large Language Models},
  school  = {University of Debrecen, Faculty of Informatics},
  year    = {2026},
  type    = {BSc thesis}
}
```

---

## 🙏 Acknowledgements

Developed at the **Department of Data Science and Visualization, Faculty of Informatics, University of Debrecen**, under the supervision of **Dr. Gergő Bogácsovics**.

## 👤 Author

**Kirtan Ramwani** · Computer Science BSc · [GitHub @ramwanikirtan](https://github.com/ramwanikirtan)

## 📝 License

Add a `LICENSE` file (MIT is a common choice for research tooling) and state it here.
