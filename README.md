```text
+------------------------------------------------------------------+
|                                                                  |
|                          RESUME2JOB                              |
|                                                                  |
|   Spec for a hand-run job-search helper that finds live, nearby  |
|   job listings that fit a job seeker's resume and skills.        |
|                                                                  |
+------------------------------------------------------------------+
```

**Spec / idea; nothing shipped.** Research and documentation only; nothing built.

This repository holds a spec only. It contains no code, data, customer information or personal data.

## Goal

Rob's stated goal: help job seekers avoid pay-per-click application mills, meaning sites that take their time or money without leading to real jobs.

## Planned service (from the docs)

A hand-run job-search helper. In Rob's words: "Not an employment agency. A job-search helper. Resume to job."

- The service does not apply to jobs; the customer applies themselves.
- It reviews the customer's resume and skill set.
- It searches publicly listed jobs by hand, starting within about 20 miles of the customer's zip code, then widening to 30 and 50 miles. 50 miles is the hard cap.
- It sends back a shortlist of best-fitting jobs. Each listing is checked live on the employer's own page, and the date checked is written on the list. Distances are approximate straight-line miles between zip centers.
- Options: a named target company, an industry filter, and more than one skill set.
- Rules in the docs: never promise a job or interview; never take a customer's SSN, date of birth or ID copies; delete each resume after delivery.

The phrase "application mills" is Rob's goal statement. The Nov 3 docs don't use it. They do cite the FTC's warning about placement firms that ask for a fee in advance ([consumer.ftc.gov/articles/job-scams](https://consumer.ftc.gov/articles/job-scams)).

## What exists so far

- A business-plan and research document, `RESUME-TO-JOB.md` (Nov 3, 2026), on the author's computer: service model, research findings and step-by-step plan. Its header says: "Research and documentation only. Nothing built."
- A hand-search test recorded in that document, run on a sample resume, found 1–2 live listings, not 20.
- Three drafts, all unapproved and unsent, on the author's computer: an intake questionnaire, a delivery shortlist template and a one-paragraph offer.
- A private Notion page, "Resume to Job."
- No code and no template file. No customers contacted.

## Credits

- Inventor and publisher: Rob Domaine / Omnipotent Media LLC
- Builder: Jenny Echo

License: MIT. Free to use.

Repository and homepage: https://github.com/OmnipotentCEOxJenny/resume2job-spec
