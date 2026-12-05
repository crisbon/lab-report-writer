# lab-report-writer

Agentic skill for writing lab reports, tailored for GC Vp141/Vp241.

Liberates your hands and soul from Physics Lab.

## Install

Copy `SKILL.md` and `references\` to your agent skill directory.

Create a directory for Physics Lab reports. Copy `main.tex` and `appendix.tex` into the lab report root directory.

Modify `main.tex`. Replace course name, lab number, lab name, author name, and author ID.

### Dependencies

Install LuaTeX. The following packages are also required:

```LaTeX
\usepackage{amsmath, amsthm, amssymb, bm, graphicx, hyperref, mathrsfs,color}
\usepackage{booktabs}
\usepackage{siunitx}
\usepackage[default]{fontsetup}
\usepackage{cleveref}
\usepackage{pdfpages}
```

## Usage

Under the lab report root directory create `labX\` subdirectory, where `X` is the number of the lab. Put your datasheet pdf into the lab subdirectory as `datasheet.pdf`. Update the lab number and name in `main.tex`.

Prompt `Use lab-report-writer skill to write the report for lab X.`. The agent will then extract the experiment data from the datasheet into `datasheet.md`.

You are then prompted to manually correct the extracted datasheet. Do it. Then prompt the agent to proceed.

Wait for the lab report to be generated. Check the report. Prompt the agent to generate and insert plots as necessary.

## Contributing

If you encounter any issue, please open an issue on GitHub.

## License

0BSD (C) anon
