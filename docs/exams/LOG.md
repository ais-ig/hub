# Tests and exams on the Parent Hub · work log

10 October 2026. Branch `exams`, local only; nothing is pushed. `git diff
main..exams` shows all of it. `main` is untouched.

## What was asked

Mr. Farhan forwarded two pages built by the IT department, a school-wide
mid-term schedule page and a boys-section roster, and asked whether the
first could be embedded in the hub and the second used internally. You chose
to rebuild the British Section's slice of the schedule natively in the hub,
in both languages, and to defer the internal tool.

## Decisions you made in chat

1. A permanent "Tests and exams" section after Class timetables, swapped each
   round; a self-retiring hero button; the countdown stays off.
2. No iframe and no link to the portal page.
3. The two PDFs sent to parents are not hosted: their headings end the window
   two days early. Corrected files can be added later.
4. The Section follows the Zero Period bell on each grade's test days, from
   `Zero Period- Mid Term Tests.docx`.
5. Sunday 25 October is a holiday and Monday 26 October a buffer day with no
   test, per Mr. Farhan on 10 October. Both appear as rows and the holiday
   as a notice. Before pushing, confirm with him that the school's own
   announcement goes out, so the hub is not where a family first hears of it.
6. The page says the tests cover the IGCSE and A-Level subjects, the parents'
   calendar's own words, and nothing about quizzes for the Ministry subjects.
   **Changed after review, see D13 below.**

## Decisions I made for you

| # | Decision | Why | To reverse |
|---|---|---|---|
| D1 | Section title "Tests and exams"; Arabic الاختبارات, one word, not الاختبارات والامتحانات. | In Saudi school usage اختبارات covers both; the pair reads as a redundancy. | Change `exams.title` and `menu.exams` in `i18nAr`, then `stamp`. |
| D2 | Two-column tables, day and subject, with the time stated once in the lead. | The time is the same on every row; four columns are tight at 380px, more so in Arabic. | Add a column and key its cells. |
| D3 | The two empty days are rows: "Holiday, no school" and "No test, lessons as usual", muted. The word buffer stays off the page. | A gap in a list of dates invites the question; a row answers it. | Delete the two `tr.off` rows. |
| D4 | Subject names as the hub writes them: Mathematics, Computer Science or ICT, Arabic or Accounting, Biology or Computer Science. In Arabic each carries its English in brackets, as every subject on the page does (the Arabic log's D16). | One name per subject across the page. | Edit the `exams.s.*` and `subj.maths` strings. |
| D5 | The Grade 11 and 12 heading keeps "Science stream", as the sheet parents received says. | The boys campus has only the Science stream in Grades 11 and 12 (the roster shows AS(SCI) and A2(SCI) only), but parents hold a sheet that says it. | Edit `exams.g1112.h`. |
| D6 | The bell's 6:30 row is Homeroom, not Assembly. | The Daily Schedule, the timetable note and the glossary call that slot Homeroom; two words for one slot would confuse. | Edit `exams.l.hr` in both languages. |
| D7 | Grade 9 is given the Grades 4 to 9 bell and Grades 10 to 12 the other, as the bell sheet and the portal's note have it. **This is the one assumption to check with Mr. Farhan**: Grade 9 IG sits in the UK High School with Grades 10 to 12, and on a test day the two bells put its break at a different time from theirs. | It is what the school's own sheet says, and what you confirmed in outline. | If Grade 9 follows the Grades 10 to 12 bell: delete the Grade 9 table, retitle the other "Grades 9 to 12", and drop the sentence about two tables from `exams.bell.p` in both languages. |
| D8 | Zero Period in Arabic is الحصة الصفرية; holiday is إجازة. Both are new to the glossary. | The school's Arabic WhatsApp message gives no term for Zero Period. | Replace in `i18nAr`. |
| D9 | "Semester One", not "Semester 1", in the new English. | The assessment section already says Semester One, and it keeps the digit check out of the Arabic ordinal. | None needed. |
| D10 | A one-line cross-reference under the timetable note: on a test day the school day follows the Zero Period bell. Permanent, not retired after the round. | The timetable note states period times that are wrong on a test day. | Delete the `schedule.exams` paragraph and its Arabic. |
| D11 | Two notices rather than one: the tests, and the holiday. Both dated 10 October 2026. | A holiday deserves its own line in the bell. | Delete `2026-10-10-holiday`. If you push on a later day, change the two `date` fields only. |
| D12 | Five sections, IGCSE results, Your IG pathway, Subject options, How marks are built and Support, had their cream and white swapped, through the first emblem band up to the second, so the alternation holds after the new section. | Inserting a section shifts the pattern. | Cosmetic; swap back if a different order is preferred. |

## Open with the school

- Corrected schedule sheets with the right end dates, if they are to be
  hosted (you said not to chase this).
- Whether the 25 October holiday has been announced to parents, before this
  is pushed.
- D7 above, the Grade 9 bell.
- The Arabic terms in D8, for the school's own wording.

## Checks run

`node tools/check.mjs`: all passed. `bash tools/render-check.sh`: all passed,
English and Arabic, no overflow at 380px with the page and with the bell
open, language switch restores the page. `node tools/i18n.mjs pairs`
regenerated `docs/arabic/translation-review.*`.

## Review, 10 October 2026

Two Opus agents reviewed commit 7425d2e: an accuracy review against the
sources (`docs/exams/reports/accuracy-review.md`, 17 findings) and a critique
as a parent and editor (`docs/exams/reports/critique.md`, 14 points). Every
fact on the page matched the sources. What changed in the second commit:

- **The Section's own Quarter 1 sheet was a source I had not read.**
  `~/Downloads/Midterm_Test_Schedule_Quarter_1_2026-2027_-_British_Section_(Boys).docx`,
  issued to students on 5 October, in the Section's own template. Its grids
  match the two parent sheets row for row. Its "Important Information" list
  gave the page a "Before a test" card: stationery and blue pen, no electronic
  devices, and the rule a parent has to act on, a Sihati sick leave note within
  3 days to sit the make-up test.
- **The lead was rewritten.** The portal's "seated by 7:50 AM" went: it is a
  student instruction, it is in none of the Section's sheets, and beside the
  bell table it read as an arrival time. In its place the lead says the day
  still starts at 6:30 and ends at 1:05, and that each test is worth 10 of
  the 20 marks of Quarter 1.
- **The bell paragraph was wrong.** It said periods 1 and 2 are shorter; every
  period is 35 minutes on a test day, against 40. Fixed, and "their break"
  became "their morning break", the only one that differs.
- **The test row** in the bell tables had borrowed the 10px group-heading
  style. It now has its own `tr.test` rule at normal size, and reads "Test
  (Zero Period)".
- **Grades 11 and 12** gained a muted Wednesday 28 October row, since the
  subtitle and the notice say the window runs to the 28th.
- **Muted rows** moved from `--muted` (about 3.8:1 on white) to `--ink-soft`
  (about 5.7:1), so the holiday row passes AA contrast.
- **Both notices were shortened** to the one thing a parent needs.
- **Arabic.** Grades listed together are digits, as the spec rules and the
  page already does (الصفان 9 و10). Four strings that read as translations were
  rewritten: the cross-reference under the timetable note, the bell
  paragraph, the lead's marks sentence, and the bell card heading.
- **The glossary** in the Arabic spec gained the new terms, which D8 had
  promised and the first commit forgot.
- **`newUntil` cannot extend the New window**, only shorten it. Both notices
  are dated 10 October, so they stop counting as new on 24 October, before
  the last tests on 27 and 28 October. The README, CLAUDE.md and the section
  comment said the window lived in `newUntil`; they no longer do. The values
  stay, since they are harmless and follow the house convention.
- **README** now tells the next editor to delete orphaned `exams.*` Arabic
  entries, keeps the bell card between rounds so the timetable cross-reference
  still points at something, and no longer gives a next-round date that was
  right for Grades 9 and 10 only.

### More decisions I made for you

| # | Decision | Why | To reverse |
|---|---|---|---|
| D13 | The page now says Quran tests for every grade, and Arabic MoE tests for Grades 9 and 10, take place in class during the same two weeks. This changes decision 6. | The Section's own sheet states it, to students, for this round. The earlier line, "the tests cover the IGCSE and A-Level subjects", came from the calendar and was contradicted by that sheet (Quran and Arabic MoE tests in class; Grade 12's English test is English MoE). | Delete the `exams.lead2` paragraph and its Arabic entry. |
| D14 | The "Before a test" card carries the Sihati make-up rule, stationery and blue pen, and the device ban, from the Section's sheet. "Smartwatch" is named because the portal's rules box names it and a smartwatch is an electronic device. | A parent has to act on the Sihati rule within 3 days. | Delete the card and its three `exams.prep.*` entries. |
| D15 | Grade 12's Monday test is written "English", as on the parents' sheet, though the Section's sheet says "English MoE". | The two grades share one table and the parents' sheet says English. | Split the row or add "(Grade 12: English MoE)". |
| D16 | The bell card stays between rounds, and D10's cross-reference line with it. | The line points to the bell; removing one without the other leaves a dangling pointer. | Remove both together. |

### Still open with the school, after review

- Is the 12:10 to 12:30 break on a test day the Salah break? The bell sheet
  has no Salah row; the page copies it and claims nothing.
- A reminder notice near 24 October ("Mid-Term Tests resume Tuesday 27
  October"), dated the day it goes live, if the tests notice should be back in
  the strip for the last three test days.
- The holiday gate (item 5 above) and D7 (the Grade 9 bell) stand.

### Checks after the second commit

`node tools/check.mjs` all passed. `bash tools/render-check.sh` all passed
in both languages. Captures of the revised section at 800px and 380px in both
languages were looked at.


## Third pass, 10 October 2026, after the user's review

The user read the two lead paragraphs and asked where each came from.

- **The marks sentence** had said "In Grades 9 and 10, each test is worth 10
  of the 20 marks for Quarter 1". The restriction was mine: `#s4` is written
  for Grades 9 and 10, so I kept to its scope. The source is not the mid-term
  material at all but the Teachers' Guide assessment breakdown
  (`~/Downloads/Assessment_Breakdown_Teachers_Guide_British_Section_2026-2027_TABLES.pdf`),
  which is Section-wide, and the school's Parent Assessment Guide for Grades
  9 to 12, linked from `#s4`, gives the same 10 of 20 in Quarters 1 and 3
  for every subject. The sentence now names no grade, as the user asked.
- **The Quran and Arabic MoE line** (D13) is gone. Its only source was the
  Section's own student-facing sheet, and the user ruled that the Section's
  internal files are not sources for the page: they were not shared with or
  reviewed by the Head of Section, who said the school's own material is what
  goes to parents. The same rule removed the "Before a test" card (D14):
  stationery and blue pen, and the Sihati make-up rule, were on that sheet
  alone. The device rule survives as the second lead paragraph, because the
  IT portal's rules box, which the Head of Section forwarded, states it
  ("Electronic devices and smartwatches are strictly prohibited in the exam
  hall") and the hub's own phone policy backs it.
- **D15 is moot.** With the Section's sheet out, the parents' sheet is the
  only source for Grade 12's Monday test, and it says English.
- **Source rule, for next time.** Only material the school issued to parents
  or the Head of Section forwarded goes on the page. Recorded in CLAUDE.md,
  in the Tests and exams row of the content sources.

| # | Decision | Why | To reverse |
|---|---|---|---|
| D17 | The marks sentence names no grade. | Section-wide in the Teachers' Guide; Grades 9 to 12 in the Parent Assessment Guide. | Put "In Grades 9 and 10," back in both languages and stamp `exams.lead`. |
| D18 | The device rule is the second lead paragraph, `exams.lead2`, not a card. | One rule does not fill a card, and the "Before a test" heading promised more than one. | Give it a card and a heading key again. |

The glossary rows added for the card (make-up test, Sihati, test room) stay:
a later round may need them, and a glossary row costs nothing.

### Checks after the third pass

`node tools/check.mjs` all passed. `bash tools/render-check.sh` all passed
in both languages. The section was captured again at 380px and 800px in both
languages and looked at.

## Fourth pass, 10 October 2026: the four pre-push questions, answered

The user answered the "before pushing" list.

1. **The holiday.** Fine to publish. While checking the marks claim I found
   the school's own Parent Assessment Guide page, which `#s4` links, lists
   "Additional Holiday on Sunday, Oct 25" in its calendar, so the school had
   already published it.
2. **The Grade 9 bell.** Follow the school's bell as issued: the split is
   deliberate, since Grade 9 is itself split into IG and SAT tracks. D7
   stands and is closed. Recorded in CLAUDE.md, which had wrongly credited
   the Head of Section with confirming it; it was the user.
3. **The reminder notice.** Set up now, so nobody comes back on the day.
   That needed a mechanism (D19) and a notice (D20).
4. **The 12:10 to 12:30 break.** Stays "Break", unnamed, as on the bell sheet.

| # | Decision | Why | To reverse |
|---|---|---|---|
| D19 | A notice dated after today is held back everywhere, bell, strip and change log, until that day, then is new for 14 days from it. One line in the renderer, `if (age < 0) return;`, with its comment. `tools/check.mjs` names each scheduled entry in its notes. The README rule "never date an entry in the future" is rewritten as "a future date schedules an entry"; CLAUDE.md and the comment above `updatesData` say the same. | Before this a future-dated entry sat at the top of the bell list and in the change log with its future date and no badge, which is why the rule existed. The user asked for the reminder to be set up now and not revisited. | Delete the guard line and the check's note, restore the README paragraph, and date the reminder by hand on the day. |
| D20 | The reminder, `2026-10-24-midterm-resume`, dated Saturday 24 October, new until 28 October: "Mid-Term Tests resume on Tuesday 27 October", Mathematics on the 27th for Grades 9 to 12, Arabic or Accounting for Grades 9 and 10 on the 28th, Monday 26 October a normal day with no test. Arabic written and stamped. | The two 10 October notices stop being new on 24 October; this one takes over for the holiday weekend and the last two test days, overlapping them by one day. | Delete the entry. If the push slips so far that the originals outlive it, move its date. |

Tested by rendering a copy of the page with the renderer's clock set to
23 October and to 24 October, in English and Arabic: on the 23rd the
reminder appears nowhere but the JSON; on the 24th it is in the bell, the
strip and the change log, and the strip at 380px shows it at the top with the
two earlier notices below it. `node tools/check.mjs` passes and lists the
scheduled entry; `bash tools/render-check.sh` passes in both languages.

### Still open

Nothing with the school. Before pushing: if the push is not on 10 October,
set the two 10 October notices' `date` to the push day. The reminder's date
stays 24 October.

## Fifth pass, 17 October 2026: the round is postponed

On 15 October 2026 the school administration sent parents, on WhatsApp, a
one-page bilingual letter, "Postponement of Mid-Semester Tests"
(`~/Downloads/Mid Semester Tests Postponement - Q1 2026.2027.pdf`). The
mid-semester tests due to start the next week are postponed, after the
recent period of online learning: many students have not been able to
revise as fully as they would like, and some still have their books at
school. The school hopes to hold them the following week, but that depends
on circumstances beyond its control; it will update parents as soon as it
knows more; questions go to the school office. The letter names Arabic,
English, Math and all Sciences as affected. On 17 October the user asked
for the hub to reflect the postponement, the new dates being not yet
official. Work done on `main`, uncommitted, nothing pushed.

### What changed

- `#exams` is in a "postponed" shape. The subtitle ends "Postponed, new
  dates to follow". The lead states the postponement, the reason, the
  school's hope to hold them the following week, and that the day-by-day
  schedule appears here once the new dates are issued. The test time, the
  school day and the marks sentence moved to a new paragraph,
  `exams.marks`. The device line and the bell card stay. The two
  day-by-day tables came out.
- The hero button "Mid-Term Tests" stays and points to `#exams`, without
  `data-until`.
- Notices: `2026-10-17-midterm-postponed` added; `2026-10-10-midterm`
  reworded to the past tense with `newUntil` 16 October;
  `2026-10-10-holiday` cut back to the holiday; `2026-10-24-midterm-resume`
  deleted before its day.
- Arabic written for every changed string and merged, so every hash is
  fresh. The Arabic of the 18 dictionary entries that left the page is
  kept, merge-ready, in `docs/exams/i18n-ar-tables-2026-10.json`.
  `docs/arabic/translation-review.*` regenerated.
- README "Updating the exam schedule" gained "A postponed round", with
  the recipe for the new window; CLAUDE.md's source row and coupling
  paragraph say the same; the comments in `index.html` above the hero
  buttons and the section describe the state.

### Decisions made for you

| # | Decision | Why | To reverse |
|---|---|---|---|
| D21 | A "postponed" shape rather than a struck-through schedule: the tables come out, the lead carries the postponement, the bell card and the device line stay. | A withdrawn schedule left in view is what a parent skimming on a phone still reads as the plan. The bell and the device rule are the school's standing arrangements for Mid-Term Tests, and README keeps them between rounds. | The tables as they stood are in `git show ec85f5a:index.html` under `#exams`; their Arabic is in `docs/exams/i18n-ar-tables-2026-10.json`. |
| D22 | The lead and the notice say "the following week", the letter's own words, with no date. A first draft said "the week of 25 October"; the user asked on 17 October whether the letter said so, and it does not, so the date came out: the letter went to parents, and the page must not sharpen it. | The letter gives no date; "25 October" was an inference from its date. Sunday 25 October is also a holiday, which keeps its own notice. | Edit `exams.lead` and the notice in both languages, then `stamp`. |
| D23 | The page does not list the affected subjects. | The letter's first sentence postpones "the mid-semester tests"; its list (Arabic, English, Math, all Sciences) reads as school-wide and leaves out the Section's Computer Science or ICT and Accounting tests. Listing it would imply those go ahead, which nobody has said. Open below. | Add a sentence to `exams.lead` in both languages and `stamp`. |
| D24 | The hero button stays, labelled "Mid-Term Tests", with no `data-until`, so it shows until edited. | The section is where the postponement is explained, and a returning parent whose strip is already read has no other pointer. Any retire date would be a guess, and the old one, 28 October, would have hidden it mid-round. | Give it back `data-until` and `hidden`, set to the last test day of the new window, or delete the button. |
| D25 | One new notice, `2026-10-17-midterm-postponed`, dated 17 October, no `newUntil`, label "See Tests and exams". | Dated the day it goes live, as the rule says. | If the push is later than 17 October, set `date` to the push day; the id can stay. When the new window is announced, give it a `newUntil` of the day before that notice. |
| D26 | `2026-10-10-midterm` becomes "Mid-Term Tests were to run from 18 to 28 October", pointing to the later notice, `newUntil` 16 October. `2026-10-10-holiday` keeps the holiday and says the tests that were to follow it are postponed. Both labels now read "See Tests and exams". | README's rule for a superseded timetable notice: past tense, `newUntil` the day before, `stamp`. The ids stay, so read state carries. | Reword and `stamp`. |
| D27 | `2026-10-24-midterm-resume` deleted. | Scheduled for 24 October and never shown, so no browser holds read state under its id. Left in place, it would have announced Mathematics on 27 October. | Its text is under D20 above and in `git show ec85f5a:index.html`. |
| D28 | The letter is not published as a download. | The page is the copy, as it was for the schedule sheets (decision 3); every parent has the letter on WhatsApp. | Put the PDF in `assets/` and add a library row. It is bilingual, so no `data-pdf-en` on its link. |

The Arabic follows the letter's own Arabic where it has the sentence (the
reason, "circumstances beyond our control", "we will update you"), with
the glossary's terms, اختبارات منتصف الفصل الدراسي الأول and إجازة, and
the respectful plural, وستوافيكم.

### Checks run

`node tools/check.mjs` all passed. `bash tools/render-check.sh` all passed
in both languages, including the 380px overflow check and the language
round trip. The section, the hero, the open bell and the strip were
captured at a true 380px viewport in English and Arabic and looked at: the
new notice heads the bell and the strip with the unread bar, the reworded
10 October schedule notice has lost it, the button reads "Mid-Term Tests"
and اختبارات منتصف الفصل, and nothing wraps badly.

### Open with the school, and for you

1. **Which tests move.** The letter names Arabic, English, Math and all
   Sciences. The Section's round also had Computer Science or ICT
   (Grades 9 and 10, Wednesday 21), Biology or Computer Science (Grades
   11 and 12, Sunday 18) and Arabic or Accounting (Grades 9 and 10,
   Wednesday 28). The page says the round is postponed as a whole. Confirm
   with the Head of Section that nothing from it goes ahead next week.
2. **The holiday.** The page still says Sunday 25 October is a holiday; the
   letter does not mention it. Confirm it stands.
3. **The notice date.** Dated 17 October. Change it to the push day if that
   is later.
4. **The new window.** The recipe is README, "A postponed round".

## Sixth pass, 1 December 2026: the Quarter 2 quizzes

On 1 December 2026 the Head of Section, Mr. Farhan Hussein, issued the
Quarter 2 quiz letters to parents, one per grade and stream, committed in
587e7e6 as `assets/quiz-schedule-q2-2026-27/`. The quizzes run in Weeks 16
and 17, Sunday 6 to Thursday 17 December 2026, all online on Schoology from
4:00 to 5:00 PM, with a second quiz for 9IG and 10IG on Thursday 10 December,
MoE Arabic from 4:00 to 5:00 PM then Arabic or Accounting from 5:00 to
6:00 PM. Grades 11 and 12 Science finish on Tuesday 15 December. Quran is
quizzed in each class's regular Quran lesson. The same day he asked for the
grade labels 9IG, 10IG, 11AS and 12A2 in all the new content, in both
languages, so parents can tell the streams apart. Work done on `main`,
committed locally, nothing pushed.

### What changed

- `#exams` carries the quizzes first: `exams.sub` names them; two leads,
  `exams.q2.lead` (window, Schoology, the time, Quran) and
  `exams.q2.material` (Schoology, the weekly plans and the linked Material
  Covered page); a table for 9IG and 10IG and one for 11AS and 12A2 Science;
  a "During the quiz weeks" card; and the five letters as document rows.
- The postponed Semester One round follows under a new heading,
  `exams.q1.h`, "Semester One Mid-Term Tests: postponed". Its three
  paragraphs and the bell card are unchanged in wording; the paragraphs
  dropped the `lead` class so the quizzes read as the current item.
- The hero button reads "Quarter 2 Quizzes" and retires itself after
  Thursday 17 December at 11:59 PM.
- Two notices: `2026-12-01-quizzes-q2` and `2026-12-13-quizzes-week-17`.
- The library gained a "Quarter 2 quizzes" group: the five letters and the
  Material Covered page.
- Arabic for every new and changed string, merged and stamped;
  `docs/arabic/translation-review.*` regenerated. The new terms are listed
  in D38; the glossary itself was not edited in this pass.

### Decisions made for you

| # | Decision | Why | To reverse |
|---|---|---|---|
| D29 | The postponement stays, below the quizzes, under its own heading. | You asked to keep it unless CLAUDE.md or README clearly says how to retire it. README covers a postponed round's new window and the swap between rounds, not a new round arriving while one is still postponed. | Delete `exams.q1.h`, the three paragraphs and the bell card with their Arabic, and the `schedule.exams` line with them (D16). |
| D30 | Grade labels 9IG, 10IG, 11AS and 12A2 in every new heading, link label and notice, in Latin letters inside the Arabic (الصفان 9IG و10IG). | The Head of Section's request of 1 December 2026; class names stay Latin by the Arabic rules. The section subtitle names no grade. | Edit the `exams.q2.g*.h`, `doc.q2.g*.t` keys and the two notices in both languages, then `stamp`. |
| D31 | Two columns, day and subject, with Week 16 and Week 17 as group rows (`tr.grp`); the time is in the lead, and the one exception, Thursday 10 December for 9IG and 10IG, carries its two times in its cell. | D2's reasoning still holds at 380px; the week rows follow the letters' Week column. | Add a time column and key its cells. |
| D32 | Subject names as the hub writes them for 9IG and 10IG: Social Studies (KSAH), Business Studies, and "or" for the letters' slash. For 11AS and 12A2, plain "Social Studies", since the hub names KSAH only for Grades 9 and 10. | D4, one name per subject across the page. | Edit `subj.*` use in the 9IG and 10IG table, or `exams.s.social`. |
| D33 | 11AS and 12A2 have muted "No quiz" rows on Wednesday 16 and Thursday 17 December. | The window in the subtitle and notice runs to the 17th; the Semester One round did the same for 28 October. | Delete the two `tr.off` rows. |
| D34 | The technical contact is the boys one only, Mr. Abdul Salam Tawab, 051 124 3618, and the boys Head of School, Mr. Farhan Hussein, 054 987 4933, in the hub's phone format. | The hub is boys campus only. | Edit `exams.q2.rem.tech` in both languages. |
| D35 | The letters are document rows, in the section and in the library, each with `data-pdf-en`. The Arts letters are not linked. `all-grades.pdf` is linked as asked and described as "every letter, 6 pages", though it holds the two Arts letters too. | The in-section download pattern of Policies and Assessment; the library holds every document. | Delete the rows and their `doc.q2.*` keys. |
| D36 | The hero button was relabelled "Quarter 2 Quizzes" with `data-until` 17 December. It replaces D24's undated "Mid-Term Tests" button; the postponed round has no button of its own. | README, "For the next round", step 2. | Put `Mid-Term Tests` back without `data-until` and `hidden`. |
| D37 | Two notices, both with `newUntil` 17 December: the round, dated 1 December, and a Week 17 reminder scheduled for Sunday 13 December. | A notice dated 1 December is new until 15 December; the round ends on the 17th, and CLAUDE.md asks for a scheduled reminder when a round outlasts the window. | Delete `2026-12-13-quizzes-week-17`. |
| D38 | New Arabic terms: quiz اختبار قصير, quizzes الاختبارات القصيرة, Week الأسبوع, sick leave note تقرير إجازة مرضية, MoE Arabic اللغة العربية لمنهج وزارة التعليم; Sehhaty is the Sihati of the glossary, تطبيق صحتي. They are proposed for the glossary in `docs/superpowers/specs/2026-09-30-arabic-language-design.md`, which this pass did not edit, with 9IG to 12A2 added to its Latin-letters rule. | The glossary had no term for a quiz. | Edit the strings, then `stamp`. |

### Checks run

`node tools/check.mjs` all passed, naming the scheduled reminder.
`bash tools/render-check.sh` all passed in both languages, including the
380px overflow check and the language round trip. The section was captured
at a true 380px viewport in English and Arabic and looked at; two wraps were
fixed with non-breaking spaces (the Thursday 10 time ranges and the phone
numbers).

### Open

1. Whether the Semester One Mid-Term Tests are still to be held. The page
   still says new dates will follow.
2. The school's own Arabic for "quiz", if it has one, and adding the D38
   terms to the glossary.
3. Remove the quiz content after 17 December; see README, "A round beside a
   postponed one".

## Seventh pass, 1 December 2026: the Mid-Term Tests come off

The owner decided that the Semester One Mid-Term Tests, postponed by the
school on 15 October 2026, never happened and will not happen, and that
keeping them on the page confuses parents. Everything that presented them
as current, pending or upcoming came off. This answers item 1 under "Open"
in the fifth and sixth passes. Work done on `main` from ddba297, committed
locally, nothing pushed.

### What came off the page, in both languages

- In `#exams`: the heading "Semester One Mid-Term Tests: postponed"
  (`exams.q1.h`), the postponement paragraph (`exams.lead`), the test time
  and marks paragraph (`exams.marks`), the device line (`exams.lead2`) and
  the Zero Period bell card with its two tables. The section is now the
  Quarter 2 quizzes alone.
- Under the timetable note in `#schedule`: "On a day with a test, the
  school day follows the Zero Period bell instead. See Tests and exams."
  (`schedule.exams`).
- The 36 Arabic entries those elements used, deleted after the check named
  each as an orphan. Shared keys such as `common.grade9` stay.
- The bell card's CSS (`tr.test`, `.bells`), which nothing else used.
- The hero comment and the section comment no longer describe the round
  as pending. No library row, Start here card or hero button existed only
  for it: the letters were never published (D28), and the hero button
  already named the quizzes (D36).

### The notices

| Notice | Kept, changed or removed | Now |
|---|---|---|
| `2026-10-17-midterm-postponed` | Kept, reworded | "Mid-Term Tests postponed on 15 October": the postponement, its date and the school's reason, with no promise of new dates. Link to `#exams` removed. `newUntil` 30 November, the day before the quiz notice that supersedes it. |
| `2026-10-10-midterm` | Kept, reworded | Title unchanged. Text "This schedule was withdrawn when the school postponed the tests on 15 October.", without "for what happens next". Link removed. `newUntil` 16 October, as before. |
| `2026-10-10-holiday` | Kept, reworded | Title unchanged. Text "Sunday 25 October was a holiday, with no school.", without the postponement sentence. Link removed. `newUntil` 25 October, as before. |

None was new or unread before the change: the newest was dated 17 October,
45 days ago, outside the 14-day window. No id changed. The Arabic of each
was rewritten and stamped. Nothing else in `updatesData` mentioned the
round.

### Decisions made for you

| # | Decision | Why | To reverse |
|---|---|---|---|
| D39 | The notices record the postponement and do not say the tests will not be held. | The source rule: only what the school issued or the Head of Section forwarded goes to parents, and no school notice cancelling the round has been seen. The owner's decision governs the page, not what it announces. | If the school announces it, add a notice and reword these. |
| D40 | Links to `#exams` came off the three notices. | The section no longer mentions the round, so the link would lead a parent to the quizzes instead. | Put `href`, `label` and `labelAr` back and `stamp`. |
| D41 | The Zero Period bell's CSS came off with its card, unlike the `.agenda` rules, which were kept for reuse. | The card, its Arabic and its CSS are restored together from `git show ddba297:index.html` if a later round uses that bell. | Restore from that commit. |
| D42 | `docs/exams/i18n-ar-tables-2026-10.json` stays. | Nothing in the docs says to delete it; it is a record of the tables' Arabic. | Delete it and the two README mentions. |
| D43 | `#s4`, How marks are built, is unchanged. It still shows a Mid-Term Test worth 10 marks in Quarter 1. | It is the Teachers' Guide breakdown, the school's assessment policy, not the round presented as pending. How the Quarter 1 marks are awarded without the tests is a question for the school. | Edit the table when the school says. |

### Checks run

`node tools/check.mjs`, `bash tools/render-check.sh` (both languages, 380px)
and `node --test tools/i18n.test.mjs` all passed. The section and the
timetable note were captured at 380px in English and Arabic and looked at.

### Open

1. How Quarter 1 is marked without the Mid-Term Tests (D43).
2. The D38 terms still to be added to the glossary.
