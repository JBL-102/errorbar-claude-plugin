# Working with the Errorbar tools

Errorbar is a statistics and graphing app for labs. Its tools come in two forms with the same
names:

- **The hosted connector** (`https://telestarabio.com/errorbar/mcp`, in Claude and ChatGPT). It
  works on projects saved in the person's Errorbar account. Every successful change saves to the
  account automatically. It never takes file paths.
- **The local server** (`errorbar-mcp`, for Claude Code, Codex and other assistants on the
  person's computer). It works on one `.spectra` project file, takes file paths, and adds a few
  tools the hosted connector lacks (named below).

Look at the tool list you actually have; use the tools that are there and skip the rest.

## The workflow

1. **Open or create a project.** Hosted: `errorbar_list_projects` shows only the projects the
   person approved for this connection; open one with `errorbar_open_project` and its ID, or make
   one with `errorbar_new_project`. Local: `errorbar_open_project` or `errorbar_new_project` with
   a path.
2. **Import the data** with `errorbar_import_table` and CSV text. Hosted: `errorbar_import_file`
   takes CSV, TSV or one Excel sheet, as an attachment where the assistant supports it or as
   base64 bytes up to 512 KiB; Claude's custom connectors cannot pass attachments, so send CSV text
   there. Local: `errorbar_import_table` also takes a `path` to a CSV, Excel, SPSS, Stata,
   Qualtrics or REDCap file. Column and XY tables are recognised from the headers; for any other
   layout, put `# Errorbar template: <kind>` on the first line of the CSV (kinds in the table
   below: `column`, `xy`, `grouped`, `nested`, `contingency`, `survival`, `multi`, `parts`).
3. **Read it back** with `errorbar_read_table` and check the layout: the right groups, the right n
   per group, numbers read as numbers. Fix the import before going on.
4. **Ask the advisor.** Call `errorbar_recommend_test` with `table` set to the imported table and
   every design answer you already have. It reads what the data shows (groups, n, uneven groups,
   skew, ID and subject columns, baseline columns, two factors typed as column names) and returns
   either the questions still open or the recommendation: the analysis id, its options, whether it
   runs on this table, and why. Ask the person the open questions, then call it again with their
   answers. Where the assistant shows forms, Errorbar may ask the person directly; use their
   answers and do not ask again. An older server may not take `table`; then pass the design
   answers alone (`outcome`, `groups`, `matched`, `nested`, `secondFactor`, `normal`, `compare`).
5. **Check assumptions** with `errorbar_check_assumptions` (same `table`, `analysis` and
   `options`). It is not counted as a test.
6. **Run** with `errorbar_run_analysis`: `table`, `analysis`, `options`, and `reason` (why this
   test fits the question and design, written before seeing the result). The result holds the
   effect sizes, confidence intervals, P values, comparisons, a methods sentence and a **rigor**
   report.
7. **Graph** with `errorbar_add_graph` (`table`, optional `analysis` to add its significance
   marks, `style`, `preset` for a journal's sizes, `title`, `y_title`), then `errorbar_render_graph`
   to show it.
8. **Hand over.** Tell the person where the work is: the project name (hosted: it is already saved
   and opens in the Errorbar web app; local: `errorbar_save_project`). `errorbar_history` lists
   every import, run, reason and change; `errorbar_export_code` returns an R or Python script that
   reproduces the analysis.

## Reading the rigor report

Every run is labelled by what came before it on the same groups:

| `rigor.status` | Meaning | What to write |
| --- | --- | --- |
| `primary` | The first test on these groups | Report it as the main result |
| `rerun` | The same test again (after a data fix, say) | Report the latest; say what changed |
| `assumption_switch` | The switch an assumption check advised | Report it as the main result and name the check that led to it |
| `exploratory` | Another test on groups that were already tested | Label it exploratory and list every test in `rigor.earlier` |
| `not_a_test` | Descriptive statistics, a curve, a graph | Nothing extra |

When values were excluded, the result also carries `with_all`: the P values with every value
included. Report both.

## Choosing the analysis id and options

- `errorbar_recommend_test` gives the id and options for the common designs.
- `errorbar_list_analyses` (optionally with `table_kind`) lists every analysis, the table layouts
  it runs on, and its options in one line each. Use it for anything the advisor does not cover.
- Options use 0-based column indexes (`control: 0` is the first column).
- A t test defaults to Welch's (`welch: true`); a one-way ANOVA defaults to Tukey's comparisons.
  Set `posthoc: "dunnett"` with `control` to compare each group with one control.
- `lognormal: true` (t test, one-way and Welch's ANOVA) analyses logarithms and reports ratios of
  geometric means.

## Table layouts

The advisor says which layout a test needs. When importing CSV:

| Layout | Shape |
| --- | --- |
| Column (`column`) | One column per group, a header row of group names, values below. Paired or matched data: each subject on one row |
| XY (`xy`) | A numeric X column (dose, time, concentration), then the Y data sets; side-by-side columns named "Ctrl 1, Ctrl 2" are replicates |
| Grouped (`grouped`) | Two factors: rows are one factor, column groups the other, with replicates |
| Nested (`nested`) | One column group per treatment, one sub-column per animal or culture, technical values down each sub-column |
| Contingency (`contingency`) | Counts: one row per group, one column per outcome |
| Survival (`survival`) | Time, then 1 (event) or 0 (censored) under each subject's group |
| Multiple variables (`multi`) | One row per subject or sample, one column per variable; a text column holds categories such as genotype. Use it for regression, ANCOVA, mixed models and anything with subject IDs |
| Parts of a whole (`parts`) | One row per part with its label, one column per data set holding each part's amount |

## What only some servers have

- **Local only:** `errorbar_exclude_values` (needs a reason; Errorbar asks the person to confirm),
  `errorbar_run_batch` with `errorbar_job_status` and `errorbar_cancel_job` (one recipe over many
  files), `errorbar_trim_reaction_times`, and `errorbar_connect_app` (work in the Errorbar tab the
  person has open, so they see each change).
- **Hosted only:** `errorbar_update_graph` (save style, label and colour edits to a graph; the
  card's own controls only change the preview), `errorbar_list_figure_options`,
  `errorbar_create_figure`, `errorbar_update_figure` and `errorbar_render_figure` (multi-panel
  figures in a journal layout).
- On the hosted connector, values are excluded in the Errorbar app, where the person confirms them;
  ask the person to do it there and then re-run.

## Errors

A tool error is written for you to act on: it names what was wrong (an analysis that does not fit
the table's layout, a column index out of range, a missing reason) and the fix. Fix the call and
try again; tell the person only when the fix needs them.
