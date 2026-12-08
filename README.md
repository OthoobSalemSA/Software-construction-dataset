# Evaluating ChatGPT-Generated Code Comments Against Human-Written Comments

Complete Replication Package for **CCSW-325 (Software Construction)**, Department of Software Engineering, University of Jeddah.

## Repository Contents
- `Pilot-Testing/Pilot-Result.md`: Pilot study on three extra functions (`countOccurrencesOf`, `commonPrefix`, `strip_outer_brackets`) used to validate and freeze the prompt.
- `Java/Original/` and `Java/Generated/`: 15 stratified Java functions (5 Short, 5 Medium, 5 Long) from Spring Framework (9) and Google Guava (6), paired with ChatGPT-generated Javadocs (`Function_06_padStart.md` replaces the earlier pilot duplicate `countOccurrencesOf`).
- `python/Original/` and `python/Generated/`: 15 stratified Python functions (5 Short, 5 Medium, 5 Long) from the CodeSearchNet Python test split, paired with ChatGPT-generated docstrings.
- `Evaluation/All_30_Functions_Complete.xlsx`: Full 30-function blind evaluation workbook (60 paired 1–5 ratings, automatic averages, source key, claim-level factual correctness verification, and 5-category error analysis).
- `Evaluation/fig0_methodology_overview.png` .. `fig3_error_categories.png`: High-resolution report figures.

## Frozen Prompt
> You are an experienced software developer. Write a concise [Javadoc / docstring] comment for the following [Java / Python] function. Explain what it does, its parameters, and its return value. Do not repeat the code line by line. Return only the comment. Code: `<function>`

## Key Empirical Findings (n = 30 Functions, 60 Paired Evaluations)
- **Mean Quality (1–5):** Human (Accuracy 4.85, Clarity 4.52, Completeness 3.87) vs. ChatGPT (Accuracy 4.77, Clarity 4.87, Completeness 4.47).
- **Overall Preferences:** ChatGPT Better 32 (53.3%), Human Better 17 (28.3%), Tie 11 (18.3%).
- **Factual Verification:** ChatGPT produced 133 supported claims (94.3%), 0 contradicted claims, and 8 unverifiable helper-context claims (5.7%). One human Python docstring (`read`) contained an outdated contradicted claim that ChatGPT corrected.
