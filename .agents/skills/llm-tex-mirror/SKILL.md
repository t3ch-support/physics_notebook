---
name: llm-tex-mirror
description: >-
  Mirror assistant physics explanations and equations into llm.tex so the user
  can render and read formatted LaTeX in their editor instead of raw terminal
  math. Use whenever answering a physics question or checking reasoning in this
  repository.
---

# LLM LaTeX Mirror (`llm.tex`)

Write or append each physics explanation/feedback response to `llm.tex` at the repository root so the user can compile and view rendered equations in VS Code.

## Steps

1. **Ensure `llm.tex` exists:** If `llm.tex` does not exist, create it using the same `\documentclass` and math packages (`amsmath`, `amssymb`, etc.) as `main.tex`, with `\begin{document}` and `\end{document}`.
2. **Append the response before `\end{document}`:**
   - Add a brief `\subsection*{...}` (or `\paragraph*{...}`) heading identifying the exercise/topic (e.g., `1.9.4 Check: Pressure vs. Mean Free Path`).
   - Write the explanation and any math in proper LaTeX (`$...$`, `$$...$$`, `itemize`), keeping it concise and readable.
   - Do **not** include unrequested solution steps or spoilers (follow `AGENTS.md`).
3. **Keep `llm.tex` valid LaTeX:** Ensure every environment is closed and `\end{document}` remains at the end of the file.
