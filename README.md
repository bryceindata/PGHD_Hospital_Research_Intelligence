# PGHD Hospital Research Intelligence — Streamlit Demo

An interactive educational prototype showing how patient-generated health data (PGHD) research workflows could be translated into hospital research insights and executive priorities.

## Executive summary (high-school friendly)

People create health-related data through wearable devices, phone apps, meal logs, and other tools. The challenge is that these sources may use different formats, units, clocks, and measurement rules. Some readings may be missing or poorly documented.

PGHD-Ready helps researchers bring these files together, check their quality, document assumptions, prepare data for a specific research question, and evaluate predictive models in a reproducible way.

This Streamlit demo illustrates how a hospital research team could use those ideas to:
- understand population-level patterns in wearable data;
- spot data-quality and operational gaps;
- explore research questions about meals, activity, and glucose;
- test a simple prediction model on held-out simulated participants;
- turn research findings into a prioritized improvement roadmap.

**The dashboard is not a clinical tool.** It does not diagnose, triage, recommend treatment, or issue real patient alerts.

## Important data distinction

The linked repository's `data/synthetic/wearable_demo` folder is a tiny, deliberately messy test fixture. Its README states that all values are invented, not physiologically meaningful, and must not be analysed. It has four fictional participant profiles: three with device/app exports and one profile-only participant.

To respect that limitation:
1. The app includes a **Repository Fixture** section that explains the source data structure and intentional quality problems.
2. The larger 80-participant, 14-day dataset shipped in `data/` is a **separate newly generated scenario** created only to make interactive charts and model demonstrations possible.
3. All simulated outputs, flags, model metrics, and suggested actions are educational examples—not findings from the repository fixture or a real hospital.

## Pages

1. **Executive Overview** — simulated population KPIs, trends, research signal review queue.
2. **Patient Trends** — explore a selected simulated participant's glucose, heart rate, meal, and activity timeline.
3. **Data Quality & Trust** — explains the actual repository fixture's intentional data problems and visualizes completeness in the separate simulated scenario.
4. **Research Pipeline** — ingest → harmonize → profile → prepare → evaluate → report.
5. **Predictive Research Lab** — random-forest teaching example with participant-level train/test separation.
6. **Best Next Actions** — executive action register, owners, time horizons, and potential KPIs.
7. **About the Toolkit** — high-school-friendly executive summary and future research opportunities.

## Run locally (Windows)

1. Install Python 3.11 or newer.
2. Extract this ZIP.
3. Open PowerShell in the extracted folder.
4. Create and activate a virtual environment:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

5. Install packages:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

6. Launch:

```powershell
streamlit run app/streamlit_app.py
```

Streamlit will open the dashboard in your browser.

## Run locally (macOS / Linux)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Data files included

- `data/simulated_participants.csv` — 80 generated participant profiles.
- `data/simulated_wearable_observations.csv` — generated hourly wearable-like observations across 14 days.
- `data/simulated_data_quality.csv` — generated per-participant coverage summary.

The generated dataset uses a fixed random seed so the demo is reproducible. It is not derived from the repository's four-person fixture.

## Research and governance guardrails

- Do not use the generated data or model for medical decisions.
- Do not interpret generated signal flags as patient risk or clinical alerts.
- Do not assume association means causation.
- Do not deploy a model based only on this synthetic exercise.
- Real-world use would require consent and governance review, secure access controls, a documented data dictionary, privacy protections, validated definitions, independent external validation, subgroup evaluation, and prospective workflow evaluation.
- The source PGHD-Ready repository is early-stage research software, not a clinical product.

## Suggested next steps for a real research team

1. Reproduce the PGHD-Ready ingestion and profiling workflow in a controlled research environment.
2. Approve source mappings, time-zone assumptions, units, and data-quality rules with data owners.
3. Define one research question and pre-register its outcome, inclusion criteria, and analysis plan.
4. Assess task-specific data eligibility before modelling.
5. Validate predictive results on participants and sites not used during model development.
6. Evaluate fairness, uncertainty, privacy, and workflow impact before considering any operational deployment.

## Sources

- Main toolkit: https://github.com/lkaleis/pghd-research-toolkit
- End-to-end demonstration: https://github.com/lkaleis/pghd-research-toolkit/blob/main/demo/README.md
- Fictional wearable demo data: https://github.com/lkaleis/pghd-research-toolkit/tree/main/data/synthetic/wearable_demo

The source repository's software is licensed under Apache-2.0. The repository fixture is described by its author as synthetic test material. This ZIP's separately generated scenario is provided for educational demonstration.
