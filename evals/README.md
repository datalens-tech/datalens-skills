# Evals

Curated test sets for the skills in this repo — the **specs of intended behavior**. Version and
review them in PRs. Optimizer/run *outputs* (timestamped logs, HTML reports) are throwaway and stay
untracked under `.skill-creator/`.

Two kinds live here, per skill.

## `datalens-platform/`

`triggering.json` contains 33 English and Russian requests: 23 positive and 10
negative cases. They cover the six components named in `datalens`'s DataLens
Platform section, unsaved long-running Trino queries through the API, mixed BI/DLP
work, prior conversation context (including CloudEnv
without an explicit DLP name), BI-only requests mentioning Trino or Airflow, RLS,
and standalone Trino/Spark/Airflow. The original 16 DLP cases are preserved.
Eleven cases also specify `should_load_sdk`: five require platform and SDK together,
two require SDK without platform, and four require neither. Existing upstream
scenarios in other eval sets retain their original text, language, and labels.

Evaluate the same cases in two independent, label-blind runs:

1. **catalog:** choose from the descriptions of every available repository skill.
2. **router:** choose using the full `datalens` instructions, including its short
   platform section and execution-interface guidance.

Prepare inputs without expected labels or scope tags:

```bash
python evals/datalens-platform/grade_routing.py --prepare catalog --output-dir .skill-creator/platform-eval
python evals/datalens-platform/grade_routing.py --prepare router --output-dir .skill-creator/platform-eval
```

Give each input JSON to a fresh model/evaluator with access only to that input.
Use the same model/settings for both stages, record them with the outputs, and do
not expose labels, another stage's answers, or earlier conversations. The evaluator
returns one `{id, should_trigger, should_load_sdk, reason}` object per request;
the two skill decisions are independent booleans. Optional per-request `context`
contains prior conversation, not an expected answer. No request is executed;
there are no live platform calls. Then grade the outputs:

```bash
python evals/datalens-platform/grade_routing.py --predictions .skill-creator/platform-eval/catalog-decisions.json
python evals/datalens-platform/grade_routing.py --predictions .skill-creator/platform-eval/router-decisions.json
```

Accept a run only if both stages have zero false positives and zero false negatives
for platform activation and all explicitly labelled SDK decisions. A case fails
when either required decision is wrong; selecting only one skill for a joint case
therefore fails even when platform activation is correct. SDK decisions in older
cases without `should_load_sdk` are recorded but not scored.
The scorer rejects missing, duplicated, extra, and non-boolean decisions. It does
not simulate a model with keyword matching or manufacture predictions. Results
measure routing decisions on this finite set; they do not prove automatic loading
in every agent runtime or correctness of the DLP workflows. Native loading needs a
separate runtime integration test. Record unrun stages as **not run**.

Manifests record input hashes and hashes of the skill files, case set, and grader.
Record evaluator configuration alongside them and verify hashes against the exact
revision being reported; do not reuse a pass after a source change.
Keep model outputs and reports untracked in
`.skill-creator/`. Run the case validation and scorer unit tests locally:

```bash
python evals/datalens-platform/grade_routing.py --validate-cases
python -m unittest discover -s evals/datalens-platform -p 'test_*.py'
```

`native-api-behavior.json` contains two offline behavior scenarios for native
Airflow and Iceberg REST Catalog requests. They cover service URL discovery, IAM
authentication, API version checks, catalog prefixes, and pagination. Give the
evaluator the full `datalens-platform` skill and one prompt without its
`expected_output` or `assertions`, then assess each assertion using human or model
judgement. The scenarios use synthetic fixtures; do not make live API calls or
modify platform resources.

## `datalens-yc-rls-resolve/`

### `triggering.json` — *should the skill fire?*

20 realistic queries labelled `should_trigger` true/false: RLSv2 subject-id resolution, legacy
`rls` migration, Yandex Cloud Organization users/groups, auth and permission failures, plus
near-misses such as generic database RLS, IAM administration, chart filtering, and non-cloud
DataLens installations. Run it after changing the skill description:

```bash
python -m scripts.run_loop \
  --eval-set evals/datalens-yc-rls-resolve/triggering.json \
  --skill-path skills/datalens-yc-rls-resolve \
  --model <model-id> --holdout 0.4 --verbose
```

### `behavior.json` — *does resolution and conversion stay correct and safe?*

Five cases cover mixed subject types, legacy conversion, safe auth recovery, permission denial,
and unresolved subjects. These cases require human or model judgement. The bundled offline test
suite mechanically checks parsing, normalization, RLSv2 assembly, CLI naming, and error handling:

```bash
python skills/datalens-yc-rls-resolve/tests/test_rls_tool.py
```

## `datalens-html-pages/`

### `triggering.json` — *should the skill fire?*

Realistic queries labelled `should_trigger` true/false: when `datalens-html-pages` should fire,
and the near-misses where it should not (chart-markup, dashboard embedding, generic CSP/sandbox
questions, plain offline HTML reports, …). The reference set for tuning the frontmatter
`description`. Bare-array format, as the skill-creator optimizer expects.

Runs against a live model (`claude -p`), so **not** in CI — run periodically, and after any
`description` change:

```bash
python -m scripts.run_loop \
  --eval-set evals/datalens-html-pages/triggering.json \
  --skill-path skills/datalens-html-pages \
  --model <model-id> --holdout 0.4 --verbose
```

### `behavior.json` — *is the page correct and publication complete?*

Test cases (prompt → assertions) describing what a good generated page looks like: self-contained,
passes the linter, inlines data instead of fetching, reads theme/lang from the query, exports via
`postMessage`, no blocked storage, etc. Each assertion is tagged:

- **`"auto": true`** — checked mechanically by `grade_report.py` (the assertion `id` matches a
  check the grader runs).
- **`"auto": false`** — needs human/LLM judgement (does the chart actually render, is the RU/EN
  copy coherent, …).

`fixtures/broken-report.html` is the deliberately-broken input for the "fix it" case (#2).

Generating a page needs a live model, so that step is manual; grading the result is mechanical:

```bash
# 1. have the skill generate a page for a case's prompt, then:
python evals/datalens-html-pages/grade_report.py path/to/generated.html
```

`grade_report.py --self-test` grades the **shipped template** — it must pass every mechanical
check, so it doubles as a regression guard on the exemplar (and runs in CI).

The publication cases run against mocked clients or supplied results, never live writes, and have
only manual assertions.

## `datalens/` and `datalens-sdk/`

### `triggering.json` — *which of the DataLens skills fires?*

Same bare-array format and same runner as above. These two matter more than a
per-skill set usually would, because the DataLens skills share a vocabulary — "дашборд", "датасет",
"чарт" appear in all of them — and the only thing keeping them apart is how each `description` is
worded. `datalens` is phrased definitionally ("what is a dataset", "which installation", "what
should we automate this with"); `datalens-sdk` is phrased imperatively ("build it", "the script
fails with 409"). Nothing enforces that split but these sets.

`datalens/behavior.json` covers object-ID extraction from URLs, including URLs with a readable
suffix, URLs containing only the object ID, short root-level dashboard URLs, and ambiguous URLs
where `Copy ID` or the API `id` field is authoritative. These cases require human or model
judgement.

So the `should_trigger: false` half of each file is deliberately the *siblings'* territory rather
than unrelated noise: `datalens/` is fed SDK tasks and HTML-report tasks, `datalens-sdk/` is fed
orientation questions and "SDK or MCP?" Add a case here whenever a `description` changes.

```bash
python -m scripts.run_loop \
  --eval-set evals/datalens/triggering.json \
  --skill-path skills/datalens \
  --model <model-id> --holdout 0.4 --verbose
```

The Yandex Team skills are distributed from a separate internal repository and carry their own
triggering sets there, including the near-misses that point back at these two — an on-premise
endpoint question must not pull in the internal overlay, and a `yandex-team.ru` one must.

`datalens` routes and its behavior eval checks that URL-derived object IDs are not confused with
readable suffixes, that short dashboard URLs are recognized, and that ambiguous URLs do not lead to guessed IDs. `datalens-sdk` defers to
instructions that ship inside the SDK package and are
graded in that repository. The behaviour worth testing for `datalens-sdk` is that the agent
actually resolves and reads the package instructions instead of improvising an API — worth adding
once the package ships them.

## `datalens-onprem-install/`

`triggering.json` has 22 examples for commercial On-premises administration and
nearby tasks owned by other skills, including the Open Source edition.
`behavior.json` has 11 scenarios for existing installs, API and login changes,
TLS, backups, updates, shared clusters, custom releases, and external Secrets.
These are specifications for human or model evaluation, not completed test runs.
Use fixtures or a disposable environment; do not change a live installation.
The skill itself remains a single `SKILL.md`; these eval files are not loaded by it.

## What runs in CI

Only the deterministic checks (see [`../.github/workflows/validate.yml`](../.github/workflows/validate.yml));
the model-in-the-loop *generation* evals above are run by hand.

- `node scripts/validate_skills.mjs` — frontmatter + naming
- `python evals/datalens-platform/grade_routing.py --validate-cases` and
  `python -m unittest discover -s evals/datalens-platform -p 'test_*.py'` — DLP
  case validation, grader behavior, joint SDK selection, and label-free inputs
- `bash tests/datalens-sdk/test_bootstrap.sh` — interpreter selection, manager ownership, and the
  SDK install/upgrade consent protocol
- `python skills/datalens-yc-rls-resolve/tests/test_rls_tool.py` — offline RLS parsing, resolution,
  conversion, CLI naming, and error handling
- `python skills/datalens-html-pages/scripts/validate_page.py --self-test` + linting every shipped page
- `python evals/datalens-html-pages/grade_report.py --self-test` — the template still demonstrates
  every behavior the skill teaches
