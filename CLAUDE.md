# CLAUDE.md

## About me

- I already know the basics of programming. Don't explain variables, loops, functions or `if`.
- I am new to data science and its Python tools. Explain those simply (NumPy, pandas, Matplotlib, scikit-learn, maths formulas).

## When I say "create a new teaching note from X"

X can be a notebook, a file, a PDF or a topic.

1. Read X. Create a new notebook `<name of X>_teaching.ipynb`. Never change X.
2. Use short, simple sentences. Explain every new data science word.
3. Use this order: main idea with an everyday example -> tiny example with 3 numbers -> code -> real data -> summary.
4. Keep the same names and data as in X. Comment the important lines.
5. Use charts with a title and axis labels.
6. Add a few exercises with hidden solutions, and a short quiz at the end.
7. Run the whole notebook, and check that the text matches the results:
   `PYTHONUTF8=1 uv run --no-sync --with nbconvert python -m nbconvert --to notebook --execute --inplace <notebook>`

Style example: `1_gradient_descent_teaching.ipynb`
