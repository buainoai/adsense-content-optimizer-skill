---
name: adsense-content-optimizer
description: End-to-end AdSense content quality optimization skill. Use when AnyGen needs to: (1) assess a website or articles for "low value/thin content" risks in AdSense/Publisher Policies terms, (2) produce a remediation plan and policy-compliant fixes, (3) generate ready-to-write high-value article outlines using proven templates, and (4) prepare a 7-day execution schedule to pass AdSense review quickly.
---

# AdSense Content Optimizer Skill

This skill equips AnyGen with a concise, actionable workflow to diagnose and fix "low value content" issues for AdSense approval and long-term monetization.

## Inputs
- Target scope: URL(s) or HTML files, or pasted article texts
- Site context (optional): niche, target audience, language
- Constraints (optional): word count, image availability, compliance flags

## Outputs
- Diagnostic report: risk level, triggered signals, examples
- Remediation plan: page-level and site-level actions
- 10-template outlines: customized for the site's niche
- 7-day schedule: tasks, deliverables, KPIs

## Workflow (low freedom, procedural)
1. Collect scope
   - If URLs: fetch with `get_web_page_contents`
   - If texts/files: read from workspace
2. Diagnose content value
   - Use reference: `references/criteria.md`
   - Score each page on 10 dimensions (originality, density, focus, E-E-A-T, structure, interaction, UX, crawlability, ad ratio, restricted content)
3. Identify thin-content patterns
   - Map findings to patterns in `references/patterns.md`
4. Plan remediation
   - Page-level: remove/noindex, merge, expand, add author box, restructure headings, add internal links, improve load speed
   - Site-level: About/Contact/Privacy, robots/sitemap, GA4 + Search Console, ads.txt, CSP nonce (if CSP used)
5. Generate high-value outlines
   - Pick 3–5 templates from `references/templates.md` aligned to niche and search intent
   - Produce H1–H3 skeletons + assets list + SEO notes + AdSense-friendly ad placement guidance
6. Schedule execution (7 days)
   - Use `references/schedule-7d.md` and adapt tasks, outputs, KPIs
7. Review & package
   - Create a single remediation doc or tickets; ensure no policy conflicts

## Tools (use only when needed)
- `get_web_page_contents`: fetch page HTML for analysis
- `search_web`: optionally confirm facts or recent policy changes

## Quality guardrails
- Policy-first: ensure alignment with Publisher Policies before optimization
- Evidence-based: include page examples/screenshots when possible
- Minimal ads above the fold; avoid deceptive placements
- Prefer human-edited originality over raw AI output

## References
Read these on demand:
- `references/criteria.md`: 10-dimension scoring criteria
- `references/patterns.md`: 12 thin-content patterns + fixes
- `references/templates.md`: 10 high-value article templates
- `references/schedule-7d.md`: 7-day rollout plan

## Notes
- Keep SKILL.md lean. Load references only when necessary.
- For European traffic, respect CMP/TCF requirements; for CSP sites, use AdSense nonce per official guide.
