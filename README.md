# Literature Gap Finder

A free Claude skill that helps students, lecturers and researchers move from a broad research interest to a focused, feasible topic that rests on literature they have actually seen.

A good number of postgraduate students claim a "gap" after one or two searches, and the examiner finds three studies on the same thing within minutes. This skill was built to prevent that. It searches Google Scholar and the databases that suit your field in your own browser, keeps an honest record of every search, and tells you what the literature shows, where the candidate gaps are, and whether you can realistically study them.

Built by [ECIS Ink Services](https://github.com/easzytouch-hash), Gombe, Nigeria.

## What it does

- **Asks before it searches:** your research interest, field, level of study, geographic focus, year range, whether you want open-access papers only, your preferred data type and how many papers you want indexed.
- **Checks for interdisciplinarity.** If your topic draws on more than one field, it tells you so and suggests how to keep the study anchored in your own department.
- **Searches in two phases.** A Google Scholar sweep first, then, only if you agree, a deeper search in databases suited to your field, including African Journals Online and other open databases for Nigeria- and Africa-focused topics.
- **Logs every search:** the search string, the date, the number of results each database reported, how many items were screened and how many were kept.
- **Removes duplicates before counting**, so the same paper found in three databases is counted once.
- **Treats every gap as a candidate gap**, with the evidence behind it and a confidence level. It never says "no study exists".
- **Checks feasibility:** the participants or materials you would need, whether ethics approval is likely, the methods that fit, and the time and cost risks for your level of study.
- **Produces a Paper Index**, one table of every credible paper found, which the [Academic Paper Fetcher](https://github.com/easzytouch-hash/academic-paper-fetcher) skill can read to download the papers into your project folder.
- **Never invents a paper, DOI or page number.** Only papers that appeared in a search during your session are listed.

It does not choose your topic for you. You read the key papers and decide, and your supervisor has the final say.

## Install (works on the free Claude plan)

Claude's help centre states that skills are available on the Free, Pro, Max, Team and Enterprise plans, and that all plans can upload their own skills. The requirement is that "Code execution and file creation" is switched on in your settings. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

1. Download [`literature-gap-finder.zip`](literature-gap-finder.zip) from this repository. Do not unzip it.
2. In Claude, go to **Customize**, then **Skills**, and upload the zip.
3. Make sure **Code execution and file creation** is on in Settings.

The skill needs a browser it can work in: Claude in Chrome, or the built-in browser in Claude Cowork.

## How to use it

Invoke the skill, open Google Scholar in your browser, and tell it your research interest. For example:

- "I want to research the working conditions of locum nurses in Nigerian tertiary hospitals. Help me find the gap."
- "Map the literature on AI use by secondary school teachers in North-East Nigeria from 2020 to date."
- "The topic builder suggested two gaps for my MA. Check the literature on both."

It works well after the [ECIS Research Topic Builder](https://github.com/easzytouch-hash/ecis-research-topic-builder) and before the Academic Paper Fetcher, but it also stands alone.

## Limits

- Search results are a sample of the literature, not all of it. A study missing from the results does not prove it does not exist.
- Google Scholar may show a CAPTCHA or an "unusual traffic" page. The skill stops and asks you to complete it yourself; it never attempts it.
- The "results reported" figure is each database's own estimate and cannot be compared across databases.
- Ethics requirements, fees and timelines vary; confirm them with the committee concerned.
- A long session may reach the usage limits of your Claude plan.

## Licence

Released under the [MIT Licence](LICENSE).

## Feedback

Found a problem or have an idea? Please open an issue on this repository.
