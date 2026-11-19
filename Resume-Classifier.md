# Resume classifier: how the Test drive reads a resume

Before the Test drive searches for jobs, it has to know what kind of role a resume is for. The first version used a
handful of regular expressions per lane and defaulted to "software" when nothing matched. A Senior Account Executive
at "Veloce Cloud Software" was read as **software** and shown engineering jobs. The employer's name decided the label.

The classifier that replaced it ([`engine/resume_nlp.py`](https://github.com/sameernagar-hub/regen-engine/blob/main/engine/resume_nlp.py))
is a small, transparent NLP pipeline. It runs in under a millisecond, needs no packages or model download, and every
label comes with the words that decided it. The website runs a line-for-line TypeScript port
([`apps/web/lib/resume-nlp.ts`](https://github.com/sameernagar-hub/regen-engine/blob/main/apps/web/lib/resume-nlp.ts)),
and a test runs both on the same 130 inputs and fails on any difference.

**See it live:** the [Resume pipeline page](https://regen-engine.onrender.com/pipeline) plays each step's real output on
a resume you paste. The [Test drive](https://regen-engine.onrender.com/test-drive) shows the same steps while it searches.

## The pipeline

| Step | What it does | Why |
|---|---|---|
| 1. Tokenize | Unicode-fold to lowercase ASCII, protect tech tokens (`C++` → `c plus plus`, `C#`, `.NET`, `Node.js`, `CI/CD`, `A/B`), split on everything else. | Pasted text arrives with accents, bullets and symbols; tech names must survive the split. |
| 2. Normalize | Expand abbreviations (`k8s` → kubernetes, `RN` → registered nurse, `SDR` → sales development representative, `CPA`…), drop stopwords, then one fixed suffix stemmer (plural, -ing, -ed, final e). A short list of words stays whole (accounting ≠ accounts, marketing ≠ market). | "engineers", "engineering", "engineer" must count as one thing; "accounting" must not become a sales "account". |
| 3. Structure | Find the sections (summary, experience, skills, education, certifications…). On each **role line** (`Title \| Company \| City`, `Title at Company`, `Title, Company`), only the **title segment** counts; the employer and place count for nothing. Dates-only lines are not roles. The newest role weighs 1.0, older ones 0.85, 0.7, 0.6, 0.5. | The employer name was the original bug. Recency reads career changers by what they do now. |
| 4. Features | Longest-first phrase matching (4-grams down to single stems) against the vocabulary of 25 role families. A title on a role line weighs 3, in the summary 1.5, anywhere else 0.3 (a recruiter who "hires software engineers" mentions titles without having them); skills and tasks weigh 1 × the section's weight. | "sales engineer" is one solutions phrase, not "sales" + "engineer". |
| 5. Classify | Each phrase adds weight × **specificity** (1 ÷ the number of families that use it, the IDF idea). The lexical share is blended 70/30 with the **cosine similarity** between the resume's phrase vector and each family's centroid (nearest-centroid classification). | Shared words ("pipeline", "inventory") split their weight; breadth of evidence beats one repeated word. |
| 6. Label | The top family is the label; any family scoring within 40% of it joins as a secondary label (a hybrid profile). Below 3.0 points of evidence the answer is **unclassified**, and the engine says so instead of guessing. Confidence is high / medium / low from the top share and its margin over the runner-up. | No silent default to software. |
| 7. Search | Posting titles go through the same tokenizer and phrase matcher (`classify_title`). Titles that name no full role ("Director, Sales Development", "Senior GRC Engineer") fall back to their domain words. A posting passes the fit gate when its family is one of the resume's. | Resumes and jobs are labelled from one taxonomy. On a live sample of 7,250 postings, 96% of titles get a family. |

The 25 families: software, AI / ML, data, DevOps / SRE, security, hardware / embedded, product, design, program /
project, solutions / sales engineering, sales, marketing, customer success / support, finance / accounting,
healthcare, education, legal, people / HR, operations / supply chain, administrative, research / science,
engineering (non-software), skilled trades, hospitality / retail, creative / media.

## Benchmark

`python scripts/resume_bench.py` writes `apps/web/lib/resume-bench.json`, which the pipeline page displays; the test
suite fails when that file is stale or when accuracy or macro F1 drops below 0.95.

- **Development set** (`tests/resume_corpus.py`, 30 resumes): the vocabulary was tuned on these. It includes the traps:
  salespeople and accountants at software companies, a recruiter who hires engineers, a teacher turned developer, a
  student with no jobs, a one-line paste, a resume without headers, gibberish.
- **Held-out set** (`tests/resume_bench.py`, 63 resumes, 26 classes including "unclassified"): written separately in
  other styles (other header names, "@" role lines, lowercase, terse, one-line pastes, hybrids). A miss here may only
  be fixed with a general change, never a rule for one resume.
- **Robustness:** the held-out set again after 7 mutations: UPPER CASE, lower case, one line, no section headers,
  sections reversed, noise lines, misleading employer names ("Software Sales Hospital Inc"). The label must not move.
- **Posting titles:** 20 labelled titles, plus 16 back-off titles checked for Python / TypeScript parity.

| Metric (held-out, 63 resumes) | Result |
|---|---|
| Accuracy | 100% |
| Macro precision / recall / F1 | 1.000 / 1.000 / 1.000 |
| Weighted F1 | 1.000 |
| Robustness (each of 7 mutations) | 100% |
| Development set | 30 / 30 |
| Posting titles | 20 / 20 |
| Speed | about 0.4 ms per resume |

The confusion matrix and the per-class table are on the [pipeline page](https://regen-engine.onrender.com/pipeline).

**What these numbers do and don't say.** All resumes are synthetic, in English, and written by the same project as the
classifier, so a perfect score means the method holds on these formats and traps. It is not an error rate on a random
sample of real resumes, which would need a labelled real-world set the project doesn't have. The design choice that
makes up for this is transparency: every label lists the phrases that decided it, so a wrong label can be traced to a
word and fixed in the vocabulary, with both sets re-run.

## Live check (11-18)

The Account Executive resume that exposed the bug now reads as **sales** (high confidence, 91%). Its Test drive top 10,
from 7,250 live postings, are all sales roles (Strategic AE, Senior AE, Enterprise AE, BDR). Before the fix the same
resume was shown software engineering jobs.
