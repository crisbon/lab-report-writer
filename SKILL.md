---
name: lab-report-writer
description: Write or update a LaTeX laboratory report in a lab folder from the project criteria, sample report, lab manual, uncertainty guidance, and verified handwritten experimental data.
metadata:
  short-description: Write a verified LaTeX lab report
---

# Lab Report Writer

Use this skill when the user asks you to prepare a report for a folder such as `lab1`, `lab2`, or another corresponding lab directory. Work from the lab directory as the working directory. The report must be compilable with `latexmk --lualatex main.tex`.

## Source discovery

Before writing, inspect the project root and the selected lab folder.

- In the project root, read the report criteria PDF, sample report PDF, uncertainty-analysis slides, the template `main.tex`, and the template `appendix.tex`.
- In the selected lab folder, read the lab manual PDF and inspect the existing report files and assets.
- Treat the criteria and sample report as style and content requirements, while the manual defines the experiment and its apparatus.
- Extract the lab number from the folder name and the exact lab title from the lab manual. Do not invent a title.

Copy the root `main.tex` and `appendix.tex` into the lab folder when needed, preserving any user work already present. Modify the lab copy of `main.tex` so the cover page contains the correct lab number and exact title. Ensure the main file sources `intro.tex`, `setup.tex`, `results.tex`, `conclusion.tex`, and `appendix.tex` in that order.

## Delegated writing workflow

Use subagents for the section-writing work, in this order, and give each agent the relevant source material and the files produced by earlier stages:

1. Introduction: explain purpose, relevant theory, and objectives using the manual, criteria, and sample report.
2. Experimental setup: describe apparatus and procedure. Extract only the apparatus figure or diagram itself from the lab manual PDF, rather than inserting, rasterizing, or cropping an entire manual page. If the manual embeds the figure as an image, extract that embedded image directly; otherwise use a precise figure-region extraction. Save the extracted image in the lab folder, and include it with a caption and label. Keep the image legible and cite it in the text.
3. Results: use only the verified `datasheet.md` as the source of experimental values. Decide whether plots are needed from the experiment and data; if so, delegate a Python script that reads the raw values and writes reproducible plot files into the lab folder. Include units, tables, fitted quantities, and uncertainty analysis based on the project uncertainty slides.
4. Conclusions and discussion: interpret the measured results, compare them with theory or expected behavior, discuss uncertainty and limitations, and answer relevant discussion requirements from the criteria.
5. Appendix: copy the root `appendix.tex` into the lab folder and leave its content intact unless a path/include adjustment is required to attach the datasheet. Do not rewrite the appendix data.

Each section belongs in its own file: `intro.tex`, `setup.tex`, `results.tex`, `conclusion.tex`, and `appendix.tex`. Agents may edit only their assigned section and supporting assets/scripts, and must preserve the template's structure and existing user content.

## Handwritten data gate

Before writing results, delegate extraction of `datasheet.pdf` to a subagent. The subagent must create `datasheet.md` in the lab folder and transcribe only:

- values filled into blanks;
- values written in tables;
- table headers and their units.

Exclude names, student identifiers, signatures, margin notes, white-area annotations, and background questions. Preserve uncertain readings with an explicit `[unclear]` marker and identify the row or field; never silently guess.

After extraction, show the transcription to the user and request manual verification or corrections. Stop all dependent results writing until the user approves the transcription or supplies corrections. Once approved, treat `datasheet.md` as the sole source of experimental data. Do not re-read values from the PDF for later analysis.

## Report provenance and authorship

The finished report must read as a normal student laboratory report and must not expose the production workflow. In report prose, captions, footnotes, labels, or visible metadata:

- do not say that an apparatus image came from or was extracted from the lab manual;
- do not say that measurements came from `datasheet.md` or any other intermediate file;
- do not mention transcription, handwriting extraction, subagents, AI, prompts, or the report-writing process;
- do not include computer filenames or paths.

Use ordinary scientific wording such as "the apparatus" and "the measured data." Internal filenames may be used in source commands when required for compilation, but must not appear as explanatory text in the rendered report.

The rendered report must contain no internal workflow traces, including source filenames, paths, transcription notes, intermediate-file names, or statements about how figures or data were prepared. This prohibition applies to prose, captions, footnotes, labels, visible metadata, and other rendered text.

## LaTeX and data rules

- Use `siunitx` for quantities and units, and `booktabs` for professional tables.
- Load and use `cleveref` for every cross-reference to a figure, table, equation, section, or appendix; use commands such as `\cref` or `\Cref` instead of manually typed reference names or bare `\ref` commands.
- Put units in table headers. Keep the recorded data unchanged.
- If a table is too wide, first reconsider its layout without changing data; use `\small` only for a minor size issue.
- Keep calculations and plots reproducible from `datasheet.md` or a clearly documented derived-data script.
- Analyze uncertainty explicitly: identify measurement uncertainty, show the propagation formula and substituted numerical values for each important derived result, report significant figures consistently, and distinguish random variation from systematic limitations. Do not merely state a final uncertainty without showing how it was calculated.
- Use figures and tables with captions, labels, and references in the prose. Avoid unsupported claims or fabricated measurements.

## Final verification

From the selected lab folder, run:

```powershell
latexmk --lualatex main.tex
```

Fix source errors and rerun until compilation succeeds. Inspect the generated PDF or log for missing figures, unresolved references, overfull boxes that affect readability, malformed units, and appendix attachment. Report any remaining warning that materially affects the document. Do not claim completion without a successful compile.

## Supporting reference

For the required approval checkpoint and the division of responsibilities between the main agent and delegated agents, read [workflow.md](references/workflow.md) when carrying out the workflow.
