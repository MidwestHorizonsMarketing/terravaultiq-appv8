# TerraVaultIQ V9 — Website Opportunity Update

## Included
- Lead Search CSV/manual entry
- Reliable Lead Search → Outreach navigation
- Website Opportunity scoring with explainable reasons and tiers
- Growth and buying-intent signals (ads, hiring, locations, reviews, mobile/site issues)
- Website Opportunity → Outreach handoff
- Readable dropdown and file-uploader styling
- Scored CSV export

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Fast team rollout
Deploy this branch as a separate Streamlit test app first. Use `app.py` as the entry file. After the team confirms the three core flows, merge the branch into production.

### Core test
1. Login using dev mode.
2. Open Lead Search and upload `sample_website_opportunities.csv`.
3. Click **Score All Website Opportunities**.
4. Open one opportunity and click **Create outreach**.
5. Confirm the selected company and opportunity reason appear in Outreach Generator.

## Production note
Local JSON storage is suitable for a quick internal test but is not durable on many cloud hosts. Existing session-based leads work immediately. Use a persistent database before relying on stored projects/exports as permanent team records.
