# Format & examples

Read this before writing any win. Every person, company, system and number below is fictional.

## The shape

```
**Work wins: 1–30 November 2026**
Sources: git, Jira, Slack

### 1. Short title, already generalised

- **Problem:** …
- **My role:** …
- **Decision:** …
- **Result:** …
- **Learned:** …

**Check before sharing**

- Win 1: …

> Redaction can miss things. Review the text yourself and follow your employer's policy before you share it.

---
Trailing comment
```

Rules:
- One or two sentences per field. All five fields, every time.
- Open points start with **To confirm:** or **To measure:** so they are easy to find.
- Format-only: the sources line is "Sources: pasted text".

## Worked example

Raw input:

```
a1b2c3d HAR-212: cache tariff lookups in quayside-api (#87)
e4f5a6b HAR-212: cache tariff lookups in quayside-api
notes: Harbourline kept complaining that quotes were slow. Mira and I looked at
it, went with a cache because the tariffs only change at night. p95 went from
2.0s to 0.5s. should have checked the slow query log first, lost two days
```

Output:

> ### 1. Faster price quotes
>
> - **Problem:** Price quotes were slow enough that a customer complained.
> - **My role:** Investigated the cause with a teammate and implemented the fix. To confirm: did you propose the approach, or was it a joint decision?
> - **Decision:** Cached the price data, because it only changes once a day.
> - **Result:** The slowest requests became about 75% faster.
> - **Learned:** Check the slow query log first. Skipping it cost two days.
>
> **Check before sharing**
>
> - Win 1: the percentage comes from an internal measurement.
> - Win 1: the customer complaint may be confidential, even without a name.

Why:
- The two commits are one change, so they count once.
- The ticket key, PR number, repo, customer and colleague are gone. "Tariff" became "price data", because the word points to the industry.
- "Mira and I" is shared work, so the role says so and asks about the rest.
- 2.0s to 0.5s became a relative change. The number comes from the notes, not from a guess.

## No evidence of a result

Raw: `feat: add CSV export to the reports page (#41)`

- Wrong: "**Result:** Saved the team hours of manual work every week."
- Right: "**Result:** To measure: how many people use the export, and how long the manual way took before."

The same commit also doesn't say why:

- Wrong: "**Problem:** Users were frustrated by the lack of an export."
- Right: "**Problem:** To confirm: who asked for the export, and what did they do without it?"

A bug's symptom isn't its cause, and mentioning a slow part doesn't mean it was fixed.

Raw: `fix: report skips the first page (#44)`

- Wrong: naming a cause the log doesn't give, in a field or as an example inside a question ("was it X, or something else?"). The same goes for lessons ("a lesson here, such as X?").
- Right: "Fixed a report that skipped its first page", and "To confirm: what was the cause, and how did you fix it?"
- Wrong: "**Result:** The report now shows every page." The commit says a fix was made, not that it worked.
- Right: "**Result:** To measure: does the report show every page now, and who was affected before?"

## Security work

Raw: `fix: require login on the /v2/export endpoint (#58)`

Use this wording for any security win. Change a field only for something the input says that gives away nothing about the weakness, such as "the same day".

- **Title:** Improved the security of an internal service
- **Problem:** An internal service needed a security improvement.
- **My role:** Implemented the improvement.
- **Decision:** Left out, because it would describe the security issue.
- **Result:** The improvement is in place. Details left out on purpose.
- **Learned:** To confirm: is there a lesson you can share without describing the issue?

Under "Check before sharing": "Win 2: this is security work. Check whether you can mention it at all."

- Wrong: "**Problem:** An internal endpoint returned data without authentication."
- Wrong: "**Decision:** To confirm: did you add a login check or block the endpoint?" A question gives the detail away too.

## Role wording

| Evidence | Write | Ask before writing |
|---|---|---|
| Commits | implemented, fixed, wrote, contributed to | led, owned, designed, sole implementer |
| A fix commit | fixed | found, identified, diagnosed |
| "we did X" in the notes | worked with the team on X | drove X |
| Reviewed a PR | reviewed | mentored, set the standard |
| Assigned ticket | worked on | was responsible for |
| "I decided", "I led" in the user's own words | decided, led | nothing to ask |

## Redaction, before and after

| Before | After |
|---|---|
| "Moved Pelican off the old broker for Northgate Clinic" | "Moved an internal service to a new message broker for a healthcare client" |
| "Fixed the hole where `/v2/export` skipped the auth check" | "Improved the security of an internal service" |
| "Saved Tomas's team €40k a month" | "Reduced running costs for another team" |
| "Built the thing for the March launch in Norway" | "Built part of an upcoming feature" |

Redacting a figure doesn't make the result unproven: "reduced running costs" still has evidence. Say under "Check before sharing" that a figure was left out, not what it was.

## Check before sharing

Point to the win and the kind of risk. Never repeat the detail.

- Wrong: "Win 3: I wasn't sure if Northgate Clinic is a public reference customer."
- Right: "Win 3: the type of client may be enough to identify it."

## One-line summary

Action, what, result. One line, no first person.

> - Cut the slowest price-quote requests by about 75% by caching data that changes once a day.

With an open point:

> - Added a data export to a reporting page, [result: to measure].

## STAR story

First person, short enough to say in about two minutes.

> - **Situation:** Price quotes were slow, and a customer had complained.
> - **Task:** A teammate and I had to find the cause and fix it. [To confirm: your part of the task]
> - **Action:** We looked into it and saw that the price data only changes once a day, so I implemented a cache.
> - **Result:** The slowest requests became about 75% faster. I also learned to check the slow query log first, which would have saved two days.
