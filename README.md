# Python Programming & Data Science

A structured, hands-on learning journey from Python fundamentals to object-oriented programming, advanced Python, scientific computing, data analysis and machine learning.

**Learner:** Ramakrishna Kommineni

**Development environment:** Linux Mint | Python 3 | Git | Vim / Emacs / VS Code

**Repository:** [imramakrishnak/python-programming](https://github.com/imramakrishnak/python-programming)

## Learning objectives

- Understand Python syntax, execution, object references, memory management and the CPython runtime.
- Write maintainable, modular and object-oriented software.
- Build practical automation, testing and data-processing applications.
- Learn NumPy, pandas, visualization, probability, statistics and machine learning.
- Apply these skills to telecom testing, log analysis, performance monitoring and research using synthetic or public data.

## Learning roadmap

The suggested 28-week roadmap is flexible. Each topic will be practiced through runnable programs and documented exercises.

| Phase | Weeks | Topics | Practical project |
| --- | --- | --- | --- |
| 01 | 1–4 | Core Python | Command-line log analyzer |
| 02 | 5–8 | Object-oriented programming | Protocol test framework |
| 03 | 9–12 | Advanced Python and engineering | Concurrent test execution framework |
| 04 | 13–15 | NumPy and scientific computing | Transaction performance analysis |
| 05 | 16–19 | pandas and data analysis | Release-over-release regression report |
| 06 | 20–22 | Visualization and statistics | Performance dashboard |
| 07 | 23–26 | Data science and machine learning | Anomaly detector |
| 08 | 27–28 | Capstone | Telecom test intelligence and analytics platform |

### 01. Core Python

- [ ] 01. Installation, interpreter, first program and bytecode
- [ ] 02. Variables, data types, object references, mutability and memory
- [ ] 03. Arithmetic, comparison, logical, membership and bitwise operators
- [ ] 04. Conditional statements and loops
- [ ] 05. Strings, lists, tuples, sets and dictionaries
- [ ] 06. Functions, arguments, scope and recursion
- [ ] 07. Modules, packages, imports and entry points
- [ ] 08. File handling, exceptions, CSV and JSON
- [ ] Project: command-line log analyzer

### 02. Object-oriented programming

- [ ] 01. Classes, objects, constructors and instance attributes
- [ ] 02. Instance, class and static methods
- [ ] 03. Encapsulation, properties and abstraction
- [ ] 04. Inheritance, polymorphism and method overriding
- [ ] 05. Multiple inheritance, MRO and abstract base classes
- [ ] 06. Composition, dataclasses and special methods
- [ ] 07. SOLID principles and design patterns (Factory, Strategy, Observer, Adapter, Builder and Singleton trade-offs)
- [ ] Project: extensible protocol test framework

### 03. Advanced Python and software engineering

- [ ] 01. Comprehensions, iterators, generators and lazy evaluation
- [ ] 02. Lambda functions, closures, decorators and context managers
- [ ] 03. Type hints, regular expressions and logging
- [ ] 04. Multithreading, multiprocessing, async/await and the CPython GIL
- [ ] 05. Network sockets, HTTP APIs and database connectivity
- [ ] 06. Unit testing, pytest, fixtures and mocking
- [ ] 07. Debugging with pdb, profiling, benchmarking and memory optimization
- [ ] 08. Virtual environments, pip, pyproject.toml, packaging and dependency management
- [ ] 09. Interoperability with C and native libraries
- [ ] Project: concurrent test execution and reporting framework

### 04. NumPy and scientific computing

- [ ] 01. Python lists versus NumPy arrays, dtypes, shapes and dimensions
- [ ] 02. Indexing, slicing, views, copies and reshaping
- [ ] 03. Broadcasting, vectorization and universal functions
- [ ] 04. Aggregations, numerical operations and random sampling
- [ ] 05. Vectors, matrices and linear algebra
- [ ] 06. Memory layout, numerical precision and performance
- [ ] Project: analyze simulated telecom transaction metrics

### 05. pandas and data analysis

- [ ] 01. Series, DataFrames and data ingestion
- [ ] 02. Selection, filtering, indexing and sorting
- [ ] 03. Missing values, duplicates, data types and cleaning
- [ ] 04. GroupBy, aggregation, joins, merges and concatenation
- [ ] 05. Pivot tables, reshaping and time-series analysis
- [ ] 06. Chunked processing, memory optimization and export
- [ ] Project: automated release-over-release performance comparison

### 06. Data visualization and statistics

- [ ] 01. JupyterLab notebooks and reproducible exploration
- [ ] 02. Matplotlib, Seaborn and Plotly
- [ ] 03. Descriptive statistics, percentiles and distributions
- [ ] 04. Probability, sampling, correlation and covariance
- [ ] 05. Hypothesis testing, confidence intervals and SciPy
- [ ] 06. Exploratory data analysis and dashboard design
- [ ] Project: interactive telecom performance dashboard

### 07. Data science and machine learning

- [ ] 01. Data preprocessing, feature engineering and baselines
- [ ] 02. Train/validation/test splits, leakage prevention and evaluation metrics
- [ ] 03. Linear and logistic regression (selected algorithms from scratch)
- [ ] 04. Decision trees, random forests, k-nearest neighbors and SVMs
- [ ] 05. K-means clustering, PCA and anomaly detection
- [ ] 06. Scikit-learn pipelines, cross-validation and hyperparameter tuning
- [ ] 07. Model persistence, reproducibility and deployment fundamentals
- [ ] Project: machine learning-based performance anomaly detection

### 08. Capstone project

Build a Telecom Test Intelligence and Analytics Platform integrating:

- TTCN-3 test-result ingestion and validation
- Synthetic or public system metrics and log datasets
- NumPy and pandas data processing
- Throughput, latency percentiles, failure rates and release comparisons
- Baseline and machine learning-based performance anomaly detection
- Interactive visualization and automated reports
- Unit tests, documentation and reproducible runs

## Development environment

### 1. Install Python and Git on Linux Mint

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv git

python3 --version
git --version
```

### 2. Configure Git identity

```bash
git config --global user.email "93928324+imramakrishnak@users.noreply.github.com"
git config --global user.name "Ramakrishna Kommineni"

git config --global --get user.email
git config --global --get user.name
```

These settings identify local commits; GitHub authentication is separate. The global settings apply to all repositories for the current Linux user.

### 3. Clone this repository

```bash
mkdir -p ~/workspace/learning
cd ~/workspace/learning
git clone https://github.com/imramakrishnak/python-programming.git
cd python-programming
```

If already cloned, enter the existing repository and use `git pull --ff-only` instead.

### 4. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate

python --version
python -m pip --version
which python
```

Activate the environment when opening a new terminal. Run `deactivate` when finished. Do not commit `.venv/` or use pip with sudo.

Install additional libraries only when the corresponding learning phase begins, for example:

```bash
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyterlab plotly pytest
```

Later labs will include dependency files and reproducible installation instructions as needed.

## Planned repository layout

Folders will be added progressively as lessons are completed.

```text
python-programming/
├── README.md
├── .gitignore
├── 01-python-fundamentals/
│   ├── 01-hello-python/
│   │   ├── README.md
│   │   └── hello.py
│   └── 02-variables-and-data-types/
├── 02-object-oriented-programming/
├── 03-advanced-python/
├── 04-numpy/
├── 05-pandas/
├── 06-visualization-and-statistics/
├── 07-data-science-and-machine-learning/
└── 08-capstone-project/
```

Each lesson will be stored in a numbered directory and its README will record the objective, explanation, source code, execution commands, expected output, exercises, tests, errors encountered and lessons learned. Projects may include `src/`, `tests/`, `data/`, and dependency files when necessary.

## Study and commit workflow

1. Pull the latest changes before working.
2. Learn the concept and understand its internal behavior.
3. Write the program and run it on Linux Mint.
4. Complete the exercises and verify the expected results.
5. Document the lesson and mark its roadmap checkbox complete only after verification.
6. Review changes, commit and push.

Example workflow after creating the first lab:

```bash
git pull --ff-only
source .venv/bin/activate

python 01-python-fundamentals/01-hello-python/hello.py

git status
git add README.md 01-python-fundamentals/01-hello-python/
git diff --cached
git commit -m "feat: complete Python lesson 01 - hello world"
git push origin main
```

Use descriptive commits such as `feat: add list and dictionary exercises`, `fix: correct log parsing`, or `docs: update learning notes`.

## Repository hygiene

Before the first lab, create a `.gitignore` containing:

```gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.ipynb_checkpoints/
.coverage
htmlcov/
build/
dist/
*.egg-info/
.env
.env.*
```

Review the staged files before every push. This is a public repository: do not commit credentials, private or employer-owned code, customer/subscriber information, confidential logs or restricted datasets. Use synthetic or appropriately licensed public data.

## References

- [Python documentation](https://docs.python.org/3/)
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [NumPy documentation](https://numpy.org/doc/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [SciPy documentation](https://docs.scipy.org/doc/scipy/)
- [Scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [pytest documentation](https://docs.pytest.org/)
- [Pro Git](https://git-scm.com/book/en/v2)

## Current progress

- [ ] Set up the Linux Mint Python development environment.
- [ ] Start Phase 01, Lesson 01: Introduction to Python, first program and bytecode.
- [ ] Complete and commit each lesson before advancing.

All concepts and projects are planned unless explicitly marked complete.

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of the Python programming language, scientific computing, data analysis, and data science.
