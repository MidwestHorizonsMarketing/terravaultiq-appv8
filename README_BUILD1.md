# TerraVaultIQ V9 — Build 1

This branch-safe foundation update keeps `main` untouched and upgrades the existing app workflow.

## Included
- Correct Python package structure for the imports already used by `app.py`
- Shared session state between Lead Search, Website Opportunities, and Outreach Generator
- Direct **Send to Outreach Generator** action
- Contrast-safe Streamlit selectbox and upload styling
- Website Opportunity scoring foundation with explainable reasons
- Updated dashboard metrics
- CSV upload fallback in Outreach Generator

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

Use the dev login unless production OAuth environment variables are configured.

## Test checklist
1. Log in using dev mode.
2. Open **Lead Search** and upload a CSV or add one lead manually.
3. Select a lead and click **Send to Outreach Generator**.
4. Confirm the selected lead appears in Outreach Generator.
5. Open **Website Opportunities** and confirm scores and explanations appear.
6. Check that dropdown text is dark and readable on a white background.

## Important
Commit this build only to the `terravaultiq-v9` branch until it has been tested. Do not merge to `main` yet.
