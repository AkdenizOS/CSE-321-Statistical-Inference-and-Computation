# CSE 321 — Statistical Inference and Computation

Akdeniz University · Computer Engineering (English)

**An open study archive for this course.** Lecture notes, both textbooks, practice
sets, past exam photographs, and the problem sets the instructor hands out before
each exam.

The instructor's slides are headed "CSE 321 Introduction to Probability Theory",
which is the lecturer's own title for the material. The taught schedule is the one
in [`resources/lecture-notes/00-course-info.pdf`](resources/lecture-notes/00-course-info.pdf),
and that is what [`weeks/`](weeks/) follows.

## Course

**Instructor:** Alper Bilge, PhD, Associate Professor · abilge@akdeniz.edu.tr
No office hours; reachable on MS Teams.
**Time:** Fridays 08:30-12:30 · **Location:** BB04

| Component | Weight |
|-----------|--------|
| Midterm | 40% |
| Final | 60% |

## Topics

The course is organized as eight topics, not fourteen weekly slots.

| # | Topic | Note |
|---|-------|------|
| 1 | Statistics, data, and statistical thinking | [weeks/01](weeks/01-statistics-and-statistical-thinking.md) |
| 2 | Methods for describing sets of data | [weeks/02](weeks/02-describing-sets-of-data.md) |
| 3 | Probability | [weeks/03](weeks/03-probability.md) |
| 4 | Discrete random variables | [weeks/04](weeks/04-discrete-random-variables.md) |
| 5 | Continuous random variables | [weeks/05](weeks/05-continuous-random-variables.md) |
| 6 | Sampling distributions | [weeks/06](weeks/06-sampling-distributions.md) |
| 7 | Inferences from one sample: confidence intervals | [weeks/07](weeks/07-confidence-intervals.md) |
| 8 | Inferences from one sample: tests of hypothesis | [weeks/08](weeks/08-hypothesis-testing.md) |

Topics 1-6 are the midterm scope; 7-8 are added for the final.

## Fall 2026-2027

In this term the course is an applied inference course that starts where CSE 122
stopped, at hypothesis testing; topics 1-5 above are its prerequisite. Source:
[course information](resources/2026-2027-fall/00-course-info.pdf).

**Instructor:** Prof. Dr. Alper Bilge · **Teaching assistant:** Melih Öz · melihoz@akdeniz.edu.tr
**Time:** Fridays 09:30 · **Location:** D206 · no separate laboratory session

| Component | Weight |
|-----------|--------|
| Notebook submission | 20% |
| Midterm | 30% |
| Final | 50% |

No project. A guided Jupyter notebook is released every week and handed in as an
`.ipynb` file. Notebooks are checked for effort, not marked for correctness: a wrong
answer costs nothing, but the notebook has to show attempted cells, code you wrote
yourself and an answer to the interpretation question. Worked solutions are released
after the deadline. You may discuss assignments with classmates, not solve them together.

| Week | Topic | Reading (McClave & Sincich) | Material |
|------|-------|-----------------------------|----------|
| 1 | Introduction and bridge; descriptive vs. inferential statistics | Ch. 1 | [slides](resources/2026-2027-fall/01-from-description-to-inference.pdf) · [topic 1](weeks/01-statistics-and-statistical-thinking.md) |
| 2 | Probability toolkit and sampling distributions; the CLT | Ch. 6 | [slides](resources/2026-2027-fall/02-probability-toolkit-and-sampling-distributions.pdf) · [notebook](resources/2026-2027-fall/notebooks/week02_sampling_distributions.ipynb) (due Oct 16) · [topic 6](weeks/06-sampling-distributions.md) |
| 3 | Hypothesis testing I: framework, p-values, z and t tests | §8.1–8.5 | [slides](resources/2026-2027-fall/03-hypothesis-testing-i.pdf) · [notebook](resources/2026-2027-fall/notebooks/week03_hypothesis_testing.ipynb) (due Oct 19) · [topic 8](weeks/08-hypothesis-testing.md) |
| 4 | Hypothesis testing II: proportion and variance tests, power | §8.6–8.8 | [slides](resources/2026-2027-fall/04-hypothesis-testing-ii.pdf) · [notebook](resources/2026-2027-fall/notebooks/week04_power_and_sample_size.ipynb) (due Nov 6) · [topic 8](weeks/08-hypothesis-testing.md) |
| 5 | Two-sample inference I: independent means, pooled vs. Welch | §9.1–9.2 | [slides](resources/2026-2027-fall/05-comparing-two-means.pdf) · [notebook](resources/2026-2027-fall/notebooks/week05_06_two_samples.ipynb) |
| 6 | Two-sample inference II: paired, proportions, variances | §9.3–9.6 | [slides](resources/2026-2027-fall/06-two-samples-ii.pdf) · [notebook](resources/2026-2027-fall/notebooks/week05_06_two_samples.ipynb) |
| 7 | Categorical data: goodness of fit, contingency tables | Ch. 13 | [slides](resources/2026-2027-fall/07-categorical-data.pdf) |
| 8 | **Midterm examination** | | [keys A–D](exams/2026-2027-fall-midterm-keys.pdf) · [solve in the lab](https://akdenizos.org/lab/cse-321/?konu=vize-2026-2027) |
| 9 | Experimental design and ANOVA (one-way, multiple comparisons, blocks, interaction) | §10.1–10.5 | [slides](resources/2026-2027-fall/08-experimental-design-and-anova.pdf) |
| 10 | ANOVA II: randomised block and two-factor factorial designs | §10.4–10.5 | *(covered in Week 9 slides)* |
| 11 | Simple linear regression and correlation | Ch. 11 | |
| 12 | Multiple regression I: building and interpreting the model | §12.1–12.7 | |
| 13 | Multiple regression II: model comparison and diagnostics | §12.8–12.12 | |
| 14 | Nonparametric methods; review and wrap-up | Ch. 14 | |

The schedule is tentative. Notebooks run with the packages in
[`requirements.txt`](resources/2026-2027-fall/notebooks/requirements.txt), locally in VS Code or in Colab.

Question banks for weeks 1–4 and weeks 5–9 (final) are in [`resources/2026-2027-fall/examples/`](resources/2026-2027-fall/examples/).

| Set | Solve in the lab | Full version | Questions only |
|-----|------------------|--------------|----------------|
| Question Bank 1 (Weeks 1–4) | [lab](https://akdenizos.org/lab/cse-321/?konu=soru-bankasi-1) | [PDF](resources/2026-2027-fall/examples/question-bank-1-weeks-01-04.pdf) | [PDF](resources/2026-2027-fall/examples/question-bank-1-weeks-01-04-questions-only.pdf) |
| Question Bank 2 (Weeks 1–4) | [lab](https://akdenizos.org/lab/cse-321/?konu=soru-bankasi-2) | [PDF](resources/2026-2027-fall/examples/question-bank-2-weeks-01-04.pdf) | [PDF](resources/2026-2027-fall/examples/question-bank-2-weeks-01-04-questions-only.pdf) |
| Question Bank 3 — Final (Weeks 5–9) | [lab](https://akdenizos.org/lab/cse-321/?konu=soru-bankasi-3) | [PDF](resources/2026-2027-fall/examples/question-bank-3-final-weeks-05-09.pdf) | [PDF](resources/2026-2027-fall/examples/question-bank-3-final-weeks-05-09-questions-only.pdf) |
| Question Bank 4 — Final In Class (Weeks 5–9) | [lab](https://akdenizos.org/lab/cse-321/?konu=soru-bankasi-4) | [PDF](resources/2026-2027-fall/examples/question-bank-4-final-in-class-weeks-05-09.pdf) | [PDF](resources/2026-2027-fall/examples/question-bank-4-final-in-class-weeks-05-09-questions-only.pdf) |

## How to study with this repository

**1. Open the topic you are on** in [`weeks/`](weeks/). Each note gives the goals,
the concepts with their actual formulas, what to read, and what to practice.

**2. Follow the reading links** — they open the book at the exact page:

> [McClave & Sincich — Ch. 6 (sampling distributions)](resources/books/mcclave-sincich-statistics-13e.pdf#page=312)

Each topic links three things: the official textbook, the supplementary Walpole,
and the instructor's own lecture note for that chapter.

**3. Practice with [`exams/prep/`](exams/prep/) first.** It has a folder per exam,
[`midterm/`](exams/prep/midterm/) and [`final/`](exams/prep/final/), each with a one-page
cheat sheet. `problems-for-midterm.pdf` and `problems-for-final.pdf` come from the instructor — they are the closest thing
to knowing what will be asked. Both sets cover the probability topics (1-6) and hold
no hypothesis-testing questions; for Fall 2026-2027 practice from the McClave & Sincich
exercises of Ch. 6 and Ch. 8 and the released notebook solutions.

**4. Then [`exams/practice/`](exams/practice/)** for extra sets from other courses
and universities, and [`exams/`](exams/README.md) for photographs of real papers.

**5. Write under your own `## Notes — <Name> (<term>)` heading** at the bottom of
each topic note. Everything above that heading is shared; below it is yours — see
[Taking notes](#taking-notes).

## Layout

```
README.md        This page
course-info.md   Resource map (textbook page offsets, topic → chapter), Turkish ↔ English glossary
weeks/NN-*.md    One file per topic: the shared plan on top, everyone's notes below
exams/           Photographs of real papers, prep/midterm/ and prep/final/ (pre-exam problem sets, cheat sheets, a student-made practice final), practice/ (practice exams from elsewhere)
resources/       books/ (McClave & Sincich official, Walpole supplementary), lecture-notes/ (the instructor's slides, chapter by chapter), supplement/ (topic summaries, descriptive statistics through hypothesis testing), 2026-2027-fall/ (that term's course information, weekly slides, notebooks/, examples/)
```

## Taking notes

Open the topic, scroll to the bottom, write under your own heading:

```markdown
## Notes — <Name> (<term>)
### Lecture
### Worked out by hand
### Questions
### Exam-worthy
```

Add your heading below the existing ones and never edit someone else's section —
different sections merge in git without conflicts.

## Who changes what

| What | Who edits it | When |
|------|-------------|------|
| Top of `weeks/NN-*.md` (goals, reading, practice) | **anyone** | Only when the course itself changes — a new topic, a better reading, a correction. Never for personal notes. |
| `## Notes — <you>` in a week file | **only you** | Every week. This is your notebook. |
| `course-info.md`, `exams/README.md` | **anyone** | When you learn something durable: a new exam pattern, a better source. |
| `assignments/<term>-<you>-*` | **only you** | Your assignments, projects, submissions, if the course has them. Use a lowercase, hyphenated name — `efe-kurucay`, not `Efe Kuruçay`. Only work you produced yourself belongs here. |
| `resources/<term>/` | **anyone in that term** | Slides, syllabus and lab sheets the instructor issued that term — the same for everyone taking the course then. |
| `exams/` | **anyone** | When you get hold of a new paper — blank or answered. Exam papers never go under `assignments/`. Put the writer's surname in the filename (`2025-final-answered-altungoz.pdf`). |

Two students in different years never touch the same file except to improve the
shared plan — which is the point.

## Terms

| Term | Instructor | Schedule | Midterm | Final | Notes |
|------|-----------|----------|---------|-------|-------|
| Fall 2026-2027 | Prof. Dr. Alper Bilge | Fridays 09:30, D206 | Week 8 | TBD | [Schedule, assessment and material](#fall-2026-2027); Efe — in every week file |

## Contributing

Taking the course now? Add a row for your term to the table above naming the
instructor and dates, write your notes in the week files, and put your papers and
photographs in [`exams/`](exams/README.md). Keep the top of each `weeks/` file and
`course-info.md` general — they are the shared plan and should improve every year.
