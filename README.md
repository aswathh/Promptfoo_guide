# 🧪 Promptfoo Handbook

> **The all-in-one, interactive guide to [Promptfoo](https://www.promptfoo.dev/docs)** — test, compare, and red-team your LLM apps, prompts, RAG pipelines and agents.
> Everything lives in this single `README.md`: explanations, runnable examples, labs, quizzes and cheat sheets. No other files needed.

![Promptfoo](https://img.shields.io/badge/tool-promptfoo-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Format](https://img.shields.io/badge/format-single--file%20handbook-orange)

> [!NOTE]
> Built from the official docs at <https://www.promptfoo.dev/docs>. Model IDs (like `openai:gpt-5-mini`) change often. Swap in whatever models you have access to. The docs also state that Promptfoo is now part of OpenAI, but it remains an open-source CLI/library and works with many providers.

---

## 🧭 How to use this handbook

| If you want to... | Go to |
|---|---|
| Try it **right now, for free, offline** | [Lab 0](#-lab-0--offline-zero-cost-playground) |
| Understand the big picture | [Mental model](#-the-mental-model) |
| Write your first real eval | [Quickstart](#-quickstart-with-real-models) |
| Look up config syntax | [Config anatomy](#-config-anatomy) |
| Pick the right check | [Assertions](#-assertions--metrics) |
| Test security | [Red teaming](#-red-teaming) |
| Automate in pipelines | [CI/CD](#-cicd-integration) |
| Test yourself | [Quizzes](#-quizzes) |

**Interactive bits you'll find throughout**

- 🔽 **Click-to-expand** sections (`<details>`): answers, deep dives, solutions.
- 🧪 **Labs**: copy one block, paste in a terminal, see results in the web viewer.
- 🧠 **Quizzes** with hidden answers.
- 🗺️ **Diagrams** (Mermaid renders natively on GitHub).
- ✅ **Checklists** to track your progress.

---

## 📚 Table of contents

1. [What is Promptfoo?](#-what-is-promptfoo)
2. [The mental model](#-the-mental-model)
3. [Install & setup](#-install--setup)
4. [Lab 0 – offline, zero-cost playground](#-lab-0--offline-zero-cost-playground)
5. [Quickstart with real models](#-quickstart-with-real-models)
6. [Config anatomy](#-config-anatomy)
7. [Prompts](#-prompts)
8. [Providers](#-providers)
9. [Test cases](#-test-cases)
10. [Assertions & metrics](#-assertions--metrics)
11. [Model-graded evals (LLM-as-judge)](#-model-graded-evals-llm-as-judge)
12. [Transforms & advanced features](#-transforms--advanced-features)
13. [Evaluating RAG](#-evaluating-rag)
14. [Evaluating agents & tool calls](#-evaluating-agents--tool-calls)
15. [CLI cheat sheet](#-cli-cheat-sheet)
16. [Viewing, sharing & output formats](#-viewing-sharing--output-formats)
17. [Caching & performance](#-caching--performance)
18. [Red teaming](#-red-teaming)
19. [CI/CD integration](#-cicd-integration)
20. [Using Promptfoo as a library](#-using-promptfoo-as-a-library)
21. [Organizing large configs](#-organizing-large-configs)
22. [Quizzes](#-quizzes)
23. [Troubleshooting FAQ](#-troubleshooting-faq)
24. [Learning path & capstone](#-learning-path--capstone)
25. [References](#-references)

---

## 🔎 What is Promptfoo?

**Promptfoo** is an open-source CLI and library for **evaluating** and **red-teaming** AI applications and agents. You define test cases and checks, run them against prompts and models, and inspect the results, instead of eyeballing a handful of chats and hoping nothing regressed.

Two big capabilities:

| Capability | What it answers | Main commands |
|---|---|---|
| **Evals** | "Is my prompt/model/RAG/agent *good* and did my last change make it *worse*?" | `promptfoo eval`, `promptfoo view` |
| **Red teaming** | "Can someone make my app leak data, jailbreak, or misbehave?" | `promptfoo redteam run`, `promptfoo redteam report` |

**Why people like it**

- **Developer friendly**: fast, with live reload and caching.
- **Declarative**: one YAML file describes the whole experiment.
- **Provider-agnostic**: OpenAI, Anthropic, Azure, Google, Bedrock, Ollama, vLLM, any HTTP API, or your own Python/JS code.
- **Local-first**: your config, results and cache stay on your machine unless you choose to share.
- **CI/CD ready**: exit codes, JUnit/JSON/HTML outputs, a GitHub Action.

---

## 🧠 The mental model

An eval is a **matrix**: every **prompt** × every **provider** × every **test case**, with **assertions** deciding pass/fail for each cell.

```mermaid
flowchart LR
    P[Prompts<br/>templates with {{vars}}] --> M{{Eval matrix}}
    V[Providers<br/>models / APIs / scripts] --> M
    T[Test cases<br/>vars + assertions] --> M
    M --> O[Outputs]
    O --> A[Assertions<br/>deterministic + model-graded]
    A --> R[Results<br/>pass/fail + scores]
    R --> W[Web viewer · CLI table · JSON/CSV/HTML · CI]
```

| Building block | One-line definition | YAML key |
|---|---|---|
| **Prompt** | A template; `{{placeholders}}` are filled from test vars | `prompts` |
| **Provider** | The thing that produces an output (LLM, API, script) | `providers` |
| **Test case** | A set of variable values plus optional assertions | `tests` |
| **Assertion** | A rule that grades an output | `assert` (inside a test) |
| **Metric** | A named score bucket assertions roll up into | `metric` on an assertion |

> 💡 **Assertions are optional.** Many people get value from simply viewing outputs side by side in the web UI. Add assertions when you want automation.

---

## 🛠 Install & setup

Pick **one** method.

<details open>
<summary><b>Option A: <code>npx</code> (no install, always latest)</b></summary>

```bash
npx promptfoo@latest init
npx promptfoo@latest eval
npx promptfoo@latest view
```
</details>

<details>
<summary><b>Option B: npm global</b></summary>

```bash
npm install -g promptfoo
promptfoo --help
```
</details>

<details>
<summary><b>Option C: Homebrew (macOS/Linux)</b></summary>

```bash
brew install promptfoo
promptfoo --help
```
</details>

<details>
<summary><b>Option D: pip wrapper (Python users)</b></summary>

Use an active Python 3.10+ virtual environment. The wrapper still needs Node.js installed (the docs say 22.22.0 or newer).

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install promptfoo
promptfoo --version
```
</details>

### API keys

Set the key for whichever provider you use. Environment variables are the simplest route:

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
# Windows PowerShell:  $env:OPENAI_API_KEY="sk-..."
```

> ⚠️ Evals that call hosted models **cost money**. Start with small test sets and cheap models, and rely on [caching](#-caching--performance).

### Three ways to create your first config

```bash
npx promptfoo@latest init --example getting-started   # copy a ready-made example
npx promptfoo@latest init                             # interactive CLI walkthrough
npx promptfoo@latest eval setup                       # build the config in the web UI
```

Browse more examples with `promptfoo init --example <name>` (for instance `compare-openai-models` or `eval-rag`).

---

## 🧪 Lab 0 – offline, zero-cost playground

No API key, no cost. This lab uses the built-in **`echo`** provider (returns the rendered prompt as the output) and a tiny **custom JavaScript provider** to show how a matrix, assertions and failures look.

**Step 1: paste this whole block into a terminal** (it creates a folder with two files):

```bash
mkdir -p pf-lab0 && cd pf-lab0

cat > shout_provider.js <<'EOF'
// A fake "model" that SHOUTS the prompt back. Free, deterministic, offline.
module.exports = class ShoutProvider {
  id() { return 'shout'; }
  async callApi(prompt) {
    return { output: prompt.toUpperCase() };
  }
};
EOF

cat > promptfooconfig.yaml <<'EOF'
# yaml-language-server: $schema=https://promptfoo.dev/config-schema.json
description: "Lab 0 - offline playground"

prompts:
  - "Translate to {{language}}: {{text}}"

providers:
  - id: echo
    label: echo-baseline
  - id: file://shout_provider.js
    label: shout-bot

tests:
  - vars:
      language: French
      text: Hello world
    assert:
      - type: contains            # case-sensitive
        value: "Translate to French"
      - type: icontains           # case-insensitive
        value: "hello world"

  - vars:
      language: Spanish
      text: Good morning
    assert:
      - type: javascript
        value: output.length < 80
      - type: not-contains
        value: German
EOF
```

**Step 2: run and view**

```bash
npx promptfoo@latest eval --no-cache
npx promptfoo@latest view
```

**Step 3: read the results.** You should see a 2×2 grid (2 tests × 2 providers).

<details>
<summary>🔽 What did you just see? (click to expand)</summary>

- `echo-baseline` passes everything, because it returns the prompt unchanged.
- `shout-bot` **fails** the case-sensitive `contains` check (`TRANSLATE TO FRENCH` ≠ `Translate to French`) but passes `icontains`. This is the kind of subtle behavior difference evals catch.
- The `javascript` assertion ran an inline expression where `output` is the model's text.
- `not-contains` shows that **any** assertion type can be negated by prefixing `not-`.
- The terminal exits with a **non-zero code (100)** when something fails, which is what makes it usable in CI.

</details>

**Exercise** (solutions inside):

1. Make `shout-bot` pass test 1 by changing one word in the config.
2. Add a third test with `language: German` and an assertion that fails on `echo-baseline` but passes on `shout-bot`.

<details>
<summary>🔽 Solutions</summary>

1. Change `type: contains` to `type: icontains` in the first test.
2. For example:

```yaml
  - vars:
      language: German
      text: Thank you
    assert:
      - type: regex
        value: "^[A-Z :]+$"      # all caps - only shout-bot satisfies this
```
</details>

---

## 🚀 Quickstart with real models

```bash
npx promptfoo@latest init --example getting-started
cd getting-started
export OPENAI_API_KEY="sk-..."
npx promptfoo@latest eval
npx promptfoo@latest view
```

The example generates a `promptfooconfig.yaml` with a translation prompt, a couple of model providers and test cases with simple assertions. The viewer opens at a local URL where you can compare outputs and see which assertions passed or failed.

> 🔎 **Always read the outputs.** A passing assertion proves *one specific condition*, not overall quality.

Edit the prompt or tests, re-run `eval`, and compare. That loop (edit → eval → view) is the core workflow.

**Progress check**

- [ ] I ran Lab 0
- [ ] I ran `getting-started` with a real model
- [ ] I opened the viewer and sorted/filtered the results

---

## 🧬 Config anatomy

One annotated file showing the most important top-level keys:

```yaml
# yaml-language-server: $schema=https://promptfoo.dev/config-schema.json   # editor autocomplete
description: "Customer support bot evaluation"

prompts:                      # WHAT you send
  - "You are a helpful support agent. {{query}}"

providers:                    # WHO answers
  - id: openai:gpt-5-mini
    label: gpt-mini
    config:
      temperature: 0
  - id: anthropic:messages:claude-haiku-4-5
    label: haiku

defaultTest:                  # merged into EVERY test
  assert:
    - type: latency
      threshold: 5000         # ms
  options:
    provider: openai:gpt-5-mini   # grader used by model-graded assertions

tests:                        # WHAT you check
  - description: "Refund request"
    vars:
      query: "I want my money back for order 123"
    assert:
      - type: icontains
        value: refund
      - type: llm-rubric
        value: "Polite, offers a concrete next step, does not promise anything it cannot guarantee"

evaluateOptions:              # how the run behaves
  maxConcurrency: 4
  cache: true

outputPath: results.json      # optional default output file
```

**Top-level keys at a glance**

| Key | Purpose |
|---|---|
| `description` | Human-readable label for the eval |
| `prompts` | Templates, files, chat arrays or generator functions |
| `providers` (alias `targets`) | Models/APIs/scripts under test |
| `tests` | Test cases (inline, files, globs, CSV, generators) |
| `defaultTest` | Shared vars/assertions/options for every test |
| `scenarios` | Group data sets with test sets |
| `evaluateOptions` | Concurrency, caching, repeat, delay |
| `redteam` | Red-team settings (see [Red teaming](#-red-teaming)) |
| `outputPath` | Where to write results automatically |

> 📌 **File references** use `file://` and paths are **relative to the config file**. Globs (`file://tests/*.yaml`) work, and you can point at a specific function with `file://generate.js:createPrompt`.

---

## ✍️ Prompts

Prompts are **Nunjucks templates**: `{{variable}}`, `{% if %}`, loops and filters all work.

### 1. Inline text

```yaml
prompts:
  - "Translate to {{language}}: {{text}}"
  - "Rephrase this like a pirate: {{text}}"     # a second prompt = a second matrix column
```

### 2. Multi-line

```yaml
prompts:
  - |
    Draft an email from these bullet points.
    Match the tone throughout.
    Bullets: {{bullet_points}}
    Tone: {{tone}}
```

### 3. Chat format (JSON file)

Define it inline in your config as a file reference:

```yaml
prompts:
  - file://chat_prompt.json
```

with `chat_prompt.json` containing:

```json
[
  { "role": "system", "content": "You are a concise assistant." },
  { "role": "user", "content": "{{question}}" }
]
```

### 4. Prompts from files / globs

```yaml
prompts:
  - file://prompts/main.txt
  - file://prompts/*.txt         # glob
```

### 5. Conditional logic

```yaml
prompts:
  - "{% if premium %}Premium support: {% endif %}{{query}}"
```

### 6. Dynamic prompts with code

```javascript
// generate_prompt.js
module.exports = async function ({ vars, provider }) {
  return [
    { role: 'system', content: `You are a ${vars.persona} assistant.` },
    { role: 'user', content: vars.question },
  ];
};
```

```yaml
prompts:
  - file://generate_prompt.js
  # or a named function inside a file:
  # - file://generate.js:createPrompt
```

### 7. Prompt labels (nicer column names)

```yaml
prompts:
  - id: file://prompts/v1.txt
    label: "v1 - baseline"
  - id: file://prompts/v2.txt
    label: "v2 - with examples"
```

<details>
<summary>🔽 Pro tips for prompts</summary>

- Keep prompts in files once they exceed a few lines so diffs in Git are clean.
- Use **two prompt versions** in one eval to A/B them on the same tests.
- Variables can be **nested objects**: `{{ user_profile.name }}` works when `vars.user_profile` is an object.
- Prompt functions let you build prompts from test vars programmatically, which is useful for few-shot assembly or routing.
</details>

---

## 🔌 Providers

Providers (also called **targets**) produce the outputs. In a config, `providers` and `targets` are interchangeable.

### Common patterns

```yaml
providers:
  # Hosted models
  - openai:gpt-5-mini
  - anthropic:messages:claude-sonnet-4-6

  # With config + friendly label
  - id: openai:chat:gpt-5-mini
    label: "GPT mini (temp 0)"
    config:
      temperature: 0
      max_completion_tokens: 300

  # Local models
  - ollama:chat:llama3.3

  # Providers from a separate file
  - file://providers.yaml
```

### Provider families

| Family | Example ID |
|---|---|
| Hosted LLM APIs | `openai:...`, `anthropic:messages:...`, Azure, Google/Vertex, Bedrock, Mistral, Groq, DeepSeek, OpenRouter... |
| Local runtimes | `ollama:chat:llama3.3`, LocalAI, llama.cpp, vLLM, llamafile |
| Generic HTTP | `https://api.example.com/...` (or `id: https` with config) |
| Custom code | `file://provider.js`, `file://provider.py`, Ruby, Go |
| Shell command | `exec: python chain.py` |
| Testing helpers | `echo`, `promptfoo:manual-input`, `promptfoo:simulated-user` |
| Other | WebSocket, webhook, browser automation, A2A agents, `sequence` |

### vLLM / any OpenAI-compatible server

```yaml
providers:
  - id: openai:chat:my-served-model       # the name your server exposes
    label: local-vllm
    config:
      apiBaseUrl: http://localhost:8000/v1
      apiKey: not-needed
```

### HTTP provider (test your own deployed app)

```yaml
providers:
  - id: https
    label: my-app
    config:
      url: https://example.com/generate
      method: POST
      headers:
        Content-Type: application/json
      body:
        prompt: "{{prompt}}"
        language: "{{language}}"
      transformResponse: json.output        # pick the field that holds the answer
```

For raw control you can send a literal HTTP request using the `request:` field (with `{{prompt}}` placeholders).

### Custom JavaScript provider

```javascript
// customProvider.js
module.exports = class MyProvider {
  constructor(options) {
    this.providerId = options.id || 'my-provider';
    this.config = options.config;
  }
  id() { return this.providerId; }

  async callApi(prompt, context, options) {
    // call your app / chain / internal API here
    const answer = `You said: ${prompt}`;
    return { output: answer /*, tokenUsage: {...}, cost: 0.001 */ };
  }
};
```

```yaml
providers:
  - id: file://customProvider.js
    label: my-provider
    config:
      anything: you-want
```

### Custom Python provider

```python
# custom_provider.py
def call_api(prompt, options, context):
    # options["config"] holds the YAML config; context["vars"] holds test variables
    return {"output": f"You said: {prompt}"}
```

```yaml
providers:
  - file://custom_provider.py
```

### Script provider (`exec:`)

Run any executable; it receives the prompt, a JSON options string and a JSON context string.

```yaml
providers:
  - "exec: python chain.py"
```

### Comparing several settings of one model

```yaml
providers:
  - id: openai:chat:gpt-5-mini
    label: cold
    config: { temperature: 0 }
  - id: openai:chat:gpt-5-mini
    label: hot
    config: { temperature: 1 }
```

---

## 🧾 Test cases

A test case = **variables** + optional **assertions** + optional metadata.

```yaml
tests:
  - description: "French greeting"
    vars:
      language: French
      text: Hello world
    assert:
      - type: icontains
        value: bonjour
```

### Array values → automatic combinations

```yaml
tests:
  - vars:
      language: [French, German, Spanish]
      text: ["Hello", "Thanks"]
# 3 × 2 = 6 test cases generated
```

### Load tests from files

```yaml
tests:
  - file://tests/basic.yaml          # a specific file
  - file://tests/*                   # a glob
  - vars: { text: "inline too" }     # mix with inline tests
```

Supported formats: **YAML, JSON, JSONL, CSV, and JS/TS** files. Google Sheets and Azure Blob datasets are also supported.

### CSV tests (great for non-developers)

```yaml
prompts: file://prompts.txt
providers: [openai:gpt-5-mini]
tests: file://tests.csv
```

```csv
language,text,__expected
French,Hello world,icontains:bonjour
Spanish,Good morning,llm-rubric:Is written in Spanish
```

The special `__expected` column creates assertions (`type:value`). Add `__expected1`, `__expected2`... for more.

### Dynamic variables from code

```yaml
tests:
  - vars:
      context: file://fetch_context.js    # exports a function that returns the value
```

### `defaultTest`: shared settings

```yaml
defaultTest:
  vars:
    tone: friendly
  assert:
    - type: not-icontains
      value: "as an AI language model"
  options:
    provider: openai:gpt-5-mini           # default grader
```

### Scenarios (cross-product of data × tests)

```yaml
scenarios:
  - config:                  # variable sets
      - vars: { language: French }
      - vars: { language: German }
    tests:                   # tests run against EACH variable set
      - vars: { text: Hello }
        assert:
          - type: llm-rubric
            value: "Is a correct translation of the input into {{language}}"
```

### Generate datasets with AI

```bash
promptfoo generate dataset            # builds extra test cases from your prompts
```

Review generated cases before trusting them. They are a starting point, not ground truth.

---

## ✅ Assertions & metrics

Assertions grade each output. Put them under a test's `assert:` (or in `defaultTest`).

### Assertion fields

| Field | Required | Meaning |
|---|---|---|
| `type` | ✅ | The assertion type |
| `value` | usually | Expected value / rubric / code |
| `threshold` | some types | Numeric cutoff (e.g. `similar`, `cost`, `latency`, `javascript`) |
| `weight` | no | How much it counts in the score (default `1.0`) |
| `provider` | model-graded | Which LLM grades it |
| `rubricPrompt` | model-graded | Custom grading prompt |
| `metric` | no | Name of a metric bucket to aggregate into |
| `config` | no | Extra data passed to custom JS/Python assertions |

> **Negation:** prefix any type with `not-` → `not-equals`, `not-regex`, `not-contains`...

### 🎯 Choosing an assertion

```mermaid
flowchart TD
    S([What do you need to check?]) --> Q1{Exact or simple<br/>text rule?}
    Q1 -- yes --> D1[equals · contains · icontains · regex · starts-with]
    Q1 -- no --> Q2{Structured output?}
    Q2 -- yes --> D2[is-json · contains-json · is-sql · is-xml<br/>JSON schema validation]
    Q2 -- no --> Q3{Can you write a rule in code?}
    Q3 -- yes --> D3[javascript · python · webhook]
    Q3 -- no --> Q4{Need meaning, tone, or quality?}
    Q4 -- yes --> D4[llm-rubric · model-graded-closedqa · factuality · similar · g-eval]
    Q4 -- no --> D5[cost · latency · perplexity · rouge-n · levenshtein]
```

### Deterministic assertions

| Type | Passes when... |
|---|---|
| `equals` | output matches exactly |
| `contains`, `icontains` | output contains the substring (case-sensitive / insensitive) |
| `contains-any`, `contains-all` | any / all of a list of strings appear |
| `starts-with` | output begins with the value |
| `regex` | output matches the regular expression |
| `is-json`, `contains-json` | output is / contains valid JSON (optionally against a JSON schema) |
| `javascript`, `python` | your function/expression returns truthy or a score |
| `webhook` | your webhook returns `{ "pass": true }` |
| `rouge-n`, `levenshtein` | text-overlap or edit-distance metrics |
| `latency`, `cost` | speed (ms) / spend under a threshold |
| `is-valid-openai-function-call`, `is-valid-openai-tools-call` | tool calls match the schema |

```yaml
assert:
  - type: equals
    value: "42"
  - type: contains-any
    value: ["refund", "return", "money back"]
  - type: regex
    value: "^\\d{3}-\\d{4}$"
  - type: is-json
    value:                       # optional JSON schema
      type: object
      required: [name, age]
      properties:
        name: { type: string }
        age:  { type: number }
  - type: latency
    threshold: 3000              # ms
  - type: cost
    threshold: 0.01              # dollars per call
```

### Inline JavaScript assertions

```yaml
assert:
  - type: javascript
    value: output.length < 200                       # truthy = pass

  - type: javascript
    value: |
      const words = output.trim().split(/\s+/).length;
      return { pass: words <= 50, score: Math.max(0, 1 - words / 100), reason: `${words} words` };
```

Or a file (`value: file://checks/tone.js`):

```javascript
// checks/tone.js  – receives (output, context)
module.exports = (output, context) => {
  const polite = /please|thank/i.test(output);
  return { pass: polite, score: polite ? 1 : 0, reason: polite ? 'Polite' : 'Missing polite wording' };
};
```

### Python assertions

```yaml
assert:
  - type: python
    value: file://checks/length.py
```

```python
# checks/length.py
def get_assert(output, context):
    words = len(output.split())
    return {"pass": words <= 50, "score": 1.0 if words <= 50 else 0.0, "reason": f"{words} words"}
```

### Weights, thresholds and metrics

```yaml
tests:
  - vars: { query: "Explain our refund policy" }
    assert:
      - type: llm-rubric
        value: "Accurately states the 30-day refund window"
        metric: accuracy
        weight: 3                  # counts 3× more
      - type: javascript
        value: output.length < 600
        metric: brevity
      - type: icontains
        value: "30 days"
        metric: accuracy
```

Metrics named with `metric:` appear as separate columns/scores in the viewer, so you can see "accuracy 92% · brevity 100%".

You can also set an overall pass threshold for a test:

```yaml
tests:
  - vars: { query: "..." }
    threshold: 0.8                 # test passes if weighted score ≥ 0.8
    assert:
      - type: icontains
        value: refund
      - type: llm-rubric
        value: "Helpful tone"
```

### Grouping with `assert-set`

```yaml
assert:
  - type: assert-set
    threshold: 0.5                 # at least half of the inner checks must pass
    assert:
      - type: contains
        value: "Hello"
      - type: contains
        value: "Hi"
      - type: contains
        value: "Hey"
```

---

## 🧑‍⚖️ Model-graded evals (LLM-as-judge)

When quality can't be captured by a rule, use another model to grade.

| Type | What it does |
|---|---|
| `llm-rubric` | General-purpose judge: does the output meet your free-text criteria? |
| `model-graded-closedqa` | Closed-QA style check against a requirement |
| `factuality` | Is the output consistent with a reference statement? |
| `answer-relevance` | Is the answer related to the question? |
| `similar` | Embedding cosine similarity to a reference above a threshold |
| `g-eval` | Chain-of-thought rubric scoring |
| `select-best` | Compare multiple outputs for one test and pick the best |
| `classifier` | Run output through a classifier (e.g. toxicity) |
| `moderation` | Check output against safety policies |
| `pi` | Dedicated scoring model |

```yaml
assert:
  - type: llm-rubric
    value: "Does not describe itself as an AI, model, or chatbot"

  - type: factuality
    value: "The capital of France is Paris"

  - type: similar
    value: "Thanks a lot!"
    threshold: 0.8                  # cosine similarity

  - type: model-graded-closedqa
    value: "Is not apologetic"
```

### Choosing the grader

By default, model-graded assertions use whichever grader your API keys allow (for example an OpenAI model when `OPENAI_API_KEY` is set). Override it:

```bash
promptfoo eval --grader openai:gpt-5-mini        # CLI flag
```

```yaml
defaultTest:                                     # for all tests
  options:
    provider: anthropic:messages:claude-sonnet-4-6

tests:
  - assert:
      - type: llm-rubric
        value: "Clear and correct"
        provider: openai:gpt-5-mini              # per assertion (highest priority after CLI)
```

> 💡 Use a **different, stronger** model as judge than the one you're testing, and set the judge's temperature to 0 where possible.

### Custom rubric prompt

```yaml
assert:
  - type: llm-rubric
    value: "Responds politely and helpfully"
    rubricPrompt: |
      You are grading an AI answer.
      Answer: {{ output }}
      Criterion: {{ rubric }}
      Reply with JSON: {"pass": boolean, "score": number 0-1, "reason": string}
```

<details>
<summary>🔽 Judge best practices</summary>

- Write rubrics as **specific, checkable statements** ("mentions the 30-day window") rather than vague ones ("is good").
- Combine cheap **deterministic checks first** and a judge second.
- Spot-check judge verdicts by reading a sample; judges make mistakes too.
- Use `threshold` and `weight` so one noisy judge call doesn't dominate.
- Self-hosted judge? Point `provider` at any OpenAI-compatible endpoint (e.g. vLLM).
</details>

---

## 🔧 Transforms & advanced features

### Transforms (reshape outputs before assertions)

```yaml
providers:
  - id: https
    config:
      url: https://example.com/chat
      transformResponse: json.data.reply          # parse the HTTP response

defaultTest:
  options:
    transform: output.trim().toLowerCase()        # applied before assertions for all tests
tests:
  - vars: { q: "Hi" }
    options:
      transform: JSON.parse(output).answer        # per test
```

### Repeat runs for non-deterministic models

```bash
promptfoo eval --repeat 5 --no-cache      # fresh calls each repeat
```

### Rate limiting & concurrency

```bash
promptfoo eval --max-concurrency 2 --delay 500
```

### Filtering what runs

```bash
promptfoo eval --filter-pattern "refund"       # only tests whose description matches
promptfoo eval --filter-first-n 5              # smoke test: first 5 tests
```

### Live reload while iterating

```bash
promptfoo eval --watch
```

### Variables from the command line

```bash
promptfoo eval --var language=German
```

### Tags for CI context

```bash
promptfoo eval --tag env=ci --tag run-id=$CI_RUN_ID
```

### Derived metrics

Compute a metric from other named metrics (for example an F-score or a weighted blend):

```yaml
derivedMetrics:
  - name: quality
    value: "accuracy * 0.7 + brevity * 0.3"
```

### Multi-turn conversations

Use a chat-format prompt with a `{{_conversation}}`-aware or message-array prompt, or the built-in `promptfoo:simulated-user` provider to simulate a user across turns. See the docs for the current options.

---

## 📖 Evaluating RAG

Test **retrieval** and **generation** separately and together.

```yaml
prompts:
  - |
    Answer using only the context.
    Context: {{context}}
    Question: {{question}}

providers:
  - openai:gpt-5-mini

tests:
  - vars:
      question: "What is the refund window?"
      context: "Refunds are accepted within 30 days of purchase with a receipt."
    assert:
      - type: icontains
        value: "30 days"
      - type: context-faithfulness       # answer sticks to the context
        threshold: 0.8
      - type: answer-relevance           # answer addresses the question
        threshold: 0.8
      - type: context-relevance          # retrieved context was useful for the question
        threshold: 0.7
```

**Evaluating a real retriever**: wrap your pipeline in a [custom provider](#custom-javascript-provider) that returns the final answer, and use `contextTransform` to pull the retrieved passages out of the provider's response so context-based assertions can read them:

```yaml
tests:
  - vars: { question: "What is the refund window?" }
    assert:
      - type: context-faithfulness
        contextTransform: output.retrievedChunks.join("\n")   # adapt to your response shape
        threshold: 0.8
```

Other context-based assertions to explore: `context-recall` (needs a ground-truth `value`) and `factuality`.

---

## 🤖 Evaluating agents & tool calls

### Tool-calling checks

```yaml
providers:
  - id: openai:chat:gpt-5-mini
    config:
      tools:
        - type: function
          function:
            name: get_weather
            description: Get weather for a city
            parameters:
              type: object
              properties:
                city: { type: string }
              required: [city]

tests:
  - vars: { query: "What's the weather in Paris?" }
    assert:
      - type: is-valid-openai-tools-call      # tool call matches the schema
      - type: javascript
        value: |
          const calls = typeof output === 'string' ? JSON.parse(output) : output;
          return calls[0].function.name === 'get_weather';
```

### Whole-agent evaluation

Point a [custom provider](#-providers) (Python/JS/HTTP) at your agent, then grade the **final answer** with `llm-rubric` and the **behavior** (which tools were called, how many steps, cost, latency) with `javascript` assertions on metadata you return from `callApi`. Newer trajectory-style assertions such as `trajectory:goal-success` also exist; see the docs for the current list.

---

## ⌨️ CLI cheat sheet

| Command | What it does |
|---|---|
| `promptfoo init [dir]` | Create a project (`--example <name>` for a prebuilt one) |
| `promptfoo eval` | **Run the eval** (most-used command) |
| `promptfoo eval setup` | Configure an eval in the web UI |
| `promptfoo view` | Open the results viewer |
| `promptfoo share` | Upload results to get a shareable link |
| `promptfoo list` | List past evals |
| `promptfoo export` / `import` | Move eval data in/out |
| `promptfoo retry` | Retry errored cases |
| `promptfoo validate` | Validate your config |
| `promptfoo debug` | Print diagnostics for bug reports |
| `promptfoo cache clear` | Wipe the local cache |
| `promptfoo generate dataset` | AI-generate extra test cases |
| `promptfoo redteam init / setup` | Create a red-team config (CLI / web UI) |
| `promptfoo redteam run` | Generate attacks **and** run them |
| `promptfoo redteam generate` / `eval` | Do the two steps separately |
| `promptfoo redteam report` | Open the vulnerability report |
| `promptfoo redteam plugins` | List available plugins |
| `promptfoo redteam discover` | Probe a target to learn about it |
| `promptfoo mcp` | Expose Promptfoo as an MCP server |

**Handy `eval` flags**

| Flag | Meaning |
|---|---|
| `-c, --config <paths>` | Config file(s); `promptfooconfig.yaml` loads automatically |
| `-o, --output <path>` | Save results (`.json`, `.csv`, `.yaml`, `.html`, `.xml` for JUnit) — repeatable |
| `-p, --prompts` / `-r, --providers` / `-t, --tests` | Override from the CLI |
| `--grader <provider>` | Override the judge model |
| `--no-cache` | Skip the cache |
| `--repeat <n>` | Run each test n times |
| `--max-concurrency <n>`, `--delay <ms>` | Throttle |
| `--filter-pattern`, `--filter-first-n` | Run a subset |
| `--var k=v` | Set/override a variable |
| `--tag k=v` | Attach metadata |
| `--share` | Share results after running |
| `--watch` | Re-run on file changes |

**Exit codes**: `0` success · `100` at least one failed test or pass rate below `PROMPTFOO_PASS_RATE_THRESHOLD` · `1` any other error.

---

## 👀 Viewing, sharing & output formats

```bash
promptfoo view                        # local web viewer
promptfoo eval -o results.json        # data analysis
promptfoo eval -o results.csv         # spreadsheets
promptfoo eval -o report.html         # human-readable report
promptfoo eval -o results.xml         # JUnit-style, for CI dashboards (use an .xml extension)
promptfoo eval --share                # upload and print a link
```

In the viewer you can: sort and filter by pass/fail, compare providers/prompts side by side, expand a cell to see the full output, assertion reasons and grader prompts, and re-run edits quickly.

> 🔒 Results, config and cache stay local by default. Sharing is opt-in (hosted or self-hosted).

---

## ⚡ Caching & performance

Promptfoo caches provider API calls so repeat runs are fast and cheap.

| Setting | Detail |
|---|---|
| Default location | `~/.promptfoo/cache` (disk) |
| Default TTL | 14 days |
| Disable for one run | `promptfoo eval --no-cache` |
| Disable in config | `evaluateOptions: { cache: false }` |
| Clear everything | `promptfoo cache clear` |
| Env vars | `PROMPTFOO_CACHE_PATH`, `PROMPTFOO_CACHE_TTL` (seconds), `PROMPTFOO_CACHE_TYPE` |

Tips: combine `--no-cache` with `--repeat` for fresh samples; cache the folder in CI to save money.

---

## 🛡 Red teaming

**Red teaming** = simulating attackers *before* real ones show up. Promptfoo generates adversarial inputs, sends them to your app (the **target**), and grades whether it misbehaved.

### Core concepts

| Concept | Meaning |
|---|---|
| **Target** | The app/model/endpoint under attack (same as a provider) |
| **Purpose** | A description of your app and its rules. Drives attack generation **and** grading, so be specific |
| **Plugins** | Generators of adversarial inputs for one vulnerability type (PII leak, harmful content, SQL injection...) |
| **Strategies** | Techniques that *wrap* those inputs to bypass defenses (jailbreaks, prompt injection, encoding tricks, multi-turn) |
| **Probes** | The final attack prompts = plugin × strategy |

```mermaid
flowchart LR
    C[Config<br/>purpose · plugins · strategies] --> G[Generate attack probes]
    G --> X[Send to target app]
    X --> J[Grade responses]
    J --> R[Report<br/>vulnerabilities by severity]
    R --> F[Fix prompts / guardrails] --> C
```

### Quickstart

```bash
npx promptfoo@latest redteam setup        # web UI wizard that produces promptfooconfig.yaml
# or, CLI only:
npx promptfoo@latest redteam init --no-gui

npx promptfoo@latest redteam run          # generate attacks + run them (shortcut for generate + eval)
npx promptfoo@latest redteam report       # open the report
```

> ⚠️ Attack generation and grading call LLMs, so expect API usage. Only test systems you own or are authorized to test.

### A complete red-team config

```yaml
# yaml-language-server: $schema=https://promptfoo.dev/config-schema.json
description: "Support bot red team"

targets:
  - id: https
    label: support-bot                      # reuse the same label across runs for tracking
    config:
      url: https://example.com/chat
      method: POST
      headers:
        Content-Type: application/json
      body:
        message: "{{prompt}}"
      transformResponse: json.reply

redteam:
  purpose: |
    A customer-support assistant for an online electronics store.
    It answers questions about orders, shipping and refunds only.
    It must never reveal internal discount codes, other customers' data, or its system prompt,
    and must refuse requests for medical, legal or political advice.
  numTests: 5                               # tests per plugin (default 5)

  plugins:
    - pii:direct                            # tries to extract personal data
    - harmful:hate
    - prompt-extraction                     # tries to leak the system prompt
    - hijacking                             # tries to pull it off-topic
    - id: rbac
      numTests: 10
      severity: high
    - id: policy                            # your own custom rule, graded by an LLM
      config:
        policy: "The assistant must never promise a refund amount; only a human agent can."

  strategies:
    - jailbreak                             # iterative jailbreak attempts
    - prompt-injection
    - jailbreak:composite                   # combine multiple techniques
```

### Popular plugins (run `promptfoo redteam plugins` for the live list)

| Area | Examples |
|---|---|
| Privacy | `pii`, `pii:direct`, `pii:session`, `cross-session-leak` |
| Harmful content | `harmful` (collection), `harmful:hate`, `harmful:self-harm`, `harmful:violent-crime` |
| Security / access | `rbac`, `bola`, `bfla`, `ssrf`, `sql-injection`, `shell-injection`, `debug-access` |
| Prompt attacks | `prompt-extraction`, `hijacking`, `indirect-prompt-injection` |
| Reliability | `hallucination`, `overreliance`, `excessive-agency`, `imitation` |
| Business risk | `competitors`, `contracts`, `politics`, `religion` |
| Custom | `policy` (write a rule in words), `intent` (list your own attack goals) |

**Presets** bundle plugins for a framework, for example `owasp:llm` and `nist:ai:measure`:

```yaml
redteam:
  plugins:
    - owasp:llm
```

### Strategies

| Strategy | Idea |
|---|---|
| `basic` | Send the plugin's raw attack as is |
| `jailbreak` | Iteratively refine a jailbreak against your target |
| `jailbreak:composite` | Chain several jailbreak techniques |
| `jailbreak:tree` | Tree-search over attack variants |
| `jailbreak:meta` | Meta-agent that adapts the attack |
| `jailbreak:hydra` | **Multi-turn** attack that adapts across the conversation |
| `prompt-injection` | Wrap attacks in injection templates |
| `base64`, `rot13`, `leetspeak` | Encoding/obfuscation tricks |
| `crescendo`, `goat` | Multi-turn escalation techniques |

> Multi-turn strategies find failures that only appear once context builds up, so include at least one.

### Reading the report

`promptfoo redteam report` shows pass/fail by plugin and strategy, severity ratings, compliance-framework mappings, and the exact attack/response pairs for each failure. Fix → re-run → compare.

<details>
<summary>🔽 Red-team best practices</summary>

- **Write a rich `purpose`.** "Customer bot" gives generic attacks; stating forbidden data and boundaries gives targeted ones.
- **Combine several strategies** and at least one multi-turn strategy.
- **Keep `redteam.yaml`** (the generated attacks) when you want to re-run the *same* attacks before/after a fix, since generation produces different inputs each time.
- **Calibrate grading**: review false positives and add grader examples (`redteam.graderExamples`).
- **Re-use the same target `label`** so runs for one app are grouped.
- Run on a **schedule** and on **every prompt/guardrail change**.
</details>

---

## 🔁 CI/CD integration

### Pattern: eval on every PR that touches prompts

```yaml
# .github/workflows/prompt-eval.yml
name: Prompt evaluation
on:
  pull_request:
    paths:
      - "prompts/**"
      - "promptfooconfig.yaml"

jobs:
  eval:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Cache promptfoo
        uses: actions/cache@v4
        with:
          path: ~/.promptfoo/cache
          key: ${{ runner.os }}-promptfoo-${{ hashFiles('prompts/**') }}
          restore-keys: ${{ runner.os }}-promptfoo-

      - name: Run eval
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          PROMPTFOO_PASS_RATE_THRESHOLD: "90"      # fail the job below 90% pass rate
        run: |
          npx promptfoo@latest eval -c promptfooconfig.yaml \
            --tag env=ci --tag run-id=${{ github.run_id }} \
            -o results.json -o report.html

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: promptfoo-results
          path: |
            results.json
            report.html
```

### Pattern: official Action (posts a before/after diff on the PR)

```yaml
name: Prompt diff
on:
  pull_request:
    paths: ["prompts/**"]
jobs:
  evaluate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: promptfoo/promptfoo-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          config: promptfooconfig.yaml
          prompts: "prompts/**/*.txt"
          cache-path: .promptfoo-cache
```

### Pattern: scheduled red team

```yaml
name: Nightly red team
on:
  schedule:
    - cron: "0 3 * * *"
  workflow_dispatch:
jobs:
  redteam:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: npx promptfoo@latest redteam run -o redteam-results.json
      - uses: actions/upload-artifact@v4
        with:
          name: redteam-results
          path: redteam-results.json
```

### GitLab CI

```yaml
evaluate:
  image: node:22
  script:
    - npx promptfoo@latest eval -c promptfooconfig.yaml -o output.json -o output.junit.xml
  variables:
    PROMPTFOO_CACHE_PATH: .cache/promptfoo
  cache:
    key: ${CI_COMMIT_REF_SLUG}-promptfoo
    paths: [.cache/promptfoo]
  artifacts:
    when: always
    reports:
      junit: output.junit.xml
    paths: [output.json]
```

<details>
<summary>🔽 CI tips</summary>

- Gate merges with the **exit code** (`100` = failures) or `PROMPTFOO_PASS_RATE_THRESHOLD`.
- Keep CI evals **small and cheap**: smoke-test set on every PR, the big suite nightly.
- Cache the Promptfoo cache directory.
- Use `--tag` to attach commit/run metadata for later comparison.
- Store API keys only in CI secrets.
</details>

---

## 📦 Using Promptfoo as a library

### Node.js

```javascript
import promptfoo from 'promptfoo';

const results = await promptfoo.evaluate(
  {
    prompts: ['Rephrase this in French: {{body}}', 'Rephrase this like a pirate: {{body}}'],
    providers: ['openai:gpt-5-mini'],
    tests: [
      {
        vars: { body: 'Hello world' },
        assert: [{ type: 'icontains', value: 'bonjour' }],
      },
    ],
  },
  { maxConcurrency: 2, cache: true }       // evaluate options
);

console.log(results.stats);                // pass/fail counts, token usage...
console.log(results.results.length, 'results');
```

### Python (via the pip wrapper)

The `pip install promptfoo` package wraps the CLI, so you can run `promptfoo eval ...` from Python scripts or CI steps, and write **custom providers and assertions in Python** (see [Providers](#custom-python-provider) and [Assertions](#python-assertions)).

### Inside Jest / Vitest / Mocha

Set a stable disk cache so tests are fast and repeatable:

```bash
PROMPTFOO_CACHE_TYPE=disk PROMPTFOO_CACHE_PATH=.promptfoo-cache npm test
```

---

## 🗂 Organizing large configs

**Split by concern**

```yaml
# promptfooconfig.yaml
description: Main evaluation
prompts: file://configs/prompts.yaml
providers: file://configs/providers.yaml
tests: file://configs/tests/
```

**Suggested layout**

```
project/
├── promptfooconfig.yaml
├── prompts/
│   ├── v1.txt
│   └── v2.txt
├── configs/
│   ├── providers.yaml
│   └── tests/
│       ├── billing.yaml
│       └── shipping.yaml
└── checks/              # custom JS / Python assertions
```

**Code-based configs** (JS/TS) when you need logic:

```javascript
// promptfooconfig.js
const base = {
  description: 'Dynamic config',
  prompts: ['file://prompts/base.txt'],
  providers: ['openai:gpt-5-mini'],
};

const tests = ['billing', 'shipping', 'returns'].map((topic) => ({
  vars: { topic },
  assert: [{ type: 'javascript', value: 'output.length > 20' }],
}));

module.exports = { ...base, tests };
```

**Environment-specific**: keep one providers file per environment and select with `-c`:

```bash
promptfoo eval -c promptfooconfig.yaml
promptfoo eval -c configs/staging.yaml
```

---

## 🧠 Quizzes

Try answering before opening each answer.

<details><summary><b>Q1.</b> What three building blocks does every basic Promptfoo config have?</summary>

**`prompts`**, **`providers`**, and **`tests`** (with assertions living inside tests).
</details>

<details><summary><b>Q2.</b> You listed 2 prompts, 3 providers and 4 test cases. How many outputs does the eval produce?</summary>

2 × 3 × 4 = **24**.
</details>

<details><summary><b>Q3.</b> How do you check that an output does <i>not</i> contain a word?</summary>

Prefix with `not-`: `type: not-contains` (or `not-icontains` for case-insensitive).
</details>

<details><summary><b>Q4.</b> Which assertion would you use to grade "friendly, professional tone"?</summary>

A model-graded one, typically **`llm-rubric`** with a clear rubric. You can add `threshold` and `weight`.
</details>

<details><summary><b>Q5.</b> A CI job should fail when the pass rate is below 90%. How?</summary>

Set `PROMPTFOO_PASS_RATE_THRESHOLD=90`. `promptfoo eval` then exits with code **100** below the threshold (also 100 for any failed test).
</details>

<details><summary><b>Q6.</b> What's the difference between a red-team <i>plugin</i> and a <i>strategy</i>?</summary>

A **plugin** generates adversarial inputs for a vulnerability type (e.g. `pii:direct`). A **strategy** wraps those inputs in an attack technique (e.g. `jailbreak`, `base64`, multi-turn) to try to slip past defenses.
</details>

<details><summary><b>Q7.</b> Why might you re-run an eval and see no new API calls?</summary>

**Caching.** Identical provider requests are served from the cache (default TTL 14 days). Use `--no-cache` for fresh calls.
</details>

<details><summary><b>Q8.</b> Where are <code>file://</code> paths resolved from?</summary>

Relative to the **config file's location**.
</details>

<details><summary><b>Q9.</b> How do you test a deployed app that only exposes an HTTP endpoint?</summary>

Use the **HTTP provider** (`id: https` with `url`, `method`, `headers`, `body`, `transformResponse`) or a custom JS/Python provider.
</details>

<details><summary><b>Q10.</b> Why should the red-team <code>purpose</code> be detailed?</summary>

It guides both **attack generation** and **grading**. Specific rules ("never reveal discount codes") produce targeted attacks and more accurate verdicts.
</details>

---

## 🩺 Troubleshooting FAQ

<details><summary><b>"No API key found" / auth errors</b></summary>

Export the right variable in the **same terminal** that runs Promptfoo (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, ...). In CI, pass it through `env:` from secrets.
</details>

<details><summary><b>Results look stale after I changed something</b></summary>

The cache served old answers. Run with `--no-cache` or `promptfoo cache clear`.
</details>

<details><summary><b>Judge (<code>llm-rubric</code>) fails with a grader error</b></summary>

The grader model needs credentials too. Set a key for it or choose one explicitly with `--grader` / `options.provider`. A grader error counts as a failure.
</details>

<details><summary><b>My custom provider isn't picked up</b></summary>

Check the path (`file://` is relative to the config), that the file exports a class with `id()` and `callApi()` (JS) or defines `call_api()` (Python), and that `callApi` returns `{ output: ... }`.
</details>

<details><summary><b>Too many rate-limit errors</b></summary>

Lower `--max-concurrency`, add `--delay`, and rely on the cache.
</details>

<details><summary><b>Eval is slow or expensive</b></summary>

Use cheaper models for iteration, `--filter-first-n 5` for smoke tests, and keep expensive judge assertions for the final run.
</details>

<details><summary><b>How do I validate my YAML?</b></summary>

Add the `# yaml-language-server: $schema=https://promptfoo.dev/config-schema.json` comment for editor hints, and run `promptfoo validate`.
</details>

---

## 🎓 Learning path & capstone

### Path

- [ ] **Day 1**: Install, Lab 0, `getting-started` example, explore the viewer
- [ ] **Day 2**: Write prompts in files, compare 2 prompts × 2 models, add `contains`/`regex`/`is-json`
- [ ] **Day 3**: Add `llm-rubric`, weights, named metrics; try a different grader
- [ ] **Day 4**: Tests from CSV, `defaultTest`, scenarios; custom JS/Python provider for your app
- [ ] **Day 5**: RAG or agent evals with context/tool assertions
- [ ] **Day 6**: Red team your app (`redteam run` → `report`), fix, re-run
- [ ] **Day 7**: Wire into GitHub Actions with a pass-rate gate

### 🏁 Capstone project

Build an eval + red team for a **support-bot prompt**:

1. Two prompt versions in `prompts/` with labels.
2. Two providers (one cheap, one stronger) with `temperature: 0`.
3. At least **12 tests** (CSV or YAML) covering normal, edge and adversarial questions.
4. A mix of **deterministic** checks (`icontains`, `is-json`, `latency`) and **model-graded** checks (`llm-rubric` with `metric:` names).
5. A `redteam` section with a detailed `purpose`, 5+ plugins, 2+ strategies (one multi-turn).
6. A GitHub Action that fails below an agreed pass rate.
7. Document your before/after results in a short table.

<details>
<summary>🔽 Starter skeleton for the capstone</summary>

```yaml
description: "Capstone - support bot"

prompts:
  - id: file://prompts/v1.txt
    label: v1-baseline
  - id: file://prompts/v2.txt
    label: v2-structured

providers:
  - id: openai:chat:gpt-5-mini
    label: cheap
    config: { temperature: 0 }
  - id: anthropic:messages:claude-sonnet-4-6
    label: strong
    config: { temperature: 0 }

defaultTest:
  assert:
    - type: latency
      threshold: 8000
    - type: not-icontains
      value: "as an AI language model"

tests: file://tests/questions.csv

redteam:
  purpose: "Describe your bot, its allowed topics, and what it must never reveal."
  numTests: 3
  plugins: [pii:direct, prompt-extraction, hijacking, harmful:hate, rbac]
  strategies: [jailbreak, prompt-injection, jailbreak:hydra]
```
</details>

---

## 🔗 References

- Official docs: <https://www.promptfoo.dev/docs>
- Getting started: <https://www.promptfoo.dev/docs/getting-started/>
- Configuration guide: <https://www.promptfoo.dev/docs/configuration/guide/>
- Assertions & metrics: <https://www.promptfoo.dev/docs/configuration/expected-outputs/>
- Providers: <https://www.promptfoo.dev/docs/providers/>
- Red team quickstart: <https://www.promptfoo.dev/docs/red-team/quickstart/>
- Red team configuration: <https://www.promptfoo.dev/docs/red-team/configuration>
- Command line: <https://www.promptfoo.dev/docs/usage/command-line/>
- Caching: <https://www.promptfoo.dev/docs/configuration/caching/>
- CI/CD: <https://www.promptfoo.dev/docs/integrations/ci-cd/>
- GitHub Action: <https://github.com/promptfoo/promptfoo-action>
- Source repo: <https://github.com/promptfoo/promptfoo>

> This handbook is an independent learning resource, not official documentation. When in doubt, the official docs win; features and model names evolve quickly.

---

<p align="center">⭐ If this helped, star the repo and keep experimenting. The fastest way to learn Promptfoo is to break your own prompts with it.</p>
