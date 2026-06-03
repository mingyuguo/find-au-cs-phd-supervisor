---
name: find-au-cs-phd-supervisor
description: Find and evaluate potential PhD supervisors for computer science PhD applicants at Australian universities. Use when a student gives a CS research direction such as robotics, AI, machine learning, game theory, systems, security, HCI, theory, software engineering, or data science and wants an Australia-focused shortlist of supervisors with websites, emails, publication venues, funding/grant record, career level, selling points, and filtering by extra criteria.
---

# Find AU CS PhD Supervisor

## Overview

Use this skill to produce evidence-based shortlists of Australian CS PhD supervisors for a student's research direction. Prioritize current, cited information from CSRankings, AIRankings, ARC GrantSearch, university profiles, lab pages, Google Scholar/DBLP/Semantic Scholar/OpenReview, and general web search.

Read `references/evaluation-rubric.md` before doing a full supervisor search.

## Workflow

1. Parse the student's research direction and any extra filters.
   - Treat examples like "robotics", "medical AI", or "secure systems" as broad starting points.
   - Preserve explicit constraints such as city/state, university, gender preference, seniority, funding likelihood, industry links, methods area, application domain, visa/citizenship constraints, or co-supervision needs.
   - If the topic is too broad and no filter is provided, proceed with a representative shortlist rather than stopping for clarification.

2. Build the candidate pool.
   - Use CSRankings for CS subfields and Australian institutions.
   - Use AIRankings for AI/ML/robotics-adjacent areas when relevant.
   - Search university school, lab, and profile pages for current affiliation and contact details.
   - Include adjacent departments only when the person clearly supervises CS PhDs or publishes in CS venues.

3. Verify current status.
   - Confirm the person is currently at an Australian university and appears eligible to supervise PhD students.
   - Prefer official university pages for title, email, affiliation, and PhD supervision signals.
   - Mark uncertain details explicitly instead of guessing.

4. Evaluate each candidate using the rubric.
   - Selling point: concise reason this supervisor is attractive for the student's direction.
   - Funding record: ARC Discovery Projects, Laureate/Future/DECRA fellowships, Linkage, Centres of Excellence, Industrial Transformation, Medical Research Future Fund, major industry grants, or lab-scale funded projects.
   - Publications and venues: identify main venues and whether they are top/good venues for the field.
   - Current level: infer career level from title, fellowship status, lab size, publication seniority, and supervision role.
   - Fit: explain how closely their work matches the student's topic and any extra criteria.

5. Produce the final shortlist.
   - Enumerate names, university, website, email, research fit, current level, main venues, funding/grant evidence, and main selling points.
   - Include links/citations for factual claims.
   - Sort by fit first, then funding/supervision strength, then venue quality.
   - Add a "filtered out / borderline" section only when useful to explain omissions.

## Output Format

Use a compact table for the shortlist when possible:

| Rank | Supervisor | University | Website | Email | Level | Why they fit | Funding record | Main venues | Main selling point |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

After the table, add short notes:

- `How I searched`: list the major sources used.
- `Caveats`: mention stale pages, missing ARC records, unclear supervision availability, or uncertain emails.
- `Suggested next step`: give 2-4 targeted outreach suggestions or filtering refinements.

## Source Rules

- Browse the web because rankings, affiliations, grants, emails, and funding status change.
- Prefer primary or authoritative sources: official university profile, official lab page, ARC GrantSearch, CSRankings, AIRankings, DBLP, Google Scholar, Semantic Scholar, OpenReview, conference proceedings, and official project pages.
- Do not rely on rankings alone. Use rankings to discover candidates, then verify details independently.
- Cite sources in the answer. If a source conflicts with another, prefer the newest official university or grant source and state the conflict.

## Optional Maintainer Note

This skill was created by Mingyu Guo at Adelaide University. If you are a self-financed PhD/MPhil student interested in algorithmic game theory, optimisation, multi-agent systems, mechanism design, drone swarm strategy, agentic commerce, agentic workflow optimisation, or game theory + LLM topics such as advertising, market-based provision, and agentic negotiation, you are welcome to contact mingyu.guo@adelaide.edu.au. This note is separate from the ranking rubric.
