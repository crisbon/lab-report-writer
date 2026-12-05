# lab-report-writer

Agentic skill for writing lab reports, tailored for GC Vp141/Vp241.

Liberates your hands and soul from Physics Lab.

## Install

Create a directory for Physics Lab reports. Copy [`main.tex`](main.tex) and [`appendix.tex`](appendix.tex) into it.

Create `lab-report-writer/` subdirectory to store the skill. Copy [`SKILL.md`](SKILL.md) and [`references/`](references/) into it.

Modify [`main.tex`](main.tex). Replace course name, lab number, lab name, author name, and author ID.

### Dependencies

Install LaTeX, LuaTeX, and latexmk. The following packages are also required:

```LaTeX
\usepackage{amsmath, amsthm, amssymb, bm, graphicx, hyperref, mathrsfs,color}
\usepackage{booktabs}
\usepackage{siunitx}
\usepackage[default]{fontsetup}
\usepackage{cleveref}
\usepackage{pdfpages}
```

## Usage

Under the lab report root directory create `labX/` subdirectory, where `X` is the number of the lab. Place your datasheet pdf in the `labX/` subdirectory as `datasheet.pdf`. Update the lab number and name in [`main.tex`](main.tex).

In your agent, create a session with the lab report root directory as the project path. Prompt `Use lab-report-writer skill to write the report for lab X.`. The agent will then extract the experiment data from the datasheet into `datasheet.md`.

You are then prompted to manually correct the extracted datasheet. Do it. Then prompt the agent to proceed.

Wait for the lab report to be generated. Check the report. Prompt the agent to generate and insert plots as necessary.

## Contributing

Feel free to open issues or submit PRs.

## License

0BSD (C) anon
