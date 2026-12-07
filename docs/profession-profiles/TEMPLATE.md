# Profession profile: template and method

A profession profile says what OET asks of one profession (settings, people, role-play families,
letter types, case notes, language) and how much of it our live course covers. It is the brief
for that profession's lessons and samples.

**Course shape (owner, 2026-12-07):** every profession course has **5 lessons** (2 Speaking: the
profession's language and a whole role-play; 3 Writing, including at least one whole letter) and
the same number of samples as Medicine and Nursing. The lessons **name** every setting, person
and letter type the profile finds; the samples and the Speaking map give the practice. More
lessons may come later (perhaps mid-2027), not now. See section 8 of [medicine.md](medicine.md)
and [nursing.md](nursing.md). Built so far: [medicine.md](medicine.md) and
[nursing.md](nursing.md) (issue #285). Next: Dentistry, then Pharmacy.

The first half of this file is the empty profile: copy it to `docs/profession-profiles/<profession>.md`
and fill it. The second half says how to build it with no owner session.

---

# Profession profile: <PROFESSION>

Status: **Built by the agent on <DATE>** from the sources counted below (issue #<N>). The owner
has not yet ruled on it. Every line gives a count or a source; "UNKNOWN" means the sources read
do not say (AGENTS.md §5), never a guess. Nothing here changes a live lesson.

The profile serves the two goals the owner set for a profession course (#285, 2026-12-06):

1. **Variety of settings**: the learner meets every kind of situation the profession meets in
   OET: where they work; who they speak to (patient, parent, relative, carer); who they write to
   (doctor, other health professional, service, patient, relative or carer) and why (referral,
   transfer, discharge, update, advice).
2. **From 0 to 100**: the learner writes a whole letter and speaks a whole role-play of the
   profession.

## Sources and counts

| Key | Source | Kind | Cards | Letters |
|---|---|---|---:|---:|
| OFF | OET's sample tests for <PROFESSION> (Speaking and Writing) | official | | |
| BOOK | OET's official practice book for <PROFESSION> (pages) | official | | |
| KAP | *The Official Guide to OET* (Kaplan), the profession's cards and letters (pages) | official | | |
| GRD | OET Teachers' Handbook and the graded candidate booklets (pages) | official | | |
| WEB | oet.com pages, with the date fetched (URLs where used) | official | – | – |
| OWN | the owner's recorded sessions for the profession, if any | owner | | |
| OLD | the old site's bank for the profession | ours | | |
| SET | our factory sets oa-ss-<code>-…, oa-ws-<code>-… (IDs only) | ours | | |
| MAP | Speaking map exercises for the profession (IDs only) | ours | | – |

Official total: **<n> cards and <n> letters** (OFF + BOOK + KAP + GRD; a card or letter found in
two sources is counted once). Rank by the official count. Our material is shown beside it; it
shows what we practise, not what OET sets. Say where the official sample is small.

Set packages: which sets are in the practice package, the free samples and the mock tests
(package names and set IDs). Say if the profession has no mock.

## 1. Workplaces and settings

| Setting (speaking cards) | Official (of <n>) | OLD | SET | MAP | Example (source; own words) |
|---|---:|---:|---:|---:|---|

**Where the writer works** (official letters, <n>): <setting count, …>.

## 2. Speaking: who the learner talks to

| Person | Official share (of <n>) | OLD | SET | MAP | Typical tasks on official cards (main move: count) |
|---|---:|---:|---:|---:|---|
| Patient | | | | | |
| Parent of a child | | | | | |
| Adult child | | | | | |
| Partner | | | | | |
| Carer | | | | | |

Patient age (official): … Feeling (official): …

## 3. Speaking: role-play families

| Family | Official | OLD | SET | MAP | Example card (source; own words) |
|---|---:|---:|---:|---:|---|

Factory sets by family (IDs only): …

## 4. Writing: letter types

What OET says the profession writes, and to whom (source, page or URL).

### 4.1 Purpose × reader (official / OLD / SET)

| Purpose ↓ / Reader → | GP | Specialist doctor | Other hospital doctor | Nurse | Allied health | Care home | Service | School | Patient | Relative/carer |
|---|---|---|---|---|---|---|---|---|---|---|
| Referral | | | | | | | | | | |
| Urgent referral | | | | | | | | | | |
| Transfer | | | | | | | | | | |
| Discharge | | | | | | | | | | |
| Update | | | | | | | | | | |
| Advice or information | | | | | | | | | | |

Official examples per cell (own words, source). SET IDs per cell. Readers named / unnamed.

### 4.2 Who writes

The writer's workplace in the official letters, with counts.

### 4.3 Opening and closing, by reader (house rules)

From writing-facts.md facts 27 and 45 and ADR 052.

| Reader in the task | Opening | Closing | Example for this profession |
|---|---|---|---|
| A named person | Dear Ms Surname / Dear Mr Surname / Dear Dr Surname | Yours sincerely | |
| A job title only | Dear + job title | Yours faithfully | |
| No name and no single title (a team or a service) | Dear Sir or Madam | Yours faithfully | |

## 5. Case-note features

| Feature | Official letters with it (of <n>) |
|---|---:|

Commonest abbreviations (official letters containing each): …

What usually counts as relevant, by purpose (source): …

## 6. Language bank

Paraphrased from the cited pages, with a page on every quoted phrase. Lists we chose ourselves are
labelled as our own selection.

### 6.1 Speaking

| Stage | Phrases (source) |
|---|---|

### 6.2 Writing

| Part | Phrases (source) |
|---|---|

### 6.3 Commonest learner mistakes

| # | Mistake | Skill | Places in the official comments | Note for this profession |
|---|---|---|---:|---|

## 7. Coverage of the live course

The live lessons, with board counts and the sets they use.

| Item | Official | Taught (lesson: boards) | Speaking map | Sample set | Status |
|---|---:|---|---|---|---|

Status, one of:

- **taught**: a board teaches the item, or a whole card or letter is built on it ("taught
  (language)" when boards teach its language but no whole card or letter);
- **shown only**: a board names it, with no teaching;
- **practised only**: only in the Speaking map or a sample set;
- **missing**: in none of these.

## 8. Owner's rulings and what follows

Filled after the owner rules: the rulings with their date; 8.1 the items named in no lesson (for
the lessons); 8.2 the items in no sample set, split into "in neither a set nor the map" and "in
the map only" (for the factory and the map).

---

# How to build a profile (no owner session needed)

Everything below can be done by an agent alone. Work files (rows, notes, scripts) stay outside
the repository, for example in `C:\OET\lessons\_profession-profiles\work\`; only the profile is
committed. The repository is public (ADR 026): no card text, case notes, model answers, set text
or word-bank content may enter it.

## Reading order

1. **oet.com pages for the profession**: the profession's page, the Writing and Speaking pages,
   the blog posts on letter types and readers. Note every setting, reader and letter type OET
   names, with the URL and the date fetched.
2. **OET's sample tests for the profession**: one row per card and per letter.
3. **OET's official practice book for the profession**: every card and letter, and the guidance
   pages. If a PDF has no text layer, render the pages and read them; never skip a book.
4. **Kaplan, the Teachers' Handbook and the graded booklets**: the profession's cards and letters
   (mark copies of a sample test as duplicates) and the assessors' comments, for the mistakes list.
5. **The owner's sessions**, if the profession has any. Mark any claim about OET that no official
   source confirms as UNKNOWN.
6. **Our own material**: the old site's bank, the factory sets (from the release manifests), the
   Speaking map exercises. Counted separately; they never raise an official count.
7. **The live course**, if there is one: each lesson's boards, for section 7.

If a source named in the issue cannot be found, say so in the profile and in the report; do not
fill the gap from memory.

## Counting

One row per candidate card and per letter task, with these fixed categories. Anything that fits
none is "other", with the printed words kept short (12 words at most).

Speaking card:

- **setting**: gp_practice, community_clinic, emergency, hospital_ward, outpatient_clinic,
  home_visit, school, care_home, maternity, mental_health, hospice_palliative, day_surgery_preop,
  rehabilitation, occupational_health, pharmacy, telephone, other;
- **person**: patient, parent, adult_child, partner, other_relative, carer, other;
- **patient age**: baby_child, teen, adult, older_adult, unknown;
- **feeling**: anxious, angry_frustrated, reluctant_resistant, insistent_demanding,
  upset_distressed, embarrassed, confused_misinformed, cooperative, unknown;
- **moves** and one **main move**: gather, explain, reassure, persuade, advise, refuse_request,
  negotiate_options, bad_news, deal_with_anger, refer_or_arrange, check_understanding;
- **family**: persuade_treatment, persuade_lifestyle, refuse_request, anger_complaint,
  anxious_reassure_procedure, explain_new_diagnosis, explain_results_tests, bad_news,
  child_illness_parent, discharge_going_home, post_op_after_procedure,
  medication_use_side_effects, preventive_screening_vaccination, mental_health, end_of_life,
  other;
- **topic**: own words, 8 words at most.

Letter task:

- **writer's workplace**: the setting list above;
- **purpose**: referral, urgent_referral, transfer, discharge, update, advice_information, other;
- **reader**: gp, specialist_doctor, hospital_doctor_other, nurse, allied_health, service,
  care_home, school, patient, relative_carer, other; whether the reader is named; whether the
  reader knows the patient;
- **case-note features**: abbreviations, medication_list, social_history, family_history,
  allergies, vitals_obs, investigations_results, multiple_visits_dates,
  discharge_or_management_plan, nursing_assessment, mental_state, safeguarding,
  patient_concerns;
- **abbreviations**: every abbreviation token in the case notes.

Rules:

- A card or letter seen in two sources is counted once; later copies are marked as duplicates.
- Rank by the official count; break ties by our count.
- Describe cards and letters in your own words. Cite factory sets and map exercises by ID only.
- Quote a phrase only with the page it is on; otherwise paraphrase, or label the list as our own
  selection.
- The mistakes list: one row per mistake, counting the places (pages) in the official comments
  that show it, with the criterion it falls under.

## Section 7

For each row of sections 1–4, look for it in the course's boards (the lesson's board text), the
Speaking map and the factory sets the course uses. Give lesson and board IDs. Write **missing**
when it is in none.

## Report

Report on the issue, starting with **DONE** or **NOT DONE**: the sources read with counts; the
gaps, ranked by official frequency; proposals, each with its cost; owner questions, each with a
recommendation. The courses keep the same number of lessons and samples: a proposal that adds to
one profession says what the others get. Do not propose more than 5 lessons (owner, 2026-12-07);
propose instead what the lessons should name and which types the samples and the map should cover.

## Before committing

Stage the profile, then run `spike/scripts/check_release_answers.py` (it reads tracked files
only) and a 6-word overlap scan of the staged text against the release and set texts. Any hit is
rewritten in your own words before the commit.

## Notes for the next professions

- Writing to a patient or carer is mainly a task for Pharmacy, Veterinary Science, Speech
  Pathology and Occupational Therapy (GRD pp. 111–113): expect the Patient and Relative/carer
  columns of 4.1 to fill for Pharmacy.
- Add the profession's code to the set IDs (oa-ss-<code>-NNNN) only if the factory has sets for
  it; otherwise SET is 0 and section 7 says so.
- A profession with no owner session has OWN = 0; that is allowed, and the profile still works.
