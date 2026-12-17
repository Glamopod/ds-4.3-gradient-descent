# CLAUDE.md

The user is a beginner in Python and data science. Explain everything in simple words.

## Command: "create a new teaching note from X"

When the user asks for a teaching note or teaching notebook from X (in any wording), follow all the rules below without asking for them again.

X can be:
- **a notebook or Python file:** explain its code step by step
- **a PDF, slides or text file:** explain its ideas, and add small code examples
- **a topic** (e.g. "linear regression"): build the lesson from scratch

If it is not clear what X is, ask one short question. Otherwise start right away.

### 1. File

- Read all of X first.
- Always create a new Jupyter notebook. Never change X or other existing files.
- Save it next to X as `<name of X>_teaching.ipynb`. For a topic, use `<topic>_teaching.ipynb` in the project folder.
- If that file already exists, ask before replacing it.

### 2. Language

- Short, plain sentences. Assume only basic Python and no higher maths.
- Explain every new word the first time it appears.
- Use an everyday comparison for each big idea.
- Never talk down to the reader.
- Write in English unless the user asks for another language.

### 3. Structure

1. What we want to do, and why, in plain words
2. The main idea with an everyday comparison
3. A tiny example with about 3 numbers, worked by hand
4. The same example in code, showing that it gives the same result
5. The real code or real data from X, step by step
6. What happens when you change the important settings
7. Summary, word list, common errors with fixes, and a mini quiz

Keep cells short, with one idea per cell. After each result, say what it means. Add a few small exercises, with solutions hidden in `<details>` blocks. Skip a step if it does not fit the topic.

### 4. Code

- Keep the function names, variable names and data from X, so both can be read side by side. If something differs, tell the reader.
- Comment almost every line in plain words. Explain long lines piece by piece in a table.
- Explain new Python syntax where it first appears.
- If there is randomness, set a seed so the results stay the same.
- Round printed numbers. No long printouts inside loops.
- Use the packages the project already has. Ask before adding a new one.

### 5. Charts

- Use a chart whenever a picture explains it better than words.
- Every chart has a title and axis labels, and a legend if it shows more than one thing.
- Colours: blue `#257de0` (main), orange `#f47230` (comparison), gray `#8a8a8a` (background).

### 6. Check before finishing

- Run the whole notebook from top to bottom and save it with its outputs:

  ```bash
  PYTHONUTF8=1 uv run --no-sync --with nbconvert python -m nbconvert --to notebook --execute --inplace <notebook>
  ```

- Run the exercise solutions too.
- Look at the charts, and compare every number and claim in the text with the real output.

### 7. Final message to the user

Keep it short and simple: link the new notebook, say what it teaches, which part matters most, and what to do next.

## Example

`1_gradient_descent_teaching.ipynb` was made from `1_gradient_descent.ipynb` with these rules. Use it as a model for style and level of detail.
