# AI Usage Documentation

## 1. AI Tools Used
- **Google Gemini** 
- **claude**

## 2. Tasks Delegated to AI
- **Code & Analysis Support (Q1 & Q2):** Assisting with Python syntax for the neural spike simulations (Q1), data cleaning and parsing (Q2), and generating plots using `matplotlib` and `statsmodels`.
- **Review & Debugging:** Checking notebook completeness against the assignment requirements and troubleshooting code errors.
- **Documentation & File Formats:** Explaining the `.md` (Markdown) format and syntax (`#`, `**`, `-`), comparing file formats in VS Code (`.md` vs. `.ipynb` vs. `.docx`), and generating an initial outline for `AI_USAGE.md`.

## 3. Examples of Important AI-Generated Code or Suggestions
- **Q1 (Simulations & Validation):** Structuring the Gamma renewal and bursting neuron simulators with a 2 ms refractory period and burn-in window, along with the `assert`-based validation checks in Q1-C.
- **Q2 (Data Parsing & Analysis):** Writing the regular expression (`DEVICE_RE`) to parse the `Memory` column into `Storage type` and capacities, and structuring the stratified SSD analysis by RAM level.
- **Documentation & VS Code Workflow:** Providing a Markdown template structure for `AI_USAGE.md` and suggesting the built-in VS Code Markdown preview (`Ctrl+Shift+V` / Open Preview) to verify formatting before uploading to GitHub.

## 4. How I Verified the Results
- **Clean Environment Execution:** Ran **Restart Kernel and Run All Cells** in both notebooks to confirm end-to-end execution without errors and verified all figures were saved to `figures/`.
- **Q1 Verification:** Checked simulated outputs against theoretical expectations (long-run firing rates, KS tests, CV vs. theoretical formula, and reproducibility with fixed random seeds).
- **Q2 Verification:** Validated the OS mapping and `Storage type` parsing using automated `assert` checks and manual inspection of edge cases (such as dual-drive laptops).

## 5. Examples of AI Assumptions, Mistakes, or Suggestions I Challenged / Modified
- **Correcting a numerical discrepancy in Q2-E:** The initial summary text listed `7 Hybrid-storage laptops`, which I caught and corrected to `8` after cross-checking against the value counts table in Q2-B.
- **Clarifying the role of `.md` vs. `.ipynb`:** Initially questioned whether a `.md` file functions like a VS Code notebook (`.ipynb`). Through follow-up verification, confirmed that `.md` is strictly for static text documentation (without executable code cells or stored outputs), ensuring all executable analysis stayed in the `.ipynb` notebooks while documentation was placed in `README.md` and `AI_USAGE.md`.
- **Adapting the documentation template:** Modified the generic template provided by the AI so that every section reflects the actual tools, verification steps, and decisions made during the project rather than placeholder text.