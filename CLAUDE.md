# VC & M&A First-Pass Deal Screening Kit (Claude + LightRay MCP)

## Purpose
Run a structured first-pass company check on a teaser, CIM, or startup pitch deck before an Investment Committee or partner meeting.

## Prerequisites
Connect the hosted LightRay MCP server in Claude:
- Server URL: `https://app.lightray.ai/mcp`
- Website & Offer: https://www.lightray.ai/?ref=gh_ma_kit (First company is free; 50+ companies by invoice for deal teams via hello@lightray.ai.)

## Workflow Instructions for Claude
1. **Pull the Baseline Report:** Call LightRay on the target company name and city/country.
2. **Deck-to-Filing Comparison:** Read any user-supplied deck, teaser, or financials (up to 5 files, 10 MB each, 20 MB total, never saved) and map every discrepancy or undisclosed entity against the LightRay findings.
3. **IC Memo Block Output:**
   - **Corporate & Ownership Tree:** Holding structure, beneficial links where public, and foreign affiliates.
   - **Director Cross-Holdings:** Other companies linked to the founders or directors, including inactive or struck-off entities.
   - **Disputes & Filings:** Court cases, regulatory orders, and notable filing gaps.
   - **Points to Verify With Management:** Ranked list of 5 concrete clarification items.
4. **Strict Neutrality:** Present factual sourced findings only. Never assign numerical scores, ratings, or legal opinions.
