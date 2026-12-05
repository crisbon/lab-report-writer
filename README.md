# lab-report-writer

Agentic skill for writing lab reports, tailored for GC Vp141/Vp241.

Liberates your hands and soul from Physics Lab.

## Install

Create a directory for Physics Lab reports. This will be your lab report root directory. Copy [`main.tex`](main.tex) and [`appendix.tex`](appendix.tex) into it. Also put your report criteria PDF, sample report PDF, and uncertainty-analysis slides in the lab report root directory.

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

Every time you write the report for a lab, create `labX/` subdirectory under the lab report root directory, where `X` is the number of the lab. Place the lab manual and your datasheet pdf in the `labX/` subdirectory. Rename the datasheet pdf as `datasheet.pdf`. Update the lab number and name in [`main.tex`](main.tex).

The directory tree should look like this:

```text
vp241_lab_reports/
├── appendix.tex
├── lab1
│   ├── datasheet.pdf
│   └── Exercise 1 - lab manual [rev. 2.4].pdf
├── lab-report-writer
│   ├── references
│   │   └── workflow.md
│   └── SKILL.md
├── main.tex
├── report -- criteria [rev. 3.3].pdf
├── sample-report [rev 4.1] .pdf
└── slides -- uncertainty analysis [rev. 2.4].pdf
```

In your agent, create a session with the lab report root directory as the project path. Prompt `Use lab-report-writer skill to write the report for lab X.`. The agent will then extract the experiment data from the datasheet into `datasheet.md`.

You are then prompted to manually correct the extracted datasheet. Do it. Then prompt the agent to proceed.

The lab report will be generated as `labX/main.pdf`. Check the report. Prompt the agent to generate and insert plots as necessary.

## Contributing

Feel free to open issues or submit PRs.

## License

[0BSD](LICENSE) (C) anon
