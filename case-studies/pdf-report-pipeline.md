# Case Study 3: JSON-to-PDF Report Pipeline

**Client:** Small medical billing firm (anonymized)
**Problem:** Weekly generation of 80+ PDF reports from JSON claims data. Manual copy-paste from web dashboard into Word templates took an employee 2 full days per week.
**Solution:** Python CLI pipeline that:
- Reads JSON export from their billing platform
- Applies business rules (denial codes, aging buckets, payer grouping)
- Generates professional PDF reports with tables, charts, and summaries
- Splits by provider and emails individually via SMTP integration

**Tech:** Python (ReportLab for PDF, matplotlib for charts, smtplib for delivery), Click CLI framework
**Result:** Report generation time: 7 minutes (down from 16 hours). Employee redeployed to higher-value work. Client saved $18K/year.
