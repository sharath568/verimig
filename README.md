# VeriMig — verification-gated LLM migration from Sybase ASE to SQL Server

VeriMig is the research artifact for the paper *"VeriMig: A Verification-Gated LLM Framework for Sybase ASE to SQL Server Migration"* by Prasad Manda, Sharath Chandra Kampili, and Pramod Begur Nagaraj, accepted at the 2026 International Conference on Artificial Intelligence Centric Systems, Services, and Applications (AISSA), IEEE. Preprint: [arXiv:2612.04670](https://arxiv.org/abs/2612.04670).

Release `v1.1-camera-ready` matches the results in the paper.

It translates SAP ASE (Sybase) T-SQL to SQL Server using **local LLMs**. Each translation is graded by four gates:

| Gate | Checks | Feeds the repair loop? |
|---|---|---|
| G1 deploy | The candidate deploys in a fresh SQL Server 2022 database | yes (error text) |
| G2 residual lint | No ASE-only constructs remain (`verimig/taxonomy.py`) | yes (findings) |
| G3 differential | Candidate and reviewed reference translation agree on result sets, return codes, errors, messages, transaction state, and final table contents | **no** — oracle is kept out of the loop |
| G4 reconcile | Row count vs. aggregate checksum vs. per-row SHA-256 on migrated data | n/a (separate study) |

The paper builds on Manda (2026), *Database Modernization – Sybase to SQL Server Migration* (IJMRSET 9(2), DOI 10.15680/IJMRSET.2026.0902049), and cites it as prior work. No text, tables, or figures from that article are reused. That article is © IJMRSET, and IEEE requires original work.

---

## 1. Step-by-step on your Mac

**a. Clone the repository**
```bash
git clone https://github.com/sharath568/verimig && cd verimig
```

**b. Install the tools (one time)**
```bash
brew install --cask docker          # open Docker Desktop once, then Settings -> General ->
                                    # turn ON "Use Rosetta for x86_64/amd64 emulation on Apple Silicon"
brew install ollama
brew install --cask mactex-no-gui   # optional: builds the PDF locally (otherwise use Overleaf)
```

**c. Set the database password**
```bash
cp .env.example .env
open -e .env                        # set MSSQL_SA_PASSWORD (8+ chars, upper, lower, digit, symbol)
```

**d. Quick end-to-end run first (~20–40 min, one 7B model, 1 repetition)**
```bash
make quick                          # same as: CONFIG=config.quick.yaml ./run_all.sh
```
This runs tests, starts SQL Server, pulls the model, checks that all 46 golden translations deploy,
runs every converter, runs the reconciliation study, and regenerates the paper tables. The data from
this run is for checking the pipeline only. Don't put it in the paper.

**e. Full run for the paper (overnight)**
```bash
make all                            # same as: ./run_all.sh
```
The full run covers 46 cases × 4 converters × 5 models × 3 repetitions, about 2,400 LLM translations.
On a 64 GB M-series Mac, expect roughly 10–15 hours, mostly in the 32B q8 model. It's resumable, so if
the Mac sleeps or you stop it, run the same command again. You can also go one model at a time:
```bash
python3 scripts/run_experiment.py --models qwen2.5-coder:7b
```
Run `caffeinate -i make all` to keep the Mac awake.

**f. Look at the results**
```bash
open results/summary_by_config.csv
open paper/main.pdf                 # tables, figures and abstract numbers are filled in
```

### Troubleshooting
| Symptom | Fix |
|---|---|
| `externally-managed-environment` | fixed: scripts now install into `.venv`. For manual commands, run `source .venv/bin/activate` first |
| `unknown flag: --env-file` / no `docker compose` | Docker Compose isn't installed. Install Docker Desktop (`brew install --cask docker`) or `brew install docker-compose` |
| `pip install pymssql` fails | `brew install freetds openssl` then `pip install pymssql` again |
| SQL Server container exits immediately | the password is too weak, or Rosetta is off; check `docker logs verimig-mssql` |
| Port 1433 in use | another SQL Server is running; stop it or change the port in `docker-compose.yml` and `config.yaml` |
| `check_env` says a golden failed | fix that case in `corpus/cases.yaml` before running; a broken oracle invalidates G3 |
| `check_env` warns PRINT not captured | message comparison (C07, C24) is skipped; mention it in the paper or upgrade pymssql |
| Ollama very slow / swapping | close other apps; the 32B q8 model needs ~35 GB of free memory |
| Want SSMA as a baseline | export each object to `results/imported/ssma/<case_id>.sql` (Windows), set `imported_tools: [ssma]` |

## 2. Corpus and statistics

- **Corpus:** 46 development cases across 15 categories (11 silent, 5 controls) and 6 held-out
  multi-trap procedures written after the checklist in `verimig/taxonomy.py` was frozen. Calls exercise
  boundary inputs (NULLs, empty strings, missing keys, month-end dates). `analyze.py` writes held-out
  results to `results/summary_heldout.csv`.
- **References:** 14 cases depend on ASE-specific semantics that were checked against the ASE manuals,
  not executed on an ASE server (see §4 and the paper's threats to validity).
- **Repetitions and stats:** 3 seeds per configuration; 95% bootstrap intervals over cases and exact
  McNemar tests on per-case majority outcomes, as reported in the paper.
- **Provenance:** every run logs the candidate SQL, gate results, and model digests
  (`results/runs.jsonl`, `results/run_meta_*.json`).

## 3. How the numbers reach the paper

`paper/` contains **no hand-typed results** (see `paper/HOW_TO_EDIT.md` for the file layout). Every figure in the abstract and results section is a macro (e.g. `\AgenticEquiv`) that `scripts/analyze.py` writes to `paper/tables/macros.tex` from the run logs, so the paper's numbers can be regenerated from `results/`.

## 4. ASE semantics in the references

No live ASE server was available. The cases marked `review: true` in `corpus/cases.yaml` depend on
ASE-specific semantics; each was checked against the ASE reference manual page linked in the case.
Running the corpus on a specified ASE version with documented server settings is the main open
validation step. If you have an ASE 16 instance (x86 only), results from it are welcome as an issue.

Case format is documented at the top of `cases.yaml`. Use `observability: silent` for traps that compile but change behaviour.

## 4b. Correcting a reference after a run

If an audit shows a golden translation was wrong, fix it in `corpus/cases.yaml`, then re-score the stored
translations with no LLM calls (a backup of the run log is made first):
```bash
.venv/bin/python scripts/regrade.py --cases C06
.venv/bin/python scripts/analyze.py
```

## 5. Layout

```
run_all.sh                   one-command runner (CONFIG=config.quick.yaml for the quick profile)
config.yaml / config.quick.yaml   full and quick experiment profiles
corpus/cases.yaml            46 development cases + 6 held-out procedures, with reference translations
verimig/taxonomy.py          trap categories, 18 G2 lint rules, trap checklist for prompts
verimig/gates.py             G1–G3
verimig/reconcile.py         G4 detectors
verimig/converters/          rules baseline, Ollama LLM, repair loop, SSMA import
verimig/sqlutil.py           scratch databases, batch splitting, outcome capture
scripts/                     check_env, run_experiment, reconcile_experiment, analyze
paper/                       IEEEtran LaTeX: main.tex + sections/*.tex + refs.bib (see paper/HOW_TO_EDIT.md)
tests/                       offline tests
```

## 6. Citation

```bibtex
@inproceedings{manda2026verimig,
  author    = {Prasad Manda and Sharath Chandra Kampili and Pramod Begur Nagaraj},
  title     = {{VeriMig}: A Verification-Gated {LLM} Framework for {Sybase ASE} to {SQL Server} Migration},
  booktitle = {2026 International Conference on Artificial Intelligence Centric Systems, Services, and Applications (AISSA)},
  publisher = {IEEE},
  year      = {2026},
  note      = {arXiv:2612.04670}
}
```

## 7. License

Code is released under the MIT License (see `LICENSE`). The paper text in `paper/` is the authors' accepted manuscript; © 2026 IEEE.
