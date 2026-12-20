# Contributing to Orqanta AI

Thanks for your interest in Orqanta AI — an ultra-lightweight foundation model for electric and petrol vehicles.

## Setup

```bash
git clone https://github.com/GANDHIKALASI/Orqanta-AI.git
cd Orqanta-AI
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .
```

For training work, also install the training requirements:

```bash
pip install -r requirements-train.txt
```

## Run the tests

```bash
python -m pytest tests/
```

Please run the tests before opening a pull request and mention the result in your PR description. If a test fails on a clean checkout, say so in the PR — that is useful information, not a blocker by itself.

## What to contribute

- **Bug fixes** — include a small reproduction (command, input, expected vs actual output).
- **Examples** — new runnable examples under `examples/` are welcome; keep them self-contained and note any model download they need.
- **Docs** — README clarifications, benchmark notes, and vehicle-domain explanations.
- **Model/data work** — for dataset or training changes, open an issue first describing the data source and licensing, so we can agree on the approach before you invest time.

## Pull request checklist

- One focused change per PR.
- Tests run (`python -m pytest tests/`) and result noted.
- No model weights, datasets, or secrets committed unless the change is explicitly about them and their license allows redistribution.
- If AI tools helped write the code or docs, say so in the PR description and confirm you verified the result yourself.

## Reporting bugs

Open an issue with: your OS and Python version, the exact command you ran, the full error output, and which model file you used. For wrong or unsafe vehicle answers, include the exact prompt and response — those reports directly improve the grounding data.
