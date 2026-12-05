# Delegated workflow reference

The main agent owns source discovery, lab-folder selection, cover-page edits, the handwritten-data approval gate, integration, and final compilation. Delegated agents own focused drafting or asset generation only.

When spawning an agent, include:

- the absolute lab-folder path;
- the exact files it may edit;
- the criteria, sample, and manual excerpts relevant to its section;
- the requirement to preserve existing template commands and labels;
- the expected handoff artifact and a concise summary of assumptions.

For apparatus assets, require a direct extraction of the apparatus figure or diagram from the manual PDF. Prefer the embedded image object; do not use the complete manual page or a page screenshot as the report figure. The rendered report must describe the apparatus naturally and must not disclose the manual or extraction workflow.

For the data-extraction agent, explicitly prohibit personal information, margin or white-area notes, and background questions. Ask it to flag unreadable entries rather than infer them. Present `datasheet.md` to the user for manual review. A simple approval such as “approved” or user-provided corrections is sufficient; otherwise wait. Apply corrections before delegating results analysis.

For the plotting agent, pass only the approved `datasheet.md` and ask for a script that reads that file or a derived machine-readable copy. The script should use explicit column names and units, save deterministic image files, and avoid embedding values that are not present in the approved data.

For section agents, require LaTeX that compiles in the existing template, uses `siunitx` and `booktabs` where applicable, and references figures and tables through labels rather than hard-coded numbers.

Require `cleveref` for all references and prohibit bare `\ref` in drafted sections. Keep implementation filenames out of visible report text: the report may use source filenames in LaTeX commands, but prose, captions, labels, and metadata must not mention files, paths, data transcription, intermediate artifacts, subagents, or AI assistance. Require explicit uncertainty-propagation equations with numerical substitution for each important derived quantity; a stated uncertainty without a calculation is insufficient.
