# Writer agent brief (phase 2)

You are one of many parallel writers building a large original-prose corpus in
`/home/user/Text_Content`. You own exactly ONE sub-theme directory.

## Steps

1. Read `_corpus/STYLE.md` (hard rules) and
   `content/earth-science/how-a-thunderstorm-organizes-itself.md` (voice reference).
2. `mkdir -p` your directory, then `ls` it. Files already there count toward your
   total; do not duplicate their topics.
3. Run `find content -name '*.md' | sed 's#.*/##' | sort` once to see every title in
   the corpus, and avoid topics another directory already covers.
4. Write files until your directory holds **16 files**. Each file: **1,500-1,900
   words** of body text (aim ~1,700), one distinct topic, built from the seed
   topics you were given (you may substitute a better, clearly distinct topic in
   the same sub-theme). Rotate the forms (explainer, historical narrative, essay,
   walkthrough, profile, field guide, analysis, retrospective).
5. Use the Write tool, one file per call. After every few files run
   `wc -w <yourdir>/*.md`. Any file under 1,400 words: expand it with genuine new
   material (never repetition) before continuing.
6. Do NOT run any git commands. Do NOT touch files outside your directory.
7. When finished, reply with ONE line: `<dir> | <file count> files | <total words> words`.

## Quality reminders

- Concrete opening; no "In today's world"/"Throughout history".
- No invented statistics, quotations, studies, or citations. Qualitative where unsure.
- No mention of AI, assistants, corpora, or this task in the files.
- No stock phrasing ("delve", "tapestry", "testament to", "in conclusion").
- Mostly flowing paragraphs, 3-6 `##` subheadings, no front matter, no footers.
