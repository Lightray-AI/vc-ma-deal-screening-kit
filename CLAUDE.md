# VC & M&A First-Pass Deal Screening Kit (Claude + LightRay MCP)

## Purpose
Run a structured first-pass company check on a teaser, CIM or startup pitch deck ahead of an Investment Committee or partner meeting.

## Prerequisites
Connect the hosted LightRay MCP server in Claude:
- Server URL: `https://app.lightray.ai/mcp`
- Website & Offer: https://www.lightray.ai/?ref=gh_ma_kit (Start with one company free, no card needed. Pay per company. No subscriptions, no expiry.)

## Workflow Instructions for Claude
1. **With a deck, teaser or CIM:** run the Deck-vs.-Record Cross-Check (`.claude/skills/deck-vs-record-cross-check/SKILL.md`) on the target company. Follow its steps as written.
2. **Without one:** run the New Client First-Look (`.claude/skills/new-client-first-look/SKILL.md`) on the target company name with its city or country.
3. **For the IC memo:** give the finished block as it stands. Add no scores, no marks and no legal opinions.

## The three jobs

Each is a skill in `.claude/skills/`, the same as in LightRay's plugin for Claude:

- **Morning Meeting Brief** (`morning-meeting-brief`)
- **New Client First-Look** (`new-client-first-look`)
- **Deck-vs.-Record Cross-Check** (`deck-vs-record-cross-check`)
