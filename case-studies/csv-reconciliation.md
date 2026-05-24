# Case Study 1: Automated CSV Reconciliation

**Client:** Regional retail distributor (anonymized)
**Problem:** 20 hours/week spent manually reconciling inventory CSV exports from 3 supplier systems against the internal ERP system. Errors in matching caused $4K/month in overstock/understock.
**Solution:** Python script that:
- Normalizes 3 supplier CSV formats into a unified schema
- Matches records on SKU + date (fuzzy match for description variances)
- Flags discrepancies: price mismatch, quantity mismatch, missing records
- Generates an HTML report with color-coded diff tables

**Tech:** Python (pandas, difflib), CLI output + HTML report export
**Result:** Reconciliation time dropped from 20 hrs/week to 45 minutes. Error rate on matched records: zero in 8 weeks of production use.
**Client quote:** "I used to dread Monday mornings. Now it's a 45-minute coffee run."
