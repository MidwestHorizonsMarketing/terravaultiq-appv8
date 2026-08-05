# TerraVaultIQ V9 — Build 2

## What is now working
- A runnable Python package structure matching `app.py`
- Persistent Lead Search results in Streamlit session state
- One-click Lead Search → Outreach Generator handoff
- One-click Website Opportunity → Outreach Generator handoff
- Website Opportunity scoring, tiers, explanations, filtering, and CSV export
- Readable selectboxes and file-upload controls (fixes white-on-white styling)
- Updated dashboard and navigation
- Existing unfinished modules preserved as safe placeholders

## Test
```bash
pip install -r requirements.txt
streamlit run app.py
```

Use dev login, add or upload a lead, and test:
1. Send to Outreach Generator
2. Score Website Opportunity
3. Create outreach from an opportunity
4. Dropdown and uploader contrast

Keep this on `terravaultiq-v9` until testing is complete.
