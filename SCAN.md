# Daily scan instructions

Used by the scheduled agent. Work only inside this repository.

1. Read `data/opportunities.json` (an array of records). Never add a duplicate: match on link and name.
2. For each record with a `deadline` before today, set `tier` to `Closed`. Do not change anything else on it.
3. Search the web for new, currently open tech opportunities. Priority: (a) Kenya: internships, graduate trainee programmes, junior software, data and AI jobs in Nairobi or remote, scholarships, fellowships, hackathons, grants, bootcamps; (b) Africa-wide; (c) global remote or international programmes open to Kenyans. Aim at a recent computer science graduate.
4. Open the official page where you can. Add only items that are open today or have no fixed deadline, and whose posting date or deadline you saw. Add at most 25 per run.
5. New record fields (all strings): `id` (unique lowercase slug), `name` (prefix `Kenya: ` for Kenya-specific items), `link` (https), `type`, `grade` (empty), `deadline` (YYYY-MM-DD or empty), `tier`, `funding`, `checked` (`Yes` only if you read the official page), `notes` (what is verified, what is not, date found), `fitNote` (`Not assessed`), `app` (`Not started`), `next` (empty), `addedBy` (`Daily scan YYYY-MM-DD`).
6. Keep the JSON valid, two-space indentation not required. Commit with message `Daily scan YYYY-MM-DD: N added, M closed` and push to `main`.
7. Finish with a five-line summary: closed, added, three most urgent new items, any source that failed.
