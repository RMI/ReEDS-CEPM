# ReEDS-to-CEPM change log

Tracks how this repo diverges from upstream
[ReEDS](https://github.com/ReEDS-Model/ReEDS), including the location of every
upstream file that CEPM changed and what to re-check when we rebase onto a new
upstream release.

**Current ReEDS base:** upstream tag `2026.09.21` (`8a157233`), merged in
Sync 2 (see [`sync-log.md`](sync-log.md)).

Patches that upstream later made unnecessary are moved to
[Resolved upstream](#resolved-upstream) at the end of this file rather than
deleted, so the history stays findable.

Most bug-fix entries below have a matching symptom-level entry in
[`known-reeds-issues.md`](known-reeds-issues.md); that file is the "my run failed, what is
this" index, while this file is the "what did we change, and what breaks on
rebase" index.

To regenerate the file-level inventory below:

```bash
git fetch upstream
git diff --stat $(git merge-base HEAD upstream/main) HEAD -- . ':!CEPM'
```

## Divergence inventory

Every upstream-owned path this fork has modified or added, as of the base above.
`CEPM/` itself is excluded — it is entirely new, and indexed by
[`CEPM/README.md`](README.md).

| Path | Change | Section |
|---|---|---|
| `reeds/input_processing/fuelcostprep.py` | Modified | Census divisions in fuelcostprep.py |
| `reeds/input_processing/recf.py` | Modified | recf.py when offshore wind is disabled |
| `reeds/input_processing/writesupplycurves.py` | Modified | Empty supply curve drops onshore wind under pandas 3 |
| `reeds/resource_adequacy/reeds2pras/README.md` | Modified | Minor and cosmetic |
| `postprocessing/compare_cases.py` | Modified | Wrong module in compare_cases.py's "Flexibly Sited Demand" slide |
| `reeds/report_utils.py` | Modified | parse_caselist TypeError with a prefix-glob caselist |
| `postprocessing/compare_cases.py` | Modified | compare_cases.py hardcodes 2020 instead of --startyear |
| `runreeds.py` | Modified | RA diagnostic plots block the solve loop on Windows and are never logged |
| `reeds/resource_adequacy/diagnostic_plots.py` | Modified | RA diagnostic plots block the solve loop on Windows and are never logged |
| `cases_RMI-test.csv` | Added | RMI test cases |
| `CONTRIBUTING.md` | Modified | CEPM documentation |
| `cases.csv` | Modified | Updated CAPEX for gas resources |
| `inputs/plant_characteristics/dollaryear.csv` | Modified | Updated CAPEX for gas resources |
| `inputs/plant_characteristics/gas-ccgt_CEPM_all.csv` | Added | Updated CAPEX for gas resources |
| `inputs/load/loadsite_st_epri_{low,medium,high}_extended_to_2033.csv` | Added | Updated load forecasts for data centers |
| `inputs/load/loadsite_st_epri_{low,medium,high}_extended_to_2032.csv` | Added | Updated load forecasts for data centers |
| `inputs/load/loadsite_st_NMtest1.csv`, `loadsite_transreg_WCtest1.csv` | Added | Updated load forecasts for data centers |
| `.github/workflows/python-app.yaml` | Modified | ENABLE_GAMS_CI variable |
| `pyproject.toml`, `uv.lock`, `.python-version` | Added | Using uv instead of mamba |
| `hourlize/pyproject.toml`, `.gitignore` | Modified | Using uv instead of mamba |
| `run_cepm.ps1` | Added | run_cepm helper script |
| `README.md` | Modified | CEPM documentation |
| `AGENTS.md` | Added | CEPM documentation |
| `cases_cepm.csv` | Added | cases_cepm.csv file |
| `reeds/core/setup/c_model.gms` | Modified | Cumulative tech-group investment caps |
| `reeds/core/setup/b_inputs.gms` | Modified | Cumulative tech-group investment caps |
| `reeds/input_processing/runfiles.csv` | Modified | Cumulative tech-group investment caps |
| `cases.csv` | Modified | Cumulative tech-group investment caps |
| `reeds/core/setup/b_inputs.gms` | Modified | Interconnection-queue penalty multiplier |
| `cases.csv` | Modified | Interconnection-queue penalty multiplier |
| `reeds/core/setup/b_inputs.gms` | Modified | Prescribed builds exempted from the interconnection queue |
| `cases.csv` | Modified | Prescribed builds exempted from the interconnection queue |
| `inputs/growth_constraints/cepm_tg_cap_{sys,reg}_none.csv` | Added | Cumulative tech-group investment caps |
| `inputs/growth_constraints/cepm_tg_cap_{sys,reg}_yr_none.csv` | Added | Cumulative tech-group investment caps |

# Changes to base ReEDS files

In some cases, we change base ReEDS files to fix bugs, ensure compatibility,
or adjust ReEDS functionality for CEPM's needs. Most of these are captured in
[`known-reeds-issues.md`](known-reeds-issues.md).

**Markers in the GAMS files.** In `reeds/core/setup/b_inputs.gms` and
`reeds/core/setup/c_model.gms`, every CEPM block is wrapped in a pair of comment
lines, so it's clear where CEPM code starts and stops and upstream code stays
untouched:

```text
*>>> BEGIN CEPM ADDITION ...     (or BEGIN CEPM CHANGE, for a block that replaces upstream lines)
...
*<<< END CEPM ADDITION ...       (or END CEPM CHANGE)
```

A `CEPM CHANGE` block lists the upstream lines it replaces in its opening
comment. List every CEPM block with `grep -n '^\*\(>>>\|<<<\)'` on either file.
Add new CEPM GAMS code inside an existing pair or a new one, and don't edit
upstream lines outside them. (Added 2026-11-11. The markers are three
characters, so they can't be mistaken for git's seven-character conflict
markers.)

## Resolving census divisions in fuelcostprep.py

### Description of issue:

`cendivweights.csv` triggered `Error 170 — Domain violation for element` when
GAMS read it. `fuelcostprep.py` builds census-division weights by smearing zones
against `dfmap['cendiv']`, which is drawn from the **original national
hierarchy**. For a sub-national run, the smear can therefore pull in census
divisions that are not part of the run's own `cendiv` set — typically a border
region bleeding into a neighboring division — and GAMS rejects those elements.
Reproduced on both `transreg/WestConnect` and `interconnect/western` runs.

### Files changed:

- `reeds/input_processing/fuelcostprep.py` — restricts `dfmap['cendiv']` to
  `val_cendiv` (the divisions actually in this run's region set) before smearing.

### Reference: [`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Does `reeds.io.get_dfmap()` still return a national-scope `cendiv` frame, or
  has upstream started scoping it to the run's regions? If upstream scopes it,
  this patch becomes redundant.
- Is `val_cendiv` still defined and populated at that point in the script?
- Re-run at least one sub-national case (a `transreg/`, `nercr/`, or `st/`
  selection — not `country/USA`) through `copy_files.py`, since a national run
  cannot surface this bug.

## Resolving recf.py when offshore wind is disabled

### Description of issue:

With `GSw_OfsWind = 0`, `recf.py` raised
`UnboundLocalError: cannot access local variable 'df_windofs' where it is not
associated with a value`. `df_windofs` is only assigned inside
`if int(sw['GSw_OfsWind']) != 0:`, but the later concat referenced it
unconditionally — a code-path bug exposed by disabling offshore wind, not a bad
input file.

### Files changed:

- `reeds/input_processing/recf.py` — adds an `else` branch assigning an empty
  `pd.DataFrame(index=df_windons.index)` so the concat inputs stay consistent.

### Reference:

[`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Has upstream guarded the concat itself (making this patch redundant), or added
  further unconditional references to `df_windofs`?
- Run one case with `GSw_OfsWind = 0` through `recf.py`. Upstream's default is
  `GSw_OfsWind = 1`, so upstream CI does not exercise this path.
- Note the related trap in [`known-reeds-issues.md`](known-reeds-issues.md): disabling
  offshore wind via `techs_banned` instead of `GSw_OfsWind = 0` leaves the
  `eq_RPS_OFSWind` state mandate active and the model infeasible.

## Empty supply curve drops onshore wind under pandas 3 (writesupplycurves.py)

### Description of issue:

Runs completed cleanly but built **no new onshore wind**, because
`inputs_case/rsc_combined.csv` was written with only `cost_cap`/`cost_trans` rows for
`wind-ons` and no `cap`/`cost` rows — leaving the model with zero buildable wind
resource. No error, no warning; `writesupplycurves.py` logged `Finished` normally.
Caught 2026-09-24 on `runs/v20260924fix_st-AZNM_*` (0.7 GW of wind in 2032, all of it
pre-existing) against `runs/v20260916v4_st-AZNM_*` (14.2-15.8 GW) with identical
switches.

`agg_supplycurve()` assigned `dfin['bin'] = []` for an empty input supply curve, which
pandas types as float64. `st-AZNM` is landlocked, so its offshore curve is header-only
while `GSw_OfsWind=1` still processes it. pandas 3.0 stopped excluding empty frames from
dtype resolution in `pd.concat`, so stacking the onshore and offshore frames upcast the
`bin` index level to float64, `"wsc" + bin.astype(str)` yielded `wsc1.0` instead of
`wsc1`, and the `{"wsc1": "bin1", ...}` rename matched nothing. The downstream pivot
selects value columns with `startswith("bin")` and silently dropped every wind row.

The repo's pandas pin moved to `pandas==3.0.*` in `129ecdbc` (2026-09-10, Python 3.14
bump); the local venv was rebuilt to 3.0.5 on 2026-09-24, 21 minutes before the first
affected run. This is a latent upstream bug the upgrade activated — not a reason to
un-pin pandas.

### Files changed:

- `reeds/input_processing/writesupplycurves.py` — in `agg_supplycurve()`, the
  `if dfin.empty:` branch now assigns `pd.Series([], dtype='int64')` instead of `[]`,
  matching the int64 `reeds.inputs.get_bin` produces in the non-empty branch, so the
  `bin` level never upcasts through `pd.concat`. Fixed at the dtype source rather than
  at the `.astype(str)` call: the same trap sits one line below on `class`, and
  `agg_supplycurve()` also feeds the geothermal `pd.concat(geo, axis=0)`, which is one
  switch change away from failing the same way. (UPV and CSP cannot hit it — they call
  `agg_supplycurve()` standalone, with no populated sibling for an empty frame to
  corrupt.)

### Reference: [`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Does upstream still assign a bare `dfin['bin'] = []` in `agg_supplycurve()`'s empty
  branch? It does at tag `2026.08.03` (line 105) and still at `2026.09.21` (line 121).
  Upstream's `environment.yml` has pinned `pandas=3.0` since 2026-05-08 (`2ff493b5`),
  first released in `2026.08.03` — the same release this fork synced to in Sync 1 —
  so **the bug is live upstream, not latent**. They have not hit
  it only because their default and test cases (`cendiv/Pacific`, `country/USA`) are
  coastal or national and always have a populated offshore curve. Not raised on their
  issue tracker as of 2026-09-25 (all 86 issues searched). Worth reporting and
  contributing back; it is a one-line dtype correction that is a no-op under pandas 2.
  If they fix it themselves, drop this patch rather than merging it.
- Has upstream changed how `windall` is assembled, or how the `wsc{bin}` -> `bin{bin}`
  rename is applied? Both sit within a few lines of the fix and either would change what
  the patch needs to guarantee.
- After any pandas major-version bump, re-run one **landlocked** case with
  `GSw_OfsWind=1` (an `st/AZ.NM`-style selection) and check that `rsc_combined.csv` has
  all four `sc_cat` categories for `wind-ons` with equal row counts:
  `awk -F, 'NR>1{split($1,a,"_"); print a[1]"|"$3}' inputs_case/rsc_combined.csv | sort | uniq -c | grep wind`.
  A coastal case cannot surface this bug — its offshore curve is non-empty, so nothing
  upcasts.
- More generally, this is the second empty-frame-into-`concat` bug in the input
  processing chain (see *Resolving recf.py when offshore wind is disabled*). That
  pattern is safe on `axis=1` (column-wise, dtypes stay per-column) and dangerous on
  `axis=0` (the empty frame's dtypes participate). Check new upstream `pd.concat` calls
  against that distinction.

## Wrong module in compare_cases.py's "Flexibly Sited Demand" slide

### Description of issue:

Running `compare_cases.py` on a case pair with load-site (data-center) demand
enabled crashed while building the "Flexibly Sited Demand" slide:
`AttributeError: module 'reeds.results' has no attribute 'add_to_pptx'`. Every
other slide in the file calls `reeds.report_utils.add_to_pptx(...)` —
`add_to_pptx` is only ever defined in `reeds/report_utils.py`, never in
`reeds/results.py`. `git blame` traces the bad line back to upstream's initial
`2026.04.15` tag, so this is an inherited upstream typo, not something CEPM
introduced. Caught during a `WECC_SW-baseline` vs. `WECC_SW-dcload` comparison
run, 2026-08-21; the script's per-section `try`/`except` meant this only
dropped one slide rather than aborting the comparison.

### Files changed:

- `postprocessing/compare_cases.py` — the "Flexibly Sited Demand" slide's call
  changed from `reeds.results.add_to_pptx(...)` to
  `reeds.report_utils.add_to_pptx(...)`.

### Reference:

[`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Has upstream fixed this typo itself? If so, drop our patch and take
  upstream's version to shrink the diff.
- Confirm `add_to_pptx` still lives in `reeds/report_utils.py` under that name
  after a rebase — if upstream moves or renames it, this call site needs
  updating again regardless of which module it points at.

## parse_caselist TypeError with a prefix-glob caselist

### Description of issue:

`compare_cases.py` crashed immediately with
`TypeError: expected str, bytes or os.PathLike object, not list` whenever called
with a single shared-casename-prefix argument (e.g. `runs/<BatchName>_`) and no
explicit `--titleshorten` — exactly the invocation `run_cepm.ps1`'s new
`-x/--compare-cases` step uses. In `reeds/report_utils.py`'s `parse_caselist()`,
the prefix-glob branch derives a default `titleshorten` from the prefix's
basename length, but passed the whole `_caselist` list to `os.path.basename()`
instead of `_caselist[0]`, the single string it expects.

### Files changed:

- `reeds/report_utils.py` — `parse_caselist()`: `os.path.basename(_caselist)`
  changed to `os.path.basename(_caselist[0])`.

### Reference:

[`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Has upstream fixed this typo itself? If so, drop our patch and take upstream's
  version to shrink the diff.
- Re-run `compare_cases.py` with a single shared-prefix argument and no
  `--titleshorten` (the `run_cepm.ps1 -x` invocation style) after any rebase that
  touches `parse_caselist()`.

## compare_cases.py hardcodes 2020 instead of --startyear

### Description of issue:

Several `compare_cases.py` plots/slides failed (each caught individually by the
script's own per-section `try`/`except`) whenever a batch's model years don't
include 2020 — e.g. `ValueError: 2020 is not in list` from `reeds/plots.py`'s
`annotate()`, and `KeyError: 2020` from `reeds/reedsplots.py`'s
`plot_trans_diff()`. `compare_cases.py` already resolves a `startyear` variable
from its `--startyear` argument and uses it correctly almost everywhere, but five
call sites — two `plots.annotate(...)` calls and a `df[case][2020]` lookup in the
transmission-resolution slide, plus `subtract_baseyear=2020` in two of the
transmission-maps calls — still had a literal `2020`. Every CEPM case models
years starting at 2026, so this reliably broke those slides once `--startyear`
started actually varying per batch (see `run_cepm.ps1`'s new
`-x`/`--compare-cases` auto-detected `--startyear`, below).

### Files changed:

- `postprocessing/compare_cases.py` — replaced the five hardcoded `2020` literals
  with the existing `startyear` variable; also fixed a stale
  `### Annotate the 2020 value` comment on an unrelated line that was already
  using `startyear` correctly.

### Reference:

[`known-reeds-issues.md`](known-reeds-issues.md)

### What to test in new releases:

- Has upstream fixed these literals itself? If so, drop our patch and take
  upstream's version to shrink the diff.
- Re-run `compare_cases.py` (or `run_cepm.ps1 -x`) against a batch whose
  `yearset` does not include 2020 after any rebase that touches these plotting
  functions, since upstream's own default `--startyear` is 2020 and won't
  exercise this path.

## RA diagnostic plots block the solve loop on Windows and are never logged

### Description of issue:

Two independent problems with how `diagnostic_plots.py` is invoked after each
solve year. Both are upstream bugs, present unchanged at tag `2026.08.03`, and
neither is CEPM-specific — good candidates to contribute back.

1. **The trailing `&` does not background anything on Windows.** `runreeds.py`
   writes `python ... diagnostic_plots.py ... &` into the generated run script.
   On Windows that script is a `.bat` run through `os.system('start /wait cmd ...')`,
   and in `cmd.exe` `&` is a *command separator*, not a background operator — so
   a trailing `&` is a no-op and the plots run **synchronously**, blocking the
   solve loop after every solve year. Measured on a 4-solve-year WECC-SW case:
   26 figures per solve year, ~30 s per year, **~2.0 min per run (~8.5% of wall
   clock)**, taken from the mtimes of `outputs/figures/resource_adequacy/*.png`,
   which cluster into four clean ~30 s bursts.

2. **`diagnostic_plots.py` never calls `reeds.log.makelog`.** `gamslog.txt` is
   written by each script's own `FileHandler` (see `reeds/log.py`), *not* by
   shell redirection — the run script is launched with no stdout/stderr
   redirection on Linux/macOS and via `start /wait cmd /c` on Windows. So a
   script that skips `makelog` never appears in the run log on any platform,
   including its tracebacks. In a completed run, 24 scripts appear in
   `gamslog.txt` with their `makelog` prefixes; `diagnostic_plots.py` appears
   zero times. Combined with the backgrounding and the unchecked exit code, any
   failure inside it was completely silent.

### Files changed:

- `runreeds.py` — the RA plot invocation now picks its background mechanism from
  the existing `LINUXORMAC` global: `start /b ""` on Windows, the original
  trailing `&` on Linux/macOS. The `""` is a window-title placeholder that
  `start` requires if the command is ever quoted.
- `reeds/resource_adequacy/diagnostic_plots.py` — added the standard
  `reeds.log.makelog(scriptname=__file__, logpath=os.path.join(casedir,'gamslog.txt'))`
  in `__main__`, matching every other script in the repo.

### Reference:

Branch `fix/ra-plot-logging`. Upstream issue text drafted separately. Before
this patch, both files were byte-identical to upstream tag `2026.08.03`, so it
applies to that tag as-is; check it against the tip of upstream `main` before
opening an upstream PR, since both files may have moved since the tag.
Symptom-level entry in [`known-reeds-issues.md`](known-reeds-issues.md).

### What to test in new releases:

- Has upstream fixed either of these? If so, drop our patch and take theirs.
- The insertion points both still existed at `2026.08.03` (`runreeds.py` lines
  639-642; `casedir = args.casedir` / `sw = reeds.io.get_switches(casedir)` in
  `diagnostic_plots.py`'s `__main__`), but line numbers move — re-locate by
  content, not by line.
- After any rebase, confirm `diagnostic_plots.py |` lines appear in a run's
  `gamslog.txt`, and that the generated `.bat` contains `start /b` rather than a
  trailing `&`.
- Watch for a genuinely concurrent-write issue: with the process now actually
  backgrounded *and* holding its own append handle on `gamslog.txt`, interleaved
  lines are possible in principle. Not observed, but it is the one behaviour the
  two fixes create together that neither creates alone.

## Minor and cosmetic

### Description of issue:

Small changes with no effect on model results.

### Files changed:

- `reeds/resource_adequacy/reeds2pras/README.md` — corrects the test-run paths
  (`ReEDS/reeds2pras/test` to `ReEDS/reeds/resource_adequacy/reeds2pras/test`)
  after upstream relocated the vendored ReEDS2PRAS tree without updating its
  README.

### Reference:

n/a

### What to test in new releases:

- If upstream fixes its own reeds2pras README paths, drop our version to keep the
  vendored tree byte-identical to upstream. That tree is otherwise nearly
  pristine, which is what keeps future ReEDS2PRAS syncs cheap.

# Custom CEPM inputs and changes to ReEDS files

We also implement several custom inputs to our CEPM scenarios, which add new
input files and also change some underlying ReEDS files. These should all have
documentation in [`preprocessing/`](preprocessing/), and must meet the criteria
in [`preprocessing/input-requirements.md`](preprocessing/input-requirements.md).

## Updated CAPEX for gas resources

### Description:

Regression-based 2026-2033 capex forecast for CCGT and CT gas plants built from
the Halcyon Gas Power Plant Tracker (August 2026), replacing ATB's cost
trajectory with one drawn from the current project pipeline. `capcost` is
overwritten for `Gas-CC` and `Gas-CT` in 2026-2033 only; all other gas
technologies and years keep their ATB values, and `gas_ATB_2024_moderate.csv` is
left unmodified. The forecast originally stopped at 2032 and was extended to
2033 (2026-11-23) for the 2033 solve year; 2026-2032 values did not change.

### Input files created:

- `inputs/plant_characteristics/gas-ccgt_CEPM_all.csv` — single scenario
  (regression on all plants) for both CCGT and CT. Selected via
  `plantchar_gas`.

Earlier `gas-ccgt_CEPM_low.csv` / `_high.csv` clustering variants were removed
on 2026-09-04 (`69eb595b`) when the clustering approach was dropped; see the
forecast folder's README.

### Underlying ReEDS files changed:

- `cases.csv` — `plantchar_gas` description and `Choices` amended to accept
  `gas-ccgt_CEPM_all`. Upstream's explicit list would reject our
  files, so this edit is load-bearing.
- `inputs/plant_characteristics/dollaryear.csv` — three new rows registering
  `gas-ccgt_CEPM_all`, `_low` and `_high` as `2022` dollars. Only `_all` still
  exists; the `_low`/`_high` rows are harmless leftovers.

`runfiles.csv` needed no change: its
`inputs/plant_characteristics/{plantchar_gas}.csv` template resolves these by
name.

### Reference:

[`preprocessing/gas_capex_forecast/`](preprocessing/gas_capex_forecast/)

### What to test in new releases

- Does `dollaryear.csv` still exist in the same location and format, and are our
  three rows still present after the rebase? A dropped row stays silent until
  costs come out wrong by an inflation factor.
- Does our `gas-ccgt_CEPM_all` alternative survive in
  `plantchar_gas`'s `Choices` in `cases.csv`? Taking upstream's side makes
  `runreeds.py` reject every CEPM case.
- Has upstream changed the ATB vintage, or the columns/units in
  `gas_ATB_2024_moderate.csv`? Our files are derived from that shape, so a schema
  change means regenerating them.
- Confirm the notebooks still run and reproduce the committed CSVs.
- Does the forecast still cover the last solve year (`endyear`)? After its last
  year `gas-ccgt_CEPM_all.csv` reverts to ATB, so a later `endyear` reintroduces
  a cost drop in the final year. See the forecast folder's README.

## Updated load forecasts for data centers

### Description:

State-level data center load-site inputs for all 48 contiguous states, built from
EPRI Powering Intelligence projections in three scenarios (Low / Medium / High),
extended to 2033. These are the load-site inputs the national CEPM cases actually
run with — `cases_cepm.csv` currently selects
`st_epri_medium_extended_to_2033`.

### Input files created:

- `inputs/load/loadsite_st_epri_{low,medium,high}_extended_to_2033.csv` —
  current, 2026-2033 (added 2026-11-23 for the 2033 solve year).
- `inputs/load/loadsite_st_epri_{low,medium,high}_extended_to_2032.csv` —
  the earlier 2026-2032 versions, with identical values for those years; kept
  so older runs can be reproduced.

Long format (`*loadsitereg,t,MW`), 48 states. Selected via
`GSw_LoadSiteTrajectory`, and only staged when `GSw_LoadSiteCF > 0`.

Also added as reference fixtures for the large-load-site feature:
`inputs/load/loadsite_st_NMtest1.csv` and
`inputs/load/loadsite_transreg_WCtest1.csv` (single-region test cases for
optimized large-load placement).

A New-Mexico-only variant exists in
[`preprocessing/dc_load_nm/`](preprocessing/dc_load_nm/) but is superseded by the
all-states pipeline; its output is not committed and no case selects it.

### Underlying ReEDS files changed:

None. `runfiles.csv`'s existing `loadsite_{GSw_LoadSiteTrajectory}.csv` template
picks these up by name, and that switch's `Choices` entry is a generic pattern
(`^(nercr|transreg|transgrp|cendiv|st|interconnect|country|usda_region)_.*$`)
that already admits any `st_*` identifier. No `dollaryear.csv` entry is needed —
load sites are MW, not monetary values.

### Reference:

[`preprocessing/datacenter_load_forecast/`](preprocessing/datacenter_load_forecast/)

### What to test in new releases:

- Has loadsite's compatibility changed? Specifically: is the
  `loadsite_{GSw_LoadSiteTrajectory}.csv` template still in `runfiles.csv`, is
  the `Choices` pattern still permissive, and does `GSw_LoadSiteCF` still gate
  staging?
- Are we changing the underlying load forecast / would that double-count data
  center loads? Check whether upstream's default load projection has absorbed
  data center growth, which would double-count against our load sites.
- Is the expected long-format schema (`*loadsitereg,t,MW`) unchanged?
- Does the selected trajectory still cover every solve year through `endyear`?
  A missing year is silently read as zero load-site MW. See
  [`guidance/loadsite-mechanism.md`](guidance/loadsite-mechanism.md).

## Cumulative tech-group investment caps (`GSw_CEPM_TgCap`)

### Description:

Two purpose-built GAMS equations that cap **cumulative** new investment by
technology group at a ceiling harvested from a *reference* ReEDS run — the
mechanism behind the two-step `*_baseline` → `*_limitre` + `*_optimized` workflow,
where `_limitre` is held to the baseline's own wind/solar/storage buildout while
`_optimized` runs free.

Everything is **additive**: no upstream line is edited. The equations are modeled
line-for-line on `eq_interconnection_queues`, which already has the right shape
(cumulative over `tt`, guarded by `tmodel(tt) or tfix(tt)` so it behaves in
ReEDS' sequential solve). Two scopes, either of which may be left empty:
`eq_cepm_tg_cap_sys(tg)` system-wide and `eq_cepm_tg_cap_reg(tg,r)` per-region;
if both are populated, both bind.

Three things distinguish these from upstream's `eq_growthlimit_absolute`, which
was the obvious candidate and cannot do this job:

- **Cumulative, not per-year**, so there is no year-gap arithmetic — and
  therefore none of the final-year infeasibility documented in
  [`known-reeds-issues.md`](known-reeds-issues.md).
- **Written in MW_ac** — `INV` is divided by `ilr(i)` inside the sum — so the cap
  CSV, `cap_new_out`, and every comparison plot are in the same units and the
  harvest script does no conversion. `INV` itself is MW_dc for UPV
  (`ilr_utility = 1.34`).
- **Counts what `cap_new_out` counts**: `INV + INV_REFURB` *plus* the
  upgrade-derate-weighted `UPGRADES − UPGRADES_RETIRE`. Copying
  `eq_interconnection_queues`' `INV + INV_REFURB` alone would have left a real
  hole, since upgrade techs inherit `tg` membership from the tech they upgrade
  *to* and `upgrade_link.csv` contains `hydED → pumped-hydro` — a storage ceiling
  could have been evaded by upgrading hydro instead of building batteries.

**A cap value of 0 means "no cap", not "no builds"** — GAMS stores no record for
a zero, so an explicit `0` is indistinguishable from an absent row and the
equation's `$` guard drops it. `make_tg_cap.py` writes a `0.001` MW floor
instead. For a genuine permanent zero, use `bannew(i)`.

Two `abort` guardrails in `b_inputs.gms`, both gated on `Sw_CEPM_TgCap` so they
can never affect an unrelated run: one for `ilr(i) = 0` on an investable tech
(the equations divide by it), and one for "switch on but both cap files empty",
which is exactly what a failed or skipped harvest step looks like and would
otherwise solve happily and completely uncapped. **Both need
`$onImplicitAssign`** — in a healthy run the diagnostic parameter has no records
and the unused cap file is legitimately empty, and referencing an all-empty
symbol is GAMS error 141. Without the directive these guardrails abort *every*
run.

### Input files created:

- `inputs/growth_constraints/cepm_tg_cap_sys_none.csv` — header-only (`*tg,MW`)
- `inputs/growth_constraints/cepm_tg_cap_reg_none.csv` — header-only (`*tg,r,MW`)
- `inputs/growth_constraints/cepm_tg_cap_sys_yr_none.csv` — header-only (`*tg,t,MW`)
- `inputs/growth_constraints/cepm_tg_cap_reg_yr_none.csv` — header-only (`*tg,r,t,MW`)

`none` is the default `cepmtgcapscen` and the set every non-capped case uses.
Cases files don't set `cepmtgcapscen` (since 2026-10-19 `cases_cepm.csv` has no
row for it): every case inherits `none` from `cases.csv`, and `run_cepm.ps1 -m`
points `_limitre` at the batch's ceiling through a temporary generated cases
file.
Real ceilings are **generated per batch** by
[`scripts/make_tg_cap.py`](scripts/make_tg_cap.py) from a completed reference run
and deleted afterwards, so they are deliberately not committed.

### Underlying ReEDS files changed:

- `reeds/core/setup/c_model.gms` — +9 equation declarations (after
  `eq_interconnection_queues`' declaration; 8 since Sync 2), +1 positive
  variable (`CEPM_TGCAP_MAND_OWED`, after `CAP_ABOVE_LIM`; `CEPM_TGCAP_OWED`
  was removed in Sync 2), and
  three equation-definition blocks immediately after `eq_interconnection_queues`:
  the totals, the per-year path, and the "built + owed" equations (including the
  state-mandate ones). Each of the three places is wrapped in CEPM markers.
- `reeds/core/setup/b_inputs.gms` — +4 `$onempty` parameter blocks next to the
  existing growth limits, plus four guardrail `abort`s: the two described above,
  and the two per-year ones described below. After those, the "built + owed"
  data block: the prescription and cap-in-force data, the state-mandate data
  (`cepm_mand` and the `cepm_mand_*` symbols), and two more `abort`s. The full
  symbol list is in
  [`guidance/tgcap-built-plus-owed.md`](guidance/tgcap-built-plus-owed.md) §4.
  The `ilr` guardrail sits in its own marked block after the `ilr` assignments.
- `reeds/input_processing/runfiles.csv` — +4 rows staging
  `cepm_tg_cap_{sys,reg}_{cepmtgcapscen}.csv` and
  `cepm_tg_cap_{sys,reg}_yr_{cepmtgcapscen}.csv` into `inputs_case/`.
- `cases.csv` — +3 rows: `cepmtgcapscen` (default `none`), `GSw_CEPM_TgCap`
  (default `0`; `1` = horizon totals, `2` = horizon totals plus the per-year
  path), `GSw_CEPM_TgCapStartYear` (default `2026`).

### Per-year path (`GSw_CEPM_TgCap=2`)

Added 2026-10-07. The totals above cap only the 2026-2032 sum. Each is generated
in every solve year, so a myopic sequential solve can spend the whole budget in
its first capped year. `VA_limitre` did exactly that: it built 100% of its
onshore and offshore wind budgets in 2026, leaving 2029 and 2032 unable to add
any wind (see [`known-reeds-issues.md`](known-reeds-issues.md)). There's no
error, and the horizon totals in `cap_new_out` look exactly as intended, so a
`_limitre` run under `1` can follow a different year-by-year path from its
baseline. Comparing `_limitre` with `_baseline` or `_optimized` in any year before
the last then reflects timing, not just the ceiling.

With `GSw_CEPM_TgCap=2`, `eq_cepm_tg_cap_sys_t(tg,t)` and
`eq_cepm_tg_cap_reg_t(tg,r,t)` also cap cumulative investment through each
modeled year `t` at the reference run's cumulative investment through `t`. They
have the same terms as the totals, plus `yeart(tt) <= yeart(t)` so an
intertemporal solve counts each year's constraint correctly. The path's last
value equals the horizon total, so the two sets never conflict; the totals stay
active under `2` and still cap any modeled year after the path's last year. `0`
and `1` behave exactly as before. Every `_limitre` case in `cases_cepm.csv` uses
`2`; the `_baseline` and `_optimized` cases leave the caps off. (This was
first written as a separate `GSw_CEPM_TgCapByYear` switch, and folded into
`GSw_CEPM_TgCap=2` on 2026-10-19 so a single switch sets the cap mode.)

`make_tg_cap.py` always writes the per-year pair alongside the totals, from the
reference run's own solve years (`modeledyears.csv`). Each value is floored at
`--zero-floor` and kept non-decreasing. `run_cepm.ps1 -m` checks for and deletes
all four files, and `multistep_cases.py` accepts `GSw_CEPM_TgCap` of `1` or `2`
on `_limitre`. `.gitignore` already ignored per-batch
`cepm_tg_cap_{sys,reg}_*.csv` files, which covers the per-year ones; it gained
two exceptions so the `_yr_none` files are committed.

Two more guardrails in `b_inputs.gms`, active only with `GSw_CEPM_TgCap=2`: one
for "both per-year files empty", and one for a modeled year from
`Sw_CEPM_TgCapStartYear` through the path's last year that has no value. The
second is what a `_limitre` `yearset` that differs from the baseline's looks
like, and without it that year would solve uncapped by the path.

Prefer `--scope region` with the per-year path. A system-wide path can still be
infeasible: a solve year can put its share of a group's builds in a region where
a later prescription doesn't need them, and meeting that prescription then
exceeds the path. A regional path at `--headroom` ≥ 1 can't, since the reference
run met every regional prescription in every solve year. `--scope both` doesn't
get that guarantee: regions where the reference run built nothing have no
regional path, and builds there still count against the system path. Those
regions stay uncapped by the regional path, as they already are under the
regional totals.

Tested by compiling and running `a_createmodel.gms` on a copy of the
`v20260925_VA_limitre` inputs. With a real harvest and the per-year path on:
normal completion, and 18 system and 39 regional per-year values loaded, each
path ending at its horizon total. Empty per-year files and a path missing 2029
each hit their guardrail; the path off with the `none` files completed normally.
Re-tested the same four cases after the fold into `GSw_CEPM_TgCap=2`, on a copy
of the `v20261009precapex_st-AZNM_limitre` inputs: `2` with a real harvest
completed normally, `2` with empty files and `2` with 2029 missing each hit their
guardrail, and `1` with empty per-year files completed normally. **Not
yet tested in a full solve.**

No `copy_files.py` hook, deliberately: `runfiles.csv` changes by *added rows*
across releases, while `copy_files.py` is the most-churned file in the tree.
The two `GSw_` switches need no GAMS plumbing at all —
`reeds.io.write_gswitches` auto-emits `scalar Sw_X` for every numeric `GSw_X`.

### "Built + owed" accounting

Added 2026-10-19. A prescription is a cumulative minimum per region, and builds
elsewhere don't count toward it. A myopic solve can therefore spend its cap
budget in one region and later be forced over the cap by a prescription in
another, which makes the solve infeasible. `eq_cepm_tgcap_owed`,
`eq_cepm_tg_cap_sys_owed` and `eq_cepm_tg_cap_reg_owed` make each solve year
from `Sw_CEPM_TgCapStartYear` on also count, against every later cap, the
prescriptions due by then that its builds don't yet cover. Prescriptions are
inputs, so no foresight is needed, and the cap is still exactly the reference
run's path. No switch: it applies under `GSw_CEPM_TgCap` 1 and 2.

Evaluated on finished runs before implementing: inactive in AZNM (no
prescriptions after 2026); in VA, `VA_baseline` satisfies it with slack and
`VA_limitre`'s 2026 builds would not have been changed, so the VA 2029
infeasibility is not a prescription overflow. Setup-tested on copies of the
AZNM and VA `_limitre` inputs under `=0`, `=1` and `=2` (system and region
scope). **Not yet tested in a solve.** Design, evaluation and test plan:
[`guidance/tgcap-built-plus-owed.md`](guidance/tgcap-built-plus-owed.md).

**Ported off `pcat` in Sync 2 (2026-11-24).** Upstream `2026.09.21` (#12)
removed the prescription categories, and prescriptions became forced builds of
one tech, vintage, region and year (`prescribed_build(i,v,r,t)`). Builds no
longer count toward later prescriptions, so the owed amount is now a fixed
input: `cepm_presc_owed(tg,r,t,tt)`, the prescriptions due after `t` through
`tt`, summed to the tech group in MW_ac. `CEPM_TGCAP_OWED` and
`eq_cepm_tgcap_owed` were removed, and the other owed equations use the
parameter.

**State mandates (added 2026-11-11).** Prescriptions weren't the only forced
builds. State offshore-wind requirements (`offshore_cap_req`, forced by
`eq_RPS_OFSWind`) and state battery mandates (`batterymandate`, forced by
`eq_batterymandate`) also force a capped group to build, and weren't counted as
owed (the offshore case was raised in Copilot's review of PR #77). Both are now
counted through one set, `cepm_mand` (`ofs`, `bat`), with
`eq_cepm_tgcap_mand_owed` and `eq_cepm_tg_cap_st_mand_owed`, and a new term in
`eq_cepm_tg_cap_sys_owed`. A mandate is a state-level *level*, not a per-region
cumulative minimum, so the regional check is per state. The battery mandate
also counts PV+battery hybrids (`pv` group), so the owed amount is split across
the capped groups that can meet it, and the solver picks the split. Owed
prescriptions are subtracted so a prescribed build isn't counted twice. VA's
mandates rise between the 2029 and 2032 solve years (offshore 2,599 → 3,949.7
MW, battery 275 → 1,350 MW), but in a single-state run with one group per
mandate they can't push a cap over: every build in the group counts toward the
mandate. The accounting matters for runs covering several states under a
system-wide cap, and for the battery mandate once hybrids are on. No current
multi-state CEPM region has a mandate; see the guidance doc's "When the mandate
accounting actually matters". Setup-tested on the VA `_limitre` copy under
`=1`; **not tested in a solve, and not tested with hybrids on (`GSw_PVB=1`)**.

### Departure from convention worth knowing: both rows are non-region rows

The regional file carries an `r` column but is registered with `region_col`
**blank** and `aggfunc`/`disaggfunc` both `ignore`, putting it on
`copy_files.py`'s plain-copy path rather than the region pipeline. This is
deliberate and was reversed from an earlier draft that used
`region_col=r, aggfunc=sum, fix_cols=tg, wide=1`.

The region machinery exists to roll **county-resolution upstream inputs** up to a
run's zones: `write_region_indexed_file` calls
`reeds.spatial.upscale_from_county_to_zone` unconditionally whenever
`aggfunc != 'ignore'`, and that function maps the region column through a
five-digit-FIPS county index. Our cap file is the opposite kind of artifact — it
is harvested from a **completed run at that run's own resolution**, so its
regions are already model regions (`p27`, `z28`, …). The `.map()` would return
`NaN` for every row and the following `groupby` would drop them all, delivering
an **empty** file to `inputs_case/`. Worse, that failure is silent: if the run
also has a system-scope cap, the empty-file guardrail does not fire, and the run
reports success while capping less than asked.

A related consequence: the regional GAMS symbol is a long-format `parameter` in
list form, not a `table`, so both CSVs are long and a header-only file stays
trivially valid under `$onempty`.

**General rule for this fork:** `runfiles.csv`'s region columns are for upstream
county-resolution inputs. Any CEPM file harvested from a finished run is already
at model resolution and belongs on the non-region path.

### Reference:

[`guidance/two-step-re-limited-runs.md`](guidance/two-step-re-limited-runs.md)
(design, decisions D1-D8, and the full test record),
[`guidance/tech-limit-options.md`](guidance/tech-limit-options.md) (why the three
existing mechanisms don't fit), [`known-reeds-issues.md`](known-reeds-issues.md) (the
`eq_growthlimit_absolute` final-year infeasibility),
[`scripts/make_tg_cap.py`](scripts/make_tg_cap.py) (the harvest script)

### What to test in new releases:

- **Is the non-region/region split still keyed on `region_col` being
  blank/`ignore`?** Verified byte-identical at `2026.08.03` and at
  `upstream/main` (`1f73bd23`, 2026-09-01), but this is the single load-bearing
  assumption behind both `runfiles.csv` rows. If upstream ever routes every row
  through the region pipeline, our regional cap goes silently empty.
- **Does `row['filepath'].format(**sw)` still perform the `{cepmtgcapscen}`
  substitution?** That is how a per-batch ceiling reaches a case at all.
- **Is `eq_interconnection_queues` unchanged?** It is both the template these
  equations copy and the anchor they are inserted after. Byte-identical at
  `upstream/main` as of 2026-09-01.
- **Is `cap_new_out`'s definition unchanged?** The equations deliberately mirror
  it term for term; if upstream changes what counts as new capacity, the ceiling
  and the reported quantity stop measuring the same thing. Also byte-identical at
  `upstream/main`.
- **Is `ilr(i)$[valcap_i(i)] = 1` still assigned to every investable tech?** The
  ilr guardrail's premise, and the reason a division by `ilr(i)` is safe.
- **Expect `b_inputs.gms` merge conflicts.** 1,210 lines were touched between our
  base and `upstream/main`; both insertion points will likely need re-placing by
  hand. `c_model.gms` is far calmer (164 lines) and should apply cleanly.
- **Watch the `inputs.h5` migration.** `GAMStype=parameter` rows in
  `runfiles.csv` went 1 → 1 → 11 across `2026.06.18` → `2026.08.03` →
  `upstream/main`, with `write_non_region_file` now routing
  `GAMStype in ['set','parameter']` to `write_csv_to_inputs_h5`. The
  growth-constraint parameters have not moved yet, so the `$include` block is
  still idiomatic. If they do, converting is mechanical: fill
  `GAMStype`/`GAMSname` on our two rows and drop the `$include`.
- **Re-run T2 and T3** from
  [`guidance/two-step-re-limited-runs.md`](guidance/two-step-re-limited-runs.md)
  (test T10). T2 — switch off, byte-identical to a pre-change baseline — is the
  cheap one and catches any accidental coupling. T3 — a run capped at its own
  harvested buildout must reproduce itself — is the one that proves units,
  tech-group mapping and upgrade inheritance all still line up.
- **Repeat T3 with `GSw_CEPM_TgCap=2`.** A run capped at its own per-year
  path must also reproduce itself. That checks the `yeart(tt) <= yeart(t)` bound
  and the harvest's year alignment.
- **Is `reeds.io.get_years()` still reading `modeledyears.csv`?** The per-year
  harvest takes its solve years from it, and the missing-year guardrail assumes
  those match the capped run's `tmodel_new`.
- **Are `eq_forceprescription_power`, `eq_RPS_OFSWind` and `eq_batterymandate`
  unchanged?** The "built + owed" equations count prescriptions and state
  mandates exactly as these do: their `$` guards (copied into
  `cepm_mand_lvl`), what counts toward them (`cepm_mand_w`: all `ofswind`;
  `bcr(i)` of `battery` and `pvb`), and existing plus `inv_cond` capacity. If
  upstream changes any of them, update the matching CEPM terms. A *new* upstream
  constraint that forces a capped group's builds to a rising level needs a new
  `cepm_mand` member, or a capped run can still be forced over its cap.
- **Is `tg_i` membership unchanged for `ofswind`, `battery` and `pvb`?** The
  mandate is charged to the groups holding its techs (`wind-ofs`; `battery` and
  `pv`).

## Interconnection-queue penalty multiplier (`GSw_CapPenaltyMult`)

### Description:

A two-line, default-inert switch that scales `cap_penalty` — the price ReEDS
charges for exceeding an interconnection-queue limit. Default **1** leaves the
shipped $10,000,000/MW untouched, so every existing case is bit-identical.

It exists because `cap_penalty` is the *only* thing giving
`eq_interconnection_queues` any force: `CAP_ABOVE_LIM` is a slack with no upper
bound appearing in that one constraint and in the objective, and nowhere else.
Setting the multiplier to ~0 therefore makes the constraint non-binding and
cleanly answers "how much of this result is the interconnection queue?".

**Use a small epsilon (`0.000001`), not exactly 0.** At exactly 0 the optimizer
has no incentive to minimize `CAP_ABOVE_LIM`, so it can settle on any value at or
above the true violation — and `5_varfix.gms:29` then fixes that arbitrary value
for every later solve year, destroying `cap_above_limit.csv` as a record of the
exceedance. An epsilon pins it to the true violation for a few parts per million
of the objective.

**What it revealed.** Re-running the two-step WECC-SW batch with the penalty off
(`runs/v20260903qoff_*` vs `runs/v20260902t7_*`) confirmed the penalty is ~77% of
the 2026 objective — `z_rep` and `systemcost` reconcile to 0.0% once it is gone —
and, contrary to the original written analysis, showed it **does** change the
buildout: −14.9% PV, +12.6% onshore wind, +157.6% h2, and the two-step headline
result moving from +33.4% to +43.4%.

### Underlying ReEDS files changed:

- `reeds/core/setup/b_inputs.gms` — one assignment immediately after the
  `cap_penalty` load, plus a comment block explaining the epsilon.
- `cases.csv` — one row, `GSw_CapPenaltyMult`, default `1`.

No other plumbing: `reeds.io.write_gswitches` auto-emits `scalar
Sw_CapPenaltyMult` for any numeric `GSw_` switch.

### Reference:

[`guidance/interconnection-queue-and-prescribed-builds.md`](guidance/interconnection-queue-and-prescribed-builds.md)
§4.5 (the measurement) and §5.6 (how to use it)

### What to test in new releases:

- Is `cap_penalty` still loaded from `inputs_case/cap_penalty.csv` at the same
  point in `b_inputs.gms`? The assignment has to come after the load.
- Is `CAP_ABOVE_LIM` still unbounded above and still confined to
  `eq_interconnection_queues` plus the objective? If upstream gives it a bound or
  uses it elsewhere, "multiplier ≈ 0" would stop meaning "constraint off".
- Does `5_varfix.gms` still fix `CAP_ABOVE_LIM` for solved years? That is the
  reason for the epsilon rather than 0.

## Prescribed builds exempted from the interconnection queue (`GSw_CEPM_QueueExempt`)

### Description:

Keeps accumulated historical prescribed builds from consuming
interconnection-queue headroom in an analysis year. Default **0** in `cases.csv`
is upstream behavior and changes nothing; `cases_cepm.csv` sets **3**.

`eq_interconnection_queues` excludes investment before `interconnection_start`
(2025) by filtering on the **solve** year, but prescriptions are compressed into
the first solve year at or after their **online** year. With CEPM's sparse
yearset (2010, 2026, ...) every 2011-2024 prescription lands in the 2026 solve,
passes the filter, and is charged against a queue snapshot (end-2024) that those
projects had already left. Upstream has the same bug; see
[`known-reeds-issues.md`](known-reeds-issues.md#interconnection-queue-constraint-charges-historical-prescribed-builds-against-near-term-queue-headroom-fixed)
for how its own defaults interact with it.

The switch computes `queue_exempt_prescrip(tg,r,t)` and adds it to the queue
limit. Because `eq_forceprescription_power` pins prescribed `INV`, this is
equivalent to removing the exempt prescriptions from the build side.

- `1` — exempt prescriptions online before `interconnection_start`, counted by
  online year. This is what the existing filter intends, made independent of
  the yearset.
- `2` — exempt all prescriptions, so the queue limits only endogenous builds.
  Kept for sensitivity runs only. Upstream's docs say the 2026 queue limits are
  plants with a signed interconnection agreement, which likely includes the
  2025-2026 prescribed projects, so mode `2` frees headroom for builds that are
  already happening.
- `3` — mode `1`, plus 2025+ prescriptions exempted only where they exceed the
  queue limit: `pre + max(0, post(t) − limit(t))`. Prescriptions use up headroom
  up to the limit but never cause an overage. Cells where the generator database
  and the queue snapshot agree behave as in mode `1`. Cells where they disagree
  (prescriptions larger than the queue) are not penalized, but new builds there
  get no headroom until the queue grows past the prescriptions. Those
  disagreements are expected: the queue is an end-2024 snapshot of queue
  requests, while the prescriptions come from a later EIA plant database that
  includes projects outside any queue. In AZNM the biggest is SunZia Wind,
  3,650 MW in p31 (guidance doc §2.1, §5.8).

Only prescriptions after the last solve year below `interconnection_start` are
counted, since earlier ones already land in solve years the filter drops. A
startup `abort` fires if any prescribed category maps to more than one tech
group, which would double-count its exemption.

**Written to survive upstream syncs.** `c_model.gms` is not touched: the limit
is raised in `b_inputs.gms`, only in years that already have queue data, so the
equation's guard and `5_varfix.gms` see exactly what upstream gives them. That
also means upstream's `GSw_QueueConstraintYears` trimming (on `main`, not yet
tagged) applies automatically. The block picks `queue_limit` or `cap_limit` at
compile time with `$ifthen declared`, so upstream's rename (also `main` only)
needs no edit here. If neither exists it `$abort`s with a message pointing at
the block.

### Underlying ReEDS files changed:

- `reeds/core/setup/b_inputs.gms` — one block just after the
  `Sw_CapPenaltyMult` block: the double-mapping `abort` (per tech since Sync 2;
  `tg_pcat` before),
  `last_prequeue_year`, `queue_years`, `queue_prescrip_pre` /
  `queue_prescrip_post`, `queue_exempt_prescrip`, and the limit adjustment.
- `cases.csv` — one row, `GSw_CEPM_QueueExempt`, default `0`.
- `cases_cepm.csv` — `GSw_CEPM_QueueExempt = 3` in the default column.

`reeds.io.write_gswitches` auto-emits `scalar Sw_CEPM_QueueExempt`.

### Reference:

[`guidance/interconnection-queue-and-prescribed-builds.md`](guidance/interconnection-queue-and-prescribed-builds.md)
§4.1 (the problem) and §5.8 (the fix);
[`known-reeds-issues.md`](known-reeds-issues.md#interconnection-queue-constraint-charges-historical-prescribed-builds-against-near-term-queue-headroom-fixed)

### What to test in new releases:

- Does `eq_interconnection_queues` still filter on `yeart(tt) >=
  interconnection_start`, and does `prescribed_build` (`noncumulative_prescriptions`
  before Sync 2) still compress gap-year prescriptions into the next solve year? If upstream starts filtering
  by online year, mode `1` becomes redundant. Mode `3`'s overage-only part
  still applies, so keep the block, but the pre-2025 half can go.
- Is the queue limit still loaded before this block, and still named
  `queue_limit` or `cap_limit`? The `$abort` catches a third name, not a
  load that moves after the block. If it moves after, the adjustment would be
  overwritten silently. Check the rebuilt limit, e.g. `display` it, after a sync.
- Is the equation's guard still "any queue data in year `t`"? `queue_years`
  copies it.
- Mode `3` compares against the limit *before* the block adjusts it. Keep the
  `queue_exempt_prescrip` assignment above the limit adjustment.
- Is prescribed `INV` still pinned to `prescribed_build` by
  `eq_forceprescription_power`? The exemption relies on that being a constant.
- Do `prescribednonrsc(i,v,r,allt)` / `prescribedrsc(i,v,r,allt)` still carry
  the online year in their last index, and does the `abort` still pass (each
  prescribed tech in one `tg`)?
- With switch `0`, the queue limit should be identical to upstream.

# CEPM documentation and functionality

## GitHub repo-level ENABLE_GAMS_CI variable and workflow changes

### Description:

The `run-ReEDS` and `run-R2X` CI jobs need a GAMS license, which GitHub-hosted
runners do not have. Both jobs are gated on a repo-level **configuration
variable** so they can be toggled without a commit; those checks are instead
reproduced on-prem per
[`guidance/internal-ci-testing.md`](guidance/internal-ci-testing.md).

The gate reads `vars.ENABLE_GAMS_CI`, which is populated **only** from
GitHub-side configuration (Settings → Secrets and variables → Actions →
Variables, or `gh variable set`) — never from anything declared in the workflow
file. It is currently `false`, so both jobs skip on every push and PR.

Two footguns worth knowing. An unset variable evaluates to an empty string rather
than erroring, so deleting it silently skips both jobs while still reporting a
green check. And the comparison is a case-sensitive string match against
`'true'`, so `True`, `TRUE`, or `1` will not enable it.

### Files included:

- `.github/workflows/python-app.yaml` — `if:` conditions on the `run-ReEDS` and
  `run-R2X` jobs, plus a comment in the workflow-level `env:` block recording
  where the variable actually lives. (An earlier revision also set
  `ENABLE_GAMS_CI: 'false'` as a workflow `env:` value; that had no effect,
  since `env:` populates the `env` context and not `vars`, and it has been
  replaced by the comment.) The three `# zizmor: ignore[self-repository]`
  comments RMI added in `11efac87` were dropped in Sync 2: upstream #208
  switched actionlint to `kjanat/actionlint` v1.13.0 (a third-party fork that
  upstream calls temporary), which accepts the `$/...` syntax, and we now use
  upstream's `$/.github/actions/setup-reeds-env` lines.

### Reference:

[`guidance/internal-ci-testing.md`](guidance/internal-ci-testing.md); current
value via `gh variable list --repo RMI/ReEDS-CEPM`

### What to test in new releases:

- Did upstream rename, split, or add GAMS-dependent jobs? Any new job needing
  GAMS must get the same `vars.ENABLE_GAMS_CI` gate, or it will fail on every PR.
- Do the existing `if:` conditions survive the rebase? A merge that takes
  upstream's side restores unconditional execution and turns CI red.
- Does the variable still exist at the repo level? It is not version-controlled,
  so it can be deleted without leaving any trace in the repo.
- Is `.github/workflows/workflow-quality.yaml` still on `kjanat/actionlint`, or
  has upstream moved back to `rhysd/actionlint`? The `actionlint` check on a PR
  that touches `.github/` is the test that `$/` still parses.

## Using uv instead of mamba for environment/package management

### Description:

CEPM manages the Python environment with [uv](https://docs.astral.sh/uv/) rather
than conda/mamba. Upstream ships `environment.yml`; we keep that file for
reference and upstream parity but resolve dependencies from `pyproject.toml` /
`uv.lock`, pinned to Python 3.14 as of the August 2026 sync (previously 3.11 —
see the "Python 3.14 / August 2026 environment sync" section below). Because
ReEDS itself expects conda-style environment variables, `run_cepm.ps1` sets
`CONDA_DEFAULT_ENV=reeds` (matching upstream's `environment.yml` name; this was
`reeds2` before the August 2026 sync) and `CONDA_PREFIX` to the uv venv path so
the model's own checks pass.

`environment.yml` and `pyproject.toml` are kept in sync **by hand**, with drift
reported by [`scripts/check_env_sync.py`](scripts/check_env_sync.py) against a
known-accepted allowlist.

### Files included:

- `pyproject.toml` — project metadata and dependencies
  (`requires-python = "==3.14.*"`)
- `uv.lock` — resolved lockfile
- `.python-version` — `3.14`, written by `uv python pin`. Note this file is both
  committed *and* listed in `.gitignore`; because it is tracked, the ignore rule
  has no effect. Worth reconciling one way or the other.
- `hourlize/pyproject.toml` — trailing-whitespace cleanup only
- `.gitignore` — ignores `.python-version`, `.markdownlint.json`, and
  `ReEDS.egg-info/`
- [`scripts/check_env_sync.py`](scripts/check_env_sync.py) — drift checker
- [`guidance/UV_MAMBA_GUIDE.md`](guidance/UV_MAMBA_GUIDE.md) — the sync procedure
  and accepted-drift list

### Changes made in the August 2026 Python 3.14 sync

Upstream's `environment.yml` moved from Python 3.11 to 3.14 and bumped ~25
package pins (most notably `pandas` 2.0→3.0 and `numpy` 1.26→2.5) as part of
the same release. Reconciling `pyproject.toml`/`uv.lock` to match surfaced
several real, only-discoverable-by-actually-running-`uv lock` issues, in the
order hit:

1. **`rmi.etoolbox` removed entirely.** It pins `pandas>=1.4,<2.4`, which is
   flatly incompatible with the new `pandas==3.0.*` floor — there is no version
   of pandas that satisfies both, so this isn't a version-tuning problem. Not
   imported anywhere in this repo (`reeds/`, `postprocessing/`, `CEPM/`, or any
   tracked notebook), so removed rather than pinned to an incompatible range.
2. **`docs` extra (`sphinx`, `myst-parser`, `sphinx-rtd-theme`,
   `sphinxcontrib-bibtex`) removed.** The actual documentation build
   (`.github/workflows/build-docs.yaml`) installs its own dependencies directly
   via a standalone `pip install` on Python 3.12 — it never reads
   `pyproject.toml`/`uv`/`environment.yml` at all. Since `run_cepm.ps1` only
   ever runs `uv sync --extra dev`, these packages were never actually
   exercised by anything that runs in practice.
3. **`fiona` kept, but platform/version-conditioned.** `environment.yml` itself
   declares `fiona=1.10 # for interactive maps` — this is upstream's package,
   not RMI's, so the version was kept matched rather than bumped or dropped.
   No prebuilt `fiona==1.10.*` wheel exists for Python 3.14 on any platform
   (checked on PyPI 2026-09-29), so installing it means building from source,
   which requires GDAL on PATH. That isn't set up on RMI dev machines. Marked
   `"fiona==1.10.*; sys_platform != 'win32' or python_full_version != '3.14.*'"`
   so it stays declared but doesn't block a Windows `uv sync`; Linux/HPC still
   builds it from source and needs GDAL there. Nothing in this repo imports
   `fiona` directly, and
   `geopandas` 1.1+ uses `pyogrio` as its I/O backend instead, so this doesn't
   affect any actual model or postprocessing code path.
4. **`pyproj` bumped 3.6.1 → 3.8.0.** Same root cause as `fiona` (no Windows
   wheel at the old pin, needs PROJ on PATH to build from source) — but unlike
   `fiona`, `pyproj` has no `environment.yml` entry to stay consistent with, so
   it was simply bumped to a release that already ships a Windows/cp314 wheel,
   rather than marker-excluded.
5. **`pillow==12.3.*` added explicitly.** A different failure mode: `python-pptx`
   pulls in `pillow==9.5.0` transitively, and that specific old release
   (mid-2023) fails to build under Python 3.14 with an internal `KeyError` in
   its own `setup.py` — not a missing system library, just staleness. Pinned a
   current release with a real cp314 wheel instead of relying on
   `python-pptx`'s own floor.
6. **`check_env_sync.py` allowlist cleanup**: `proj`, `pyyaml`, and the old
   `pytables`/`tables` version gap all resolved on their own as part of this
   sync (confirmed via the script's own "no longer drifts" output) and were
   removed from `KNOWN_DRIFT_*`. Added `python-abi` to `CONDA_ONLY_OK` (conda
   ABI-tagging metadata, not a real pip package) and `pyproj`/`networkx` to
   `UV_ONLY_OK` (RMI-only, no `environment.yml` equivalent, kept intentionally
   despite being unused anywhere in this repo).
7. **`check_env_sync.py` parser fix**: `split_conda_spec()` only recognized
   `==`/`=` as separators, so a range constraint like upstream's `sphinx<9`
   couldn't be parsed at all — it was silently treated as one unmatched name
   instead of `sphinx` with no comparable version, producing a spurious
   "drift" line every run. Extended to also recognize `<`, `<=`, `>`, `>=`
   (version comes back `None` for range operators, which `versions_align()`
   already treats as "nothing to compare" rather than a mismatch).
8. **`run_cepm.ps1`**: its own Step 4 pin-check hard-coded `3.11` in ~6 places
   and would forcibly re-pin back to it — this actively broke the bootstrap
   once `pyproject.toml` moved to `3.14` (`uv python pin 3.11` fails outright
   against a `requires-python = "==3.14.*"` project). Updated to check/pin
   `3.14` instead. Also renamed `CONDA_DEFAULT_ENV` from `reeds2` to `reeds`
   (matching `environment.yml`'s `name: reeds`) — this specific rename wasn't
   itself blocking anything (`runreeds.py`'s check is a substring match, and
   `'reeds'` is contained in `'reeds2'`), but was already known to be stale and
   is now consistent. Matching doc updates in `README.md` and `AGENTS.md`.

**GAMS 44.4.0 compatibility — tested, not just assumed.** The one risk that
couldn't be resolved by reading files: does `gamsapi`/`gdxpds` 4.0.0, built for
Python 3.14, actually work against the GAMS 44.4.0 engine this repo is pinned
to? Upstream tests on GAMS 49.6.0/51.3.0 (see the GAMS compatibility section
above), not 44.4.0, so this combination had no existing evidence either way.
Tested directly: read a real GDX file from a completed `USA_fasterish` run
(1444 symbols, all correct) and round-tripped a fresh write/read — both
succeeded. Not yet tested: the actual GAMS compile/solve step itself
(`a_createmodel.gms`/`3_solve_oneyear.gms`), which runs as a direct `gams.exe`
subprocess rather than through these Python bindings, so is inherently less
exposed to a Python version change — a full case run (`USA_faster`) is the
real end-to-end confirmation.

### Reference:

[`guidance/UV_MAMBA_GUIDE.md`](guidance/UV_MAMBA_GUIDE.md),
[`scripts/check_env_sync.py`](scripts/check_env_sync.py)

### What to test in new releases:

- Does the environment still resolve? Run `uv sync --extra dev` on a clean
  checkout.
- Did Python version expectations change again? If upstream's `environment.yml`
  moves off 3.14, update `requires-python` and `.python-version` together.
  `run_cepm.ps1` reads the pin from `pyproject.toml`, so it needs no change.
- Did upstream add, remove, or re-pin any dependency in `environment.yml`? Each
  change has to be mirrored into `pyproject.toml` by hand; run
  `check_env_sync.py` and reconcile anything not on the allowlist.
- Has any cp314 wheel shipped for `fiona==1.10.*`? If so, drop the marker.
- Has upstream adopted its own root `pyproject.toml`? If so, ours conflicts
  directly and needs merging rather than overwriting.
- Does ReEDS still read `CONDA_DEFAULT_ENV` / `CONDA_PREFIX`? If upstream drops
  those checks, the shims in `run_cepm.ps1` can go.

## run_cepm helper script

### Description:

A PowerShell wrapper that runs the whole CEPM setup-and-launch sequence in one
command: verifies GAMS is on `PATH` and licensed, verifies Julia is exactly
1.12.1, sets the conda-style environment variables ReEDS expects, pins Python
to the version read from `pyproject.toml`'s `requires-python` and runs
`uv sync --extra dev`, instantiates Julia dependencies (offline
fast path first, full instantiate as fallback), warns on `environment.yml` to
`pyproject.toml` drift, then launches `runreeds.py` forwarding all remaining
arguments. It also sends best-effort ntfy.sh notifications (topic
`rmi-cepm-runs`) before and after the run.

It intercepts `-b/--BatchName` and `-c/--cases_suffix` so it can name them in
notifications, then forwards them to `runreeds.py` unchanged. Bootstrap-only
flags: `-y/--bypass` (skip `uv sync` and Julia instantiate), `-q/--quiet` (no
notifications), `-u/--user <name>`, `-x/--compare-cases`, `-o/--compare-only`,
and `-m/--multistep <stem>` (plus `--harvest-args`).

`-m/--multistep` replaces the single `runreeds.py` call with the two-phase
baseline-constrained sequence — run `<stem>_baseline`, harvest a capacity ceiling
from its outputs, then run `<stem>_limitre` and `<stem>_optimized` under one batch
name — using the tech-group caps documented above. Two behaviors of
`runreeds.py` make this less trivial than it looks, and both are worked around
rather than fixed: it **returns exit code 0 even when a case's solve aborted**, so
phase A is gated on `outputs/outputs.h5` existing rather than on the exit code;
and it **prompts interactively for a worker count** whenever more than one case is
requested, which would hang a background run, so phase B is given
`--simult_runs 2` explicitly. Per-batch generated files (the cap CSVs and a cases
file) are deleted in a `finally`.

### Files included:

- [`../run_cepm.ps1`](../run_cepm.ps1) — the script; lives at the repo root so it
  is callable as `.\run_cepm.ps1`
- [`scripts/check_env_sync.py`](scripts/check_env_sync.py) — invoked at step 7

### Reference:

[`../run_cepm.ps1`](../run_cepm.ps1), [`scripts/`](scripts/), and the quick-start
section of the [root README](../README.md)

### What to test in new releases:

- Does the environment still resolve? Did Python version expectations change? Do
  we need to change the environment variables that the script automatically
  sets?
- Has the required Julia version moved off 1.12.1? The script hard-fails on any
  other version; check `JULIA_VERSION` in `.github/workflows/python-app.yaml`
  and upstream's install docs.
- Have `runreeds.py`'s flags changed — particularly `-b/--BatchName` and
  `-c/--cases_suffix`, which the script parses itself, and any new short flag
  that could collide with `-y`, `-q`, `-u`, `-x`, `-o`, or `-m`?
- Is `runreeds.py` still the entry point, still at the repo root, still under
  that name?
- Is `startyear` still derived from the first `yearset` year and required to be
  2010 (upstream #12, `reeds/inputs.py` and `runreeds.py`'s
  `check_compatibility()`)? `CEPM/scripts/get_batch_info.py` and
  `multistep_cases.py` pass `compare_cases.py --startyear` as the first
  `yearset` year **after** 2010, which depends on that rule. Dry-run
  `cases_cepm.csv` with `runreeds.py -t` to confirm every case still passes.

## CEPM documentation

### Description:

CEPM-specific documentation is collected under [`CEPM/`](./README.md) rather than
scattered through the upstream tree, so the fork's surface area stays reviewable
against upstream. Two documentation files nonetheless live in upstream locations,
because that is where readers and tools look for them.

### Files included:

- `README.md` (repo root) — rewritten as "ReEDS for CEPM": what CEPM is and how
  it differs from ReEDS, a CEPM quick-start (uv/Python, GAMS, Julia, environment
  setup, large input files, PowerShell runtime, running the model), and a
  troubleshooting section.
- `AGENTS.md` (repo root) — coding-agent guide: project structure, environment,
  build/run commands, testing, run flow, code style, debugging notes, key
  subsystems, data handling, and git workflow.
- `CONTRIBUTING.md` (repo root) - Added a short preamble to guide CEPM contributors.
- [`CEPM/`](README.md) — everything else, indexed by
  [`CEPM/README.md`](README.md).

Two `CEPM/` files worth calling out because they are new or renamed:

- [`batch-log.md`](batch-log.md) (added 2026-09-04) — the in-repo record of what
  each notable batch ran, changed and showed. `runs/` is gitignored and archived
  to VM_Outputs, so without this there is no durable account of past runs.
- [`known-reeds-issues.md`](known-reeds-issues.md) — **renamed from
  `known-issues.md`, 2026-09-04.** The new name states the scope: issues with the
  *function of the underlying repo*, not with a scenario or a result. Anything
  wrong with a result now goes in `batch-log.md`. Old links to
  `CEPM/known-issues.md` are dead.

### Reference:

[`CEPM/README.md`](README.md)

### What to test in new releases:

- Did upstream substantially rewrite the root `README.md`? It will conflict every
  time; decide deliberately whether to re-apply the CEPM version or merge
  upstream's new content into it.
- Has upstream added its own `AGENTS.md` or `CLAUDE.md`? If so, merge rather than
  overwrite.
- Do the quick-start steps still work end to end on a clean clone — particularly
  the install commands, the Julia version, and the large-input-file instructions?
- Do the CEPM docs still describe reality? On a rebase, re-check
  [`known-reeds-issues.md`](known-reeds-issues.md)'s "Fixed upstream?" verdicts, which are
  pinned to a specific upstream tag.
- Is the `CONTRIBUTING.md` guidance still up-to-date?

## Custom cases files, including cases_cepm.csv

### Description:

CEPM's own case definitions, kept in a separate file rather than as edits to
upstream's `cases.csv`. `runreeds.py` already supports this through its
`cases_{suffix}.csv` convention, so the file is picked up with `-c cepm` /
`--cases_suffix cepm` and needs **no upstream code change** — `cases.csv` stays
as the untouched switch-defaults reference.

Current cases: `st-AZNM_{baseline,limitre,optimized,dcloco2}`,
`st-MSALGA_{baseline,limitre,optimized,dcloco2}`,
`NM_optimized_{2yrs,3yrs,LLtest}`, `USA_gas_mvp_NOTE-DEPRECATED`, and
`USA_optimized_mvp`. Set a case's `ignore` row to `1` to skip it.

**`_dcload` was removed for both stems, 2026-09-03.** `<stem>_optimized` — added
for the two-step workflow — was an exact copy of `<stem>_dcload`: the same
scenario under two names, because the `_optimized` convention postdates
`_dcload`. `_optimized` is the surviving name. The `_dcloco2` columns are
independent and unaffected; completed runs under the old names are untouched.

Both `WECC-SW` and `SERTP` therefore support `run_cepm.ps1 -m <stem>` as of
2026-09-03. The remaining stems (`NM_*`, `USA_*`) do not, and `-m` will refuse
with a clear message naming the missing columns.

Two things to know about the two-step columns. They are reached through
`run_cepm.ps1 -m`, which uses `-s` and therefore overrides `ignore`, so they are
marked `ignore=1` and never picked up by an ordinary `-c cepm` batch.
`st-AZNM_limitre` also ships with `GSw_CEPM_TgCap=1` and inherits `cepmtgcapscen=none`,
which means running it *without* `-m` (i.e. without a harvested ceiling)
deliberately aborts at the empty-cap-files guardrail rather than solving
uncapped — that is the safety property, not a misconfiguration.

**`GSw_H2Combustion` and `GSw_H2CombinedCycle` are set to 0** for every CEPM case
(as this file's "Default Value", 2026-09-03). `tg 'h2'` is `h2_combustion(i)` --
plants that BURN hydrogen -- and `GSw_H2` (production) being 0 does not disable
them; they were building H2-CC fuelled at an exogenous price via
`h2combustionfuelscen` with no hydrogen system modelled. `GSw_H2Combustion=0`
alone is sufficient: it bans the whole `h2_combustion` subset including upgrade
techs, so `GSw_H2Combustionupgrade` needs no change. Measured effect on results:
**none** -- H2-CC converts to gas-CC one-for-one and the two-step headline moves
0.01 points (see
[`guidance/interconnection-queue-and-prescribed-builds.md`](guidance/interconnection-queue-and-prescribed-builds.md)
§4.6). It is an interpretability choice, not a modelling correction.

**`cleanup_level` is deliberately 0 for every case — do not raise it.**
`runreeds.py`'s `#%% User warnings` block blocks on `input('Proceed? y/[n]: ')`
(defaulting to `n`, which quits) whenever **any** case in the file has
`cleanup_level >= 1` and `--skip_checks` was not passed. The check runs at
launch, and because `-s` leaves ignored cases in `df_cases` (see the
`# If no --single/-s, drop the ignored cases` block) it scans *every*
column — not just the ones being run. So a single `cleanup_level=2` anywhere in
this file hangs a background or CI run, including any `-m` batch, on a prompt
that is never displayed.

### Files included:

- `cases_cepm.csv` — the case definitions

### Reference:

[`preprocessing/`](preprocessing/) for the inputs these cases select;
[`guidance/reeds-data-sources.md`](guidance/reeds-data-sources.md) for how a
switch value becomes an input file path

### What to test in new releases:

- Did any switch we set get **renamed, removed, or have its `Choices`
  tightened**? `runreeds.py` validates every requested case's switches up front,
  so one stale switch name blocks the entire launch batch.
- Did upstream change a switch's **default**? Blank cells in `cases_cepm.csv`
  inherit from `cases.csv`, so an upstream default change silently changes our
  cases.
- Is the `cases_{suffix}.csv` convention still supported by `runreeds.py`?
- Re-run at least one case through `copy_files.py` to confirm the switch
  combination still initializes.

## RMI test cases (`cases_RMI-test.csv`)

### Description:

**RMI scenario testing happens in `cases_RMI-test.csv`** (added 2026-10-06),
run with `-c RMI-test`. Like `cases_cepm.csv`, it needs no code change. It holds
only RMI's own test cases. Each one is built on upstream's test-case setup:
switches left blank take the file's `Default Value` column, then `cases.csv`'s
defaults. It currently has one case, `USA_fasterish`, a faster national smoke
test (`country/USA`, `z54`, `2010..2050..10`).

`cases_test.csv` is identical to upstream. RMI's test cases and edits used to
live in it; they moved here on 2026-10-06. Upstream's `Pacific` again runs by
default under `-c test`. See [`sync-log.md`](sync-log.md) (Sync 1) for how the
file was reconciled before that.

Add and edit RMI test cases here, not in `cases_test.csv`. This file does not
pick up upstream's later changes to `cases_test.csv`. If an upstream change
breaks it, such as a renamed switch or a value that is no longer valid, fix the
affected cells.

### Files included:

- `cases_RMI-test.csv`

### Reference:

[`sync-log.md`](sync-log.md) (Sync 1)

### What to test in new releases:

- Take the new tag's `cases_test.csv` whole:
  `git show <tag>:cases_test.csv > cases_test.csv`.
- Dry-run `cases_RMI-test.csv` against the new switch set:
  `uv run python runreeds.py -b synccheck -c RMI-test -t`. That catches renamed
  or removed switches and values that are no longer valid. Fix only the cells
  that break. Blank cells inherit defaults, so an upstream default change can
  also quietly change these cases.

# Resolved upstream

Patches this fork once carried that a later upstream release made unnecessary.
They are no longer in the code and are kept here for history. The sync that
retired each one is recorded in [`sync-log.md`](sync-log.md).

## GAMS compatibility (Error 579) — retired in Sync 2 (`2026.09.21`)

**Resolved by:** upstream #181, "Add backwards compatibility for older versions
of GAMS" (first released in `2026.09.08`). Upstream's `h5_to_gdx.py` now writes
`autocode/b_declare_load_sets.gms` / `b_declare_load_parameters.gms`, declaring
and loading each symbol together with primary sets first, and upstream's setup
docs state compatibility without modification for GAMS ≥ 44.2.0. In Sync 2 we
took upstream's `h5_to_gdx.py` (now identical to upstream) and its
`b_inputs.gms` include lines, and deleted `write_sets_declare_and_load()` and
the `CEPM CHANGE` block. A GAMS 44.4.0 model run confirming the upstream fix is
part of the Sync 2 validation; if it fails with Error 579, the RMI patch can be
restored from `pre-sync-2026-09`.

### Description of issue:

Our GAMS install is pinned to **44.4.0**. Upstream's h5-to-GDX pipeline generated
GAMS code that declared *every* set (`b_declare_sets.gms`) before `$loadDCR`-ing
*any* set (`b_load_sets.gms`). On 44.4.0 that ordering is illegal: once a set has
been referenced as another set's domain, GAMS refuses to load it, raising
`Error 579` ("Cannot clear a set used as a domain or used in lag/ord
operations"). The result was 16x Error 579 and `*** Status: Compilation error(s)`
in `a_createmodel.gms`, hitting **every** case that reached model compile,
regardless of switches. GAMS 45.6.0 lifted the restriction, so upstream did not
see this on its own toolchain.

### Files changed (before Sync 2):

- `reeds/input_processing/h5_to_gdx.py` — new `write_sets_declare_and_load()`
  emitted a single `autocode/b_sets.gms` that declared and loaded each set one at
  a time (primary sets first, then domain-dependent subsets), replacing the
  separate `b_declare_sets.gms` / `b_load_sets.gms` pair.
- `reeds/core/setup/b_inputs.gms` — included `autocode/b_sets.gms` inside the
  `$gdxin` block instead of the old declare-then-load pair, wrapped in
  `BEGIN/END CEPM CHANGE` markers.

### Reference:

[`guidance/GAMS_ERROR_579_INVESTIGATION.md`](guidance/GAMS_ERROR_579_INVESTIGATION.md),
[`known-reeds-issues.md`](known-reeds-issues.md#resolved-upstream)

### What to test in new releases:

- If a future release changes how `h5_to_gdx.py` writes the declare/load code,
  check that it still loads each set before any later set uses it as a domain;
  otherwise Error 579 returns on GAMS 44.4.0.
