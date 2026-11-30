# AI-Use Note

## Audit trail

Tool: Claude, in one claude.ai chat. I shared the A9 brief, the Week 10 pages and the A9 starter files, and Claude read my earlier submissions in my repository. I made all edits in my Codespace. The prompts below are condensed from that chat.

### AI-drafted code in `report.qmd`

The `# AI prompt:` and `# Verified:` comments below are copied from the code chunks. They also appear in the report's Technical Appendix.

```r
# Missingness table (tbl-missing chunk)
# Source: Week 10 report template (cohort filter and missingness counts).
# AI prompt: "In a data frame `analysis_df` (adults 20-80) with columns BMI (numeric),
#   IncomeGroup (character) and Cycle (character, e.g. '1999-2000'), extend this
#   dplyr summarise() of missing counts with a count of missing Cycle and a count of
#   rows with BMI, IncomeGroup and Cycle all present. Print it with knitr::kable()
#   using plain-English column names and comma separators."
# Verified: in R, nrow(analysis_df) is 57,137; colSums(is.na(analysis_df[c("BMI",
#   "IncomeGroup", "Cycle")])) gives 1,009, 5,395 and 0; nrow(drop_na(analysis_df,
#   BMI, IncomeGroup, Cycle)) is 50,851.
```

```r
# Table 2 (tbl-bmi chunk)
# AI prompt: "I have a summary data frame `plot_data` with columns Cycle (character,
#   e.g. '1999-2000'), income_group (factor with levels Low, Middle, High) and
#   mean_bmi (numeric). Using tidyr and knitr, make a table with one row per Cycle in
#   time order and one column per income_group in level order, showing mean_bmi to
#   one decimal place. Rename Cycle to 'Survey wave'."
# Verified: the table has 11 rows and columns in Low, Middle, High order; the
#   1999-2000 and 2021-2023 Middle values (29.0, 30.3) match my A7 and A8 numbers;
#   range(plot_data$n) gives 1,089 to 2,088, as in the caption.
```

```r
# Figure 1 (fig-bmi chunk)
# Source: my A5 corrected plot (AI-drafted there), revised for this report.
# AI prompt: "Revise this ggplot2 line chart of mean_bmi (numeric) by Cycle
#   (character) with one line per income_group (factor): replace
#   expand_limits(y = 0) with coord_cartesian(ylim = c(24, NA)) so differences
#   between groups show without dropping data; change 'mean' to 'average' and
#   'cycle' to 'survey wave' in the labels; move the in-plot caption to the Quarto
#   figure caption."
# Verified: the render shows no "Removed rows" warning; 33 points; the lowest
#   point (27.9) sits above the axis floor and the highest (30.4) below its top;
#   legend reads Low, Middle, High.
```

### Code not drafted in this assignment

- **Load chunk:** Week 10 report template code, with the fallback path from my A6 `eda-note.qmd` (AI-adapted in A6).
- **Summary chunk:** Week 6 viz03 worked example code, as used in my A5.
- **Income group labels:** from my A5 corrected plot (AI-drafted in A5).

### Other AI-suggested code

- **`echo: false` and the code appendix chunk**
  - AI prompt (condensed): “Context: a Quarto HTML report for non-technical readers. Task: the brief asks for code in a technical appendix, so hide code in the report body and show all code once at the end without running it twice.”
  - Verified: the rendered body shows no code; the appendix shows one code block with all five chunks in order, including their AI prompt and Verified comments; the tables and figure are unchanged.

### Report text and notes (no inline comments)

- **`report.qmd`: Purpose, Question, Data Source and Methods**
  - AI prompt (condensed): “Context: a Quarto report on average BMI by income group across NHANES survey waves in the course's classroom dataset. Original: the report template's text, my A5 plot question, my A6 methods and provenance notes, my A7 adaptation note and my A8 slides. Audience: public health program managers who are not data specialists. Task: rewrite these sections following report02: a purpose with a practice-report statement, one descriptive question, the data source (source, snapshot, access route, stewardship) and the methods (cohort, variables, missing data, descriptive and unweighted). Rules: plain language, reuse my earlier wording where it fits, no causal or population claims.”
  - Verified: the Data Source and Methods sections each cover report02's four items; the income cut-offs match the `PIR` column; the counts match Table 1; the question matches what Table 2 and Figure 1 show.
- **`report.qmd`: Results, Limitations and Plain-Language Summary**
  - AI prompt (condensed): “Context: Tables 1 and 2 and Figure 1 from my report. Original: my A5 ‘What the plot shows’ paragraph, my A8 takeaway, limitation and plain-language summary, and the template's four limitations. Audience: the same program managers. Task: write a short Results paragraph, a Limitations list and a plain-language summary. Rules: compare survey waves rather than claim a trend, use only numbers shown in Table 2, include the survey weights limitation from my M1 feedback, and make no causal or population claims.”
  - Verified: every number matches Table 1 or Table 2; the key claims are traced in `grounding-audit.md`; causal words appear only in sentences saying the results do not show causes.
- **`report.qmd`: table and figure captions**
  - AI prompt (condensed): “Write captions for Table 2 and Figure 1 based on my A5 and A7 captions: name the statistic, income measure and ages, give the group sizes, note the missing 2019-2020 wave and the y-axis, and state that the summary is unweighted and descriptive.”
  - Verified: the group sizes match `range(plot_data$n)`; Table 2 has no 2019-2020 row; the y-axis note matches the render; no causal or population wording.
- **`report.qmd`: Reproducibility and AI Use, and Technical Appendix text**
  - AI prompt (condensed): “Draft a reproducibility section from report02's list (render command, data, packages, AI use and checks), and a technical appendix with code choices and data sensitivity notes, as the brief asks.”
  - Verified: the render command matches the one I ran; tidyverse and knitr are the only packages loaded; each code-choice note matches the code, including the n of 30 filter, `coord_cartesian()` and the unused survey design columns.
- **`references.bib` (second entry)**
  - AI prompt (condensed): “Check whether the cited NHANES page supports each Data Source claim. If it does not, find a CDC page that does and draft a BibTeX entry in the same style as the existing one.”
  - Verified: the sample design page states that each annual sample is nationally representative and supports the survey weights limitation; both entries appear in the References list; both links open.
- **`grounding-audit.md`**
  - AI prompt (condensed): “Using the template's columns plus report03's Decision column, trace at least three key claims to code output, a citation or a limitation. Add notes on claims changed after checking, and report03's AI-use check.”
  - Verified: each quoted claim matches the report word for word; each Verified entry matches Table 1, Table 2 or the cited page; seven claims cover all three evidence types, above the three required.
- **`m3-update-note.md`**
  - AI prompt (condensed): “Draft an M3 update note for this report with at least one part ready for review and one or two specific feedback questions, plus report01's M3 items: evidence ready, connection to the dashboard and remaining reproducibility risks.”
  - Verified: the note names two parts ready for review and asks two specific questions, as the brief requires, and covers report01's four M3 items.
- **`publishing-checklist.md`**
  - AI prompt (condensed): “Combine the publishing checklist template with report04's private preview record, pre-commit privacy checklist and public-sharing conditions, since my repository is public. Leave the commit hash for me to fill in.”
  - Verified: I filled in the commit hash from `git log` after committing the final `report.html`; each ticked item matches a check I did myself (render, browser preview, path search, staged files and `.gitignore`).

## What AI helped with

Claude reviewed the brief and Week 10 pages and flagged the required structures and textbook inconsistencies. It drafted code changes, report text, captions, grounding audit, M3 update note and a draft of this note. It also checked the cited NHANES page and found one claim that the page did not support.

## What I changed

- I chose the question and data (building on my A5 to A8 work), the audience and a technical appendix for the code.
- I framed the M3 update note as if this report were my M3 update, since my group submitted M3 before this assignment on a different question.
- I reviewed all of Claude's suggested wording for plain language and clarity before adding it, making minor edits to its suggested language for clarity and brevity throughout.

## How I verified the result

- **Numbers:** I ran the Verified checks in R (57,137 adults, 50,851 included, 33 averages based on 1,089 to 2,088 adults each) and matched every number in the text to Table 1 or Table 2.
- **Claims:** I searched the report text for causal, trend and population wording, and traced seven key claims in `grounding-audit.md`.
- **Citations:** all three references appear in the References list, and all three links open the pages they describe.
- **Structure:** the report has report02's six sections plus a technical appendix; the grounding audit has seven claims; the M3 update note meets the brief's minimum.
- **Render:** the report renders with no warnings, the tables and figure come from code, and the body shows no code.
- **Paths:** a search of the submission files for `C:`, `/Users/`, `/workspaces/`, `Downloads` and `Desktop` found no local or absolute paths.
- **Final render:** I rendered once more before committing `report.html` and checked it in my browser.
- **Privacy:** I did not share row-level data with any AI tool. Claude saw only the code, excerpts from the course pages and my rendered aggregate outputs.