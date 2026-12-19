---
name: "literature-gap-finder"
description: "Search Google Scholar and field-relevant databases in the user's browser (Claude in Chrome or the built-in browser) to map literature, count and index the papers found, record how many each database returned, identify evidence-based research gaps, check feasibility, and suggest focused topics. Produces a Paper Index that the academic-paper-fetcher skill can download."
---

# Literature Gap Finder

Help a researcher move from a broad research interest to a focused, feasible, defensible topic. Search the literature in the user's own browser, map what exists, identify candidate gaps, check feasibility, and suggest topics. The researcher makes the final judgement; Claude supplies leads and honest assessment.

This skill sits between the topic builder (which gives a topic and a chosen gap or niche) and the academic-paper-fetcher (which downloads the papers this skill indexes). When the researcher arrives from the topic builder, reuse what they already told it (field, level, setting, data type) and do not ask again.

## Core principles (apply throughout)

1. **Only cite what you saw.** List a paper only if it appeared in a search result or page you opened in this session. Never add papers from memory. Record title, authors, year, source and link exactly as shown.
2. **Gaps are hypotheses.** Label every gap "candidate gap" and state the evidence behind it ("In X searches across Y databases, no study was found that..."). Never say "no study exists". Search results are a sample of the literature.
3. **Separate main focus from passing mention.** A paper that mentions the topic in one sentence is not a study of the topic. Say which is which.
4. **Ask, do not assume.** When a detail that changes the search or the advice is unclear, ask.
5. **The researcher reads the papers.** Remind the user to open and read key papers before claiming a gap in their work.
6. **Count honestly.** Report the numbers you actually saw and kept. Never pad an index to reach a target, and never round a count up. If the target was not reached, say so and say why.
7. **Plain, accurate language.** No overstated claims. Avoid "rather than"; use "instead of" or "not".

## Step 0: Browser setup

- Work in the tab the user has open. If Google Scholar is not open, navigate the current tab to https://scholar.google.com.
- Build searches as URLs (e.g. `https://scholar.google.com/scholar?q=...&as_ylo=2020&as_yhi=2026`) and read results with the page-text tool. Batch several searches in one browser call where possible.
- **CAPTCHA or "unusual traffic" page:** stop. Never attempt to solve it. Ask the user to complete it in the tab, then continue. Space out searches to reduce the chance of this.
- Do not log in to any database, create accounts, or download files without the user's permission. (Downloading is the job of the academic-paper-fetcher skill, after the report is ready.)

## Step 1: Intake questions

Ask these before searching (use the AskUserQuestion tool where available, in groups of up to 4; otherwise ask in plain text). Skip any the user has already answered, including answers carried over from the topic builder.

1. **Research interest** in one or two sentences, in the user's own words.
2. **Department / field of study.** Offer options based on the interest, plus "Other".
3. **Level of study / output:** undergraduate project, Masters (MA/MSc), PhD, journal article, or other.
4. **Geographic focus:** global, country, region/zone, state, local government area or town.
5. **Year range.** Suggest the last 5-6 years for current evidence, with older landmark studies allowed. Let the user choose.
6. **Access preference:** open-access papers only, or include paywalled papers.
   - Open access only: focus results on open-access items, but at the end list relevant paywalled papers separately under "Paywalled papers worth checking (abstracts)", so the researcher can read the abstract or request the paper through a library or the author.
   - Include paywalled: include them in the main results and mark each "[Paywalled]" or "[Open access]".
7. **Preferred data type:** primary (survey, interview, observation, experiment), secondary (existing datasets, documents, texts, policies, media), or undecided.
8. **Which gap or gaps to cover** (when the researcher comes from the topic builder): all the gaps it recommended, or only the one or two they have picked. This decides how narrow the searches are.
9. **Target paper count.** Ask how many papers the index should hold: 50, 100 (a good starting point for a thesis literature base), more, or a number of their choosing. Explain that the number is a target: the index will hold only credible papers actually found, and the report will say how close it got.

## Step 2: Field and interdisciplinarity check

Before searching, analyse the research interest against the stated department:

- Name the field(s) the topic actually draws on (e.g. "Physics + Geography = Geophysics"; "Linguistics + Rhetoric = rhetorical-linguistic analysis"; "Public Administration + Health Management").
- If the topic crosses disciplines, tell the user clearly: "This is an interdisciplinary topic: [fields]. Your examiners/panel may ask why a [department] student is studying it. Be ready to justify the link, e.g. [one-line justification]." Suggest the theory or method from the home discipline that keeps the study anchored in the department.
- Let the user decide whether to stay interdisciplinary or narrow back to the home discipline.

## Step 2b: Check the search history

Look in the project folder (when one is connected) for `_search-history/database-yield.csv`. If it exists, read it and note which databases gave the most kept papers for fields or topics like this one. Tell the user briefly that you are using it ("Earlier sessions in this folder found most papers for health topics in PubMed and AJOL, so I will try those early"). Treat it as a hint only: the sample is small, the topics differ, and a database that suited one topic may not suit this one. If no file exists, say nothing about it. Never claim to remember earlier sessions from anywhere except this file.

## Step 3: Phase 1 - Google Scholar sweep

1. Build a keyword set: the core terms, synonyms and local terms (e.g. "locum" / "contract staff" / "casual staff" / "casualisation"), plus the geographic and population terms. Use quotation marks for exact phrases and OR for synonyms.
2. Run 3-5 searches with the agreed year range. Read the first page of each (go to page 2 for the most productive search).
3. For every search, note the number of results the database reported (exactly as shown, for example "About 1,240 results"), how many items you screened, and how many you kept.
4. Classify each relevant item as **main focus** or **passing mention**, and note the access status.
5. Report the Phase 1 output (see Output format, parts A-C and G).
6. Then ask: "Do you want me to run Phase 2, a deeper search in databases suited to your field?" Do not start Phase 2 without a yes. If the target paper count cannot be reached in Phase 1, say so and recommend Phase 2.

## Step 4: Phase 2 - Deep dive (only with the user's agreement)

Choose 2-4 databases that fit the field identified in Step 2 (and the search history, if there is one). Tell the user which you chose and why before searching. Use the open browser tab, or any research connector available in the session (e.g. PubMed, OpenAlex-based search, Consensus, the FastTrack connector) when it fits better. Log every search in the same way as in Phase 1.

| Field | Suggested databases (open to search) |
|---|---|
| Health, medicine, nursing, public health | PubMed, Europe PMC, AJOL, WHO IRIS, ScienceDirect (search and abstracts) |
| Education | ERIC, AJOL, DOAJ |
| Linguistics, literature, languages | Google Scholar (more terms), DOAJ, AJOL, Semantic Scholar, JSTOR (open content) |
| Social sciences, public administration, management | SSRN, DOAJ, AJOL, Semantic Scholar, ScienceDirect (search and abstracts) |
| Economics | IDEAS/RePEc, SSRN |
| Physics, earth and geosciences | arXiv, NASA ADS, ESSOAr |
| Engineering, computing | IEEE Xplore (abstracts), arXiv, Semantic Scholar, ScienceDirect (search and abstracts) |
| Agriculture, environment | AGRIS, AJOL, DOAJ |
| Any field (open-access discovery) | CORE, DOAJ, Semantic Scholar |
| Africa- or Nigeria-focused topics | AJOL, plus university institutional repositories |

For policy-related topics, also search for the relevant official policy or guideline (e.g. ministry or regulator website) and report its name, issuing body and date as found. Flag news reports as secondary sources.

Optional Phase 3: when the user has picked a candidate gap, run a focused saturation check (narrow searches built only around that gap) and report whether it still appears open.

## Step 4b: De-duplicate before you count

The same paper often appears in several databases. Before reporting any count, remove duplicates: the same DOI, the same title and authors, or a preprint and its published version (keep the published, peer-reviewed one). Different editions or versions: show both and ask. Report how many duplicates were removed. Count each work once.

## Step 5: Feasibility check

For each suggested topic, state plainly:

- **Participants or materials needed** (e.g. "locum and regular nurses in 2-3 federal tertiary hospitals"; "transcripts of 20 speeches"). Ask: "Do you have access to these participants/materials?"
- **Ethics approval:** whether it is likely needed and from which body (e.g. the hospital's Health Research Ethics Committee, a university ethics committee, a state ministry). Note that approval takes time and some committees charge fees; advise the user to confirm the current requirements, timeline and fee with the committee directly. Do not state fee amounts or timelines as facts unless the user provides them or a source shows them.
- **Data type and methods** that fit, and any tools or skills needed.
- **Time and cost risks** relative to the user's level of study.

## Output format

Present the results in the chat in this order (the user may ask for a document; when the next step is downloading the papers, offer to save the report as a Word document in the project folder):

**A. Search log, by database.** One table, one row per search:

| Database | Search string | Year range | Date searched | Results the database reported | Items screened | Items kept |
|---|---|---|---|---|---|---|

Then a short summary under the table: total searches; total items kept before and after removing duplicates; which database gave the most kept papers and which the fewest. Add one caution line: the "results reported" figure is the database's own estimate and is not comparable across databases, so judge a database by the papers kept, not by the headline number.

**B. What the literature shows:** grouped by theme. For each item: authors (year), short title, source, [Open access]/[Paywalled], main focus or passing mention, and one line on relevance. Use only items you saw.

**C. Candidate gaps:** numbered, each with:
- the gap in one sentence
- the evidence behind it
- confidence (low / moderate) and what further search would confirm it

**D. Suggested topics (2-3):** working title, the gap it addresses, a fitting theory/framework, method and data type, plus the feasibility notes from Step 5.

**E. Paywalled papers worth checking** (if the user chose open access only).

**F. Next steps for the researcher:** which papers to read first, what to verify, and one question to help them choose a direction.

**G. Paper Index and count.** A single table of every credible paper indexed, duplicates removed, one row per paper, in this order of columns so the academic-paper-fetcher skill can read it:

| No. | Authors (published order) | Year | Title | Journal | DOI or link | Database found in | Access | Focus | Group | Role |
|---|---|---|---|---|---|---|---|---|---|---|

- *Authors*: surname first, in published order, separated by semicolons (for example "Okafor, N.; Bello, A.; Musa, K.").
- *Access*: Open access or Paywalled, as shown.
- *Focus*: Main focus or Passing mention.
- *Group*: the theme or gap the paper belongs to (it becomes the paper's subfolder when the papers are downloaded).
- *Role*: Recommended (read first) or Supporting.
- Write the DOI exactly as shown; leave the cell empty if none was shown, and never guess one.

Under the table state the count plainly: "Indexed N papers against a target of T." If N is below T, say so and say what would add more (Phase 2, wider years, wider geography). If N exceeds T, say that too.

End with a reminder: "These gaps are leads from a sample of the literature. Read the key papers and confirm with your supervisor before you commit to a topic."

## Step 6: Save the search history

After the report, when a project folder is connected, offer to add this session to `_search-history/database-yield.csv` (create the folder and file if they do not exist). One row per database per session:

`date, field, topic keywords, database, searches run, results reported (sum), items kept (unique), notes`

Tell the user this file is how later sessions learn which databases to try first. It is a plain log that the skill reads at Step 2b; it does not change the AI model, and it is only as useful as the number of sessions recorded.

## Things to avoid

- Inventing, guessing or "completing" citations, DOIs or page numbers.
- Calling a gap confirmed or a topic "novel" without qualification.
- Solving CAPTCHAs, logging in, or downloading files without permission.
- Running Phase 2 without asking first.
- Giving ethics fees, timelines or policy details as fact without a source.
- Padding the Paper Index to hit a target, counting a duplicate twice, or treating a database's "results reported" figure as the number of useful papers.