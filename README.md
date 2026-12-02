# Smart Writing Assistant

A GenAI writing tool with two modes: it turns a topic into a structured blog outline, or rewrites a rough message in any tone while keeping its meaning. It includes an evaluation script that scores outputs with an **LLM-as-judge** and checks outline structure automatically.

The goal of this project is to show that **prompt design, not just calling an API, decides output quality**. System prompts, few-shot examples and tuned temperature make the output consistent and usable without manual editing.

---

## Features

| Mode | What it does |
|---|---|
| **Blog Outline Generator** | Enter a topic and get a structured outline with a title, numbered sections and sub-points. |
| **Message Rewriter** | Paste a rough email or message, choose a tone (formal, casual, persuasive, concise, apologetic…), and get a rewrite that keeps the original meaning. |
| **Evaluation script** (`evaluate.py`) | Scores rewrites with an LLM-as-judge (tone match and meaning preservation, 1–5) and checks outlines for structure with rule-based checks. |

![Blog outline example](screenshots/blog-outline.png)

---

## How it works

### 1. System prompts
Each mode has its own system prompt that sets the model's role and output rules. The rewriter is told to **output only the rewritten message**, with no preamble or explanation. The outline generator is told to follow the example's format with no commentary.

### 2. Few-shot prompting
Instead of only describing the output I want, I show the model a worked example first. A sample request and a high-quality answer are inserted as a prior conversation turn before the real request:

- Outlines: `BLOG_OUTLINE_EXAMPLE_USER` / `BLOG_OUTLINE_EXAMPLE_ASSISTANT`
- Rewrites: `REWRITE_EXAMPLE_USER` / `REWRITE_EXAMPLE_ASSISTANT`

The model then copies that exact structure and style for the real input.

### 3. Temperature tuning
| Mode | Temperature | Why |
|---|---|---|
| Blog outline | 0.7 | Some creativity helps titles and section ideas |
| Message rewriter | 0.5 | Stays closer to the original meaning |
| Judge (evaluation) | 0 | Scoring should be as consistent as possible |

---

## Evaluation

Writing quality has no single right answer, so `evaluate.py` uses two complementary methods.

### 1. LLM-as-judge for rewrites
For each test message, the assistant generates a rewrite, then a **separate LLM call** (`judge_rewrite()`) scores it from 1 to 5 on:

- **tone_match:** does the rewrite genuinely match the requested tone?
- **meaning_preserved:** does it keep the original facts and intent, without adding or dropping information?

The judge returns strict JSON with both scores and a one-sentence reason.

### 2. Rule-based structure checks for outlines
`check_outline_structure()` runs cheap checks with no API call: does the outline have a title, at least 3 numbered sections, and sub-points?

### Results

Test set: **5 messages** (one each in formal, casual, persuasive, concise and apologetic tone) and **5 blog topics**.

| Metric | Result |
|---|---|
| Tone match (avg) | **5.0 / 5** |
| Meaning preservation (avg) | **4.6 / 5** |
| Outline structural compliance | **100%** (5/5 topics) |

![Evaluation results](screenshots/evaluation.png)

### What the evaluation caught
The meaning score was not perfect for a reason worth noting. In the **persuasive** rewrite, the model added claims about cost reduction and competitive advantage that were not in the original message. The judge scored it **3/5 on meaning preservation**, while every other tone scored 5/5. Persuasive tone pushes the model to "sell" harder, which can introduce made-up details.

### Limitations
- **Small test set:** 5 messages and 5 topics give a quick signal, not a statistically strong benchmark.
- **The judge is the same model that wrote the outputs,** so it may be biased in its own favour. A perfect 5.0 tone score suggests some leniency.
- **The structure checks are rough:** they count numbered lines and dashes, not the quality of the content.

---

## Tech stack

- **Python 3.10+**
- **Groq API**, model `openai/gpt-oss-120b`
- Command-line interface

---

## Setup

### 1. Create a virtual environment

Windows (PowerShell):
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

macOS / Linux:
```bash
python -m venv venv
source venv/bin/activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add your Groq API key
Get a free key from the [Groq console](https://console.groq.com/keys), then set it in the same terminal you'll run the app from.

Windows (PowerShell):
```powershell
$env:GROQ_API_KEY="gsk_..."
```

macOS / Linux:
```bash
export GROQ_API_KEY="gsk_..."
```

### 4. Run the assistant
```bash
python app.py
```
```
1. Generate a blog outline
2. Rewrite a message in a different tone
q. Quit
```

### 5. Run the evaluation
```bash
python evaluate.py
```

---

## Examples

### Blog outline
```
Enter a blog topic: Benefits of morning walks
```
```
Title: Step Into the Day: The Surprising Benefits of Morning Walks

1. Why Morning Walks Matter
   - Sets a positive tone for the entire day
   - Simple, low-cost way to boost health
   ...
2. Physical Health Benefits
   ...
3. Mental & Emotional Benefits
   ...
```

### Message rewrite
```
Enter target tone: formal
Paste the message to rewrite:
hey can you send me that report when u get a chance, kinda need it soon lol
```
The assistant returns a formal version of the same request, with no extra commentary.

---

## What didn't go as planned

- **The judge didn't always return clean JSON.** The model sometimes wrapped its JSON in ```` ```json ```` code fences, which broke `json.loads()`. I strip the fences with a regex before parsing, and skip a test case with a warning if parsing still fails.
- **Persuasive rewrites added made-up claims.** The evaluation showed the persuasive tone introducing details not in the original (meaning score 3/5). This is the clearest case where the system prompt's "preserve the original meaning" rule wasn't enough on its own.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ERROR: Set your GROQ_API_KEY` | The key isn't set in the current terminal. Set it again and run `python app.py` from that same terminal. |
| Output is empty or cut off | Retry the request. Free-tier responses can be incomplete under heavy load. |
| `could not parse judge response` warning | The judge returned malformed JSON for that case. It is skipped, and the averages use the remaining cases. |

---

## Next steps

- **Fix persuasive drift:** add a few-shot example for persuasive tone that persuades without adding new facts, then re-run the evaluation.
- **Bigger test set:** more messages per tone, and human spot-checks to calibrate the judge.
- **Use a different model as the judge,** to reduce self-evaluation bias.
- **Zero-shot vs few-shot comparison:** measure how much the few-shot examples actually improve scores.
- **Web interface:** a Streamlit front end for easier demos.

---

## What this project demonstrates

- Calling an LLM API
- Writing system prompts and few-shot examples
- Tuning temperature per task
- Evaluating generative output with an LLM-as-judge plus rule-based checks
- Reading evaluation results critically, including their limitations
