# Contributing to Machine Learning GuideBook

Thank you for your interest in contributing! Contributions of all kinds are welcome — bug fixes, new content, improved explanations, better visualizations, or typo corrections.

---

## How to Contribute

### 1. Fork & Clone

```bash
git clone https://github.com/<your-username>/Machine-Learning-GuideBook.git
cd Machine-Learning-GuideBook
```

### 2. Create a Branch

Use a descriptive branch name:

```bash
git checkout -b feature/add-naive-bayes-notebook
git checkout -b fix/linear-regression-typo
```

### 3. Set Up Your Environment

```bash
python -m venv venv
source venv/bin/activate    # macOS/Linux
venv\Scripts\activate       # Windows

pip install -r requirements.txt
```

### 4. Make Your Changes

Follow the guidelines below, then commit:

```bash
git add .
git commit -m "Add Naive Bayes notebook with from-scratch implementation"
```

### 5. Push & Open a Pull Request

```bash
git push origin feature/add-naive-bayes-notebook
```

Then open a Pull Request on GitHub with a clear description of what you changed and why.

---

## Content Guidelines

### Notebook Structure

Each notebook should follow this structure:

1. **Introduction** — What is the algorithm? When should you use it?
2. **Mathematical Foundations** — Key equations, derivations, and intuition
3. **From-Scratch Implementation** — Implement using only NumPy
4. **Library Implementation** — Implement using scikit-learn (or equivalent)
5. **Visualization** — Plots to illustrate behavior and results
6. **Exercises** — 2–5 problems for the reader to solve

### Code Style

- Use clear variable names (no single-letter variables except loop indices)
- Add markdown cells to explain each code block
- Keep cells focused — one concept per cell when possible
- All plots must have titles, axis labels, and legends where applicable

### Writing Style

- Explain the "why" not just the "what"
- Define mathematical notation before using it
- Use consistent terminology throughout

---

## Types of Contributions Welcome

| Type | Examples |
|---|---|
| New notebooks | Naive Bayes, Neural Networks, Gradient Boosting |
| Improvements | Better explanations, more visualizations, cleaner code |
| Math sections | Deeper derivations, proofs, edge cases |
| Exercises | New problem sets with solutions |
| Bug fixes | Incorrect math, broken code, outdated APIs |
| Docs | README improvements, inline comments |

---

## Code of Conduct

Be respectful and constructive. This is a learning resource — all skill levels are welcome.

---

## Questions?

Open an [issue](https://github.com/Imaad18/Machine-Learning-GuideBook/issues) and tag it with `question`.
