# Threats Lurk in the Shadows: Abuse of Python Scope Resolution

> Companion repository of the thesis project *"Threats lurk in the shadows: an empirical analysis of abuse in Python scopes resolution"* — ATCNS course, Master's Degree in Cybersecurity, University of Padua.

**Author:** Denis Gasparollo (2104298)

---

## Overview

Supply chain attacks on package managers such as PyPI are increasingly common, and most existing detectors look at specific phases of a package's lifecycle (installation, import) or at specific traits such as typosquatting. This project explores a different angle: **abusing Python's name resolution (the LEGB rule) through *shadowing***.

A locally declared name (variable, function, method, class or import) hides an outer declaration of the same name. An attacker who can tamper with a package can therefore redefine a function *locally* inside another function that calls it. The malicious behavior stays confined to one scope, the globally defined function is untouched, and the rest of the package keeps working as expected.

```python
def sub_computation(a, b):          # legitimate, global
    return a ** b

def computation():
    def sub_computation(a, b):      # shadows the global one, only inside computation()
        ...                         # payload would live here
        return a ** b
    return 1 + sub_computation(2, 2)
```

This repository contains:

1. **LSD (LEGB Shadow Detector)**, a static analysis tool based on *scope graphs*, complemented by a YARA + AST heuristic engine for cases the scope graph alone cannot capture.
2. **An empirical study** of shadowing across the 50,000 most downloaded PyPI packages (2016–2025).
3. **Proof-of-concept scripts** showing the different shadowing techniques.
4. **A worked example** on the `pyjokes` package.
5. **LSD-Visualizer**, a browser extension to highlight shadowing lines in a package's git history.

## Key results

| Finding | Value |
|---|---|
| Packages with shadowing (top 50,000 of 2025) | **63.57%** |
| Trend, 2016 → 2025 | ~53% → ~63.5% (gradual, roughly linear) |
| Packages with local imports | 5,235 (**10.47%**) |
| Packages with nested functions | 6,321 (**12.64%**) |
| Strongest correlation with a complexity metric | scope nesting level (Pearson r = 0.321, Kendall τ = 0.270) |

Shadowing is widespread and the constructs needed to hide an attack in it (local imports, nested functions) are common in real code, so its mere presence is **not** evidence of malice. It should be treated as one additional signal in security-oriented static analysis. The thesis also proposes a *capabilities–stealthiness* framework to compare variable, function/method and class shadowing.

## Research questions

- **RQ1** – How can shadowing be characterized?
- **RQ2** – How prevalent is shadowing in modern ecosystems?
- **RQ3** – To what extent do real-world Python packages exhibit the characteristics required to make shadowing-based attacks feasible?

## How LSD works

1. **Parsing** – the source is parsed into an AST with Python's built-in `ast` module.
2. **Scope graph construction** – in a single preorder traversal, scopes, declarations and references are collected (`def`, `async def`, `lambda`, `class`, list comprehensions and `except` handlers create scopes). The graph is stored as a dictionary of scopes with `decls`, `refs`, `parent` and `have_children`.
3. **Shadowing detection** – starting from the leaf scopes, each scope chain is walked up to the global scope, and duplicate identifiers across levels are found by set intersection. Scope chains are independent, so the detection can be parallelized.
4. **Heuristics** – eight rules cover edge cases that the scope graph misses:

   | # | Rule | Engine |
   |---|---|---|
   | 1–2 | `patch` decorator import / usage (`unittest.mock`) | YARA |
   | 3–4 | `contextmanager` import / usage | YARA |
   | 5 | Class method overwrite through name assignment | YARA |
   | 6 | `with` statement (combined with rules 3–4) | AST |
   | 7 | `eval` calls | AST |
   | 8 | `exec` calls | AST |

5. **Support detectors** – *local import* and *inner function* detection, used to assess attack feasibility (RQ3).

> **Note:** the heuristics and the detector were *not* numerically evaluated (no precision/recall). A formal evaluation against a manually validated benchmark is left as future work.

## Repository structure

```
.
├── src/
│   ├── classes/                  # LSD core
│   │   ├── detector.py           # Detector: shadowing, local import, inner function detection
│   │   ├── scope_graph.py        # Scope graph builder
│   │   ├── heuristic_engine.py   # Runs YARA + AST heuristics
│   │   ├── heuristics.py         # AST-based heuristics (with, eval, exec)
│   │   ├── heuristics/           # YARA rules (monkey-patching.yar)
│   │   ├── package_shadowing_history.py, file_shadowing_history.py,
│   │   │   gitlog_parser.py, lhdiff.py   # Shadowing history over a package's git log
│   │   └── detectorv2.py, scope_graphv2.py
│   ├── complexity/               # Complexity datasets (year-wise and bucket-wise) + analysis notebook
│   ├── history/                  # Shadowing history sampling/dataset scripts + analysis notebook
│   ├── utils/                    # Shared helpers
│   ├── data_extraction.py        # Runs LSD over the top-50k packages
│   └── temporal_dataset.py       # Additional package info (author, contributors, topics)
├── data/
│   ├── top packages/             # Top-50,000 package names per year (2016–2025)
│   ├── results/                  # LSD results per package, per year
│   └── complexity/               # Complexity metric datasets (CSV)
├── PoC/                          # Proof-of-concept shadowing techniques
├── example/                      # pyjokes example + local mock server
├── LSD-Visualizer/               # Browser extension + input builder
├── analysis.ipynb                # Main analysis notebook (figures and statistics)
├── requirements.txt
└── LICENSE
```

## Getting started

### Requirements

- Python 3.13 (the complexity scripts expect a `python3.13` virtual environment layout)
- `git` and network access to PyPI (for the data collection scripts)
- Dependencies from `requirements.txt` (notably `yara-python`, `radon`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `pipdeptree`)

```bash
git clone https://github.com/denisG99/ATCNS-Supply-Chain-Attack.git
cd ATCNS-Supply-Chain-Attack

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> `requirements.txt` is a full `pip freeze`, so it includes some platform-specific packages (e.g. `appnope`, macOS only). If installation fails on your OS, remove the offending line.

### Run LSD on a single file

Scripts use relative paths, so run them from `src/`:

```bash
cd src
python - <<'EOF'
from classes.detector import Detector

detector = Detector("../PoC/PoC_function.py", heuristic_path="./classes/heuristics")
shadowing, yara = detector.shadowing_detection()

print("Scope graph shadowing:", shadowing)
print("YARA matches:", [rule.rule for rule in yara])
EOF
```

Try it on the other files in [`PoC/`](PoC/) to see each technique:

| PoC | Technique |
|---|---|
| `PoC_function.py` | Function shadowed in a nested function |
| `PoC_recursion.py` | Recursive function shadowed locally |
| `PoC_import.py` | Local `import` shadowing a global import |
| `PoC_class.py` | Class method overwritten through variable swapping |
| `PoC_with.py` | Redefinition through `contextmanager` + `with` |
| `PoC_eval.py`, `PoC_exec.py` | Redefinition via `eval` / `exec` |
| `PoC_if.py`, `PoC_for.py`, `PoC_while.py` | Order-of-appearance cases (these statements do **not** create a new scope in Python) |

### Reproduce the empirical analysis

All commands run from the indicated folder.

```bash
# 1. Run LSD over the top-50k packages of each year (checkpointed: safe to interrupt and resume)
cd src
python data_extraction.py
```

This downloads each package (up to the version available in that year) into a temporary folder, analyzes every `.py` file, and writes `data/results/top50000_<year>.json` with, for each package: `local_import`, `inner_function`, `number_of_scopes`, `scope_chain_length`, `shadowing` and the result of each YARA rule.

```bash
# 2. Build the complexity datasets (LLoC, cyclomatic complexity, nesting, dependencies)
cd src/complexity
python dataset.py          # year-wise, 500 packages per year
python dataset_bucket.py   # bucket-wise, 25 buckets of 500 packages (2025)
```

```bash
# 3. Optional: shadowing history over the git log of a random sample of 400 packages
cd src/history
python sample_history.py
python dataset_builder.py
```

Finally, open [`analysis.ipynb`](analysis.ipynb) (and the notebooks in `src/complexity` and `src/history`) to reproduce the figures and correlation tables of the thesis. The data already provided in `data/` allows reproducing the analysis without re-running the (long) collection step.

> ⚠️ The data collection downloads tens of thousands of packages and can take a very long time. Run it in an isolated environment (virtual environment or container) and, ideally, on a disposable machine.

### `pyjokes` example

[`example/pyjokes/`](example/pyjokes/) contains the `pyjokes` package used in the thesis to illustrate the threat model, where `get_joke()` calls `get_jokes()`, and a local listener ([`example/server.py`](example/server.py)) that stands in for a command-and-control server on `localhost:9090`. It is intended only as a controlled demonstration for studying and testing detection.

### LSD-Visualizer (browser extension)

A Chrome (Manifest V3) extension that highlights the lines flagged by LSD while browsing a repository's history on [githistory.xyz](https://githistory.xyz).

1. Generate the input from LSD's history results:
   ```bash
   cd LSD-Visualizer
   # edit INPUT_FILE in input.py if needed (default: ./sample.json)
   python input.py
   ```
2. In Chrome, open `chrome://extensions`, enable *Developer mode* and *Load unpacked*, then select `LSD-Visualizer/extension`.
3. Open the repository on githistory.xyz, click the extension, paste the printed `{commit_hash: [lines]}` dictionary and press **Apply** (shortcut: `Ctrl+Shift+K`).

## Threat model and limitations

- The attacker has access to the target package's source and a way to deliver it to the victim (e.g. typosquatting).
- **No obfuscation** is assumed. This is a strong assumption: an attacker could evade static detection by obfuscating the payload.
- The payload runs only when the tampered function is called, so the attacker should target frequently used functions that call other functions internally.
- Static analysis alone cannot tell malicious shadowing from benign shadowing, which is extremely common.
- The approach currently targets Python only.

## Future work

- Dynamic analysis to decide whether a shadowing instance is actually malicious (and to relax the no-obfuscation assumption).
- Formal evaluation of LSD (precision, recall, false positives/negatives) on a manually validated benchmark of benign and malicious samples.
- Study whether AI-generated code is more prone to introduce shadowing.
- Generalization to other languages through language-independent AST/scope graph construction.

## Responsible use

This project is academic research on supply chain security and is meant to help defenders. The proof-of-concept code only prints messages and uses a localhost listener. Do not use these techniques against systems or packages you do not own or have explicit permission to test.

## License

Released under the [MIT License](LICENSE).
