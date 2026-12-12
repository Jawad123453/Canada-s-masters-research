# Round 5: University of Ottawa, all course-based (non-thesis) master's, any faculty (12 Dec 2026)

Scope: every uOttawa course-based / non-thesis master's offered in English (or bilingual) to international applicants, screened on: admission bar (uOttawa Lebanon row "12/20 or Good or B"), degree/experience prerequisites, cost (tuition + mandatory fees + UHIP; target < CAD 30,000, stretch ~36,000 for 1-year/strong fit), English test, intakes/deadlines for Fall 2027 / Winter 2028, delivery (PGWP).

Evidence rules: official uottawa.ca / catalogue.uottawa.ca / dnn.uottawa.ca pages (and canada.ca for DLI/PGWP), opened in full via curl / headless Chromium / Playwright. Quotes verbatim (<15 words). Fee year stated. No applicant data in this file.

Builds on round4_more_options_tech.md section 1 (Systems Engineering, fee tool, ancillary fees, DLI O19397188593 PGWP "Yes").

## Blocked hosts
(see end of file)

## Plan
1. Re-verify Lebanon row + general bar + average rule.
2. List all master's programs in catalogue.uottawa.ca (graduate) and pick course-based / non-thesis options in English.
3. Pull per-unit international rates from the fee tool for all graduate programs (Playwright).
4. Screen each: bar, prerequisites, experience, cost; deep-check survivors (requirements tool: deadlines, English, length).

## 1. General rules (re-verified 12 Dec 2026)
- Lebanon row, https://www.uottawa.ca/study/graduate-studies/international-equivalencies (country table, Lebanon): Master's — "Bachelor / Licence / Prof. Title (minimum 4 years)" — minimum grade "12/20 or Good or B". Doctorate row: "14/20; B+; Very Good".
- Same page caveat: "some programs require higher averages"; "This tool is intended as a general reference".
- Average rule (same page, "For admission to a graduate diploma or master's program"): "The final grades of the 20 most recent one-term university courses* are taken into account." (*"approximately equal to two years of full-time study"); result "transposed to the uOttawa grading scale". NOTE: uOttawa does not publish how a Lebanese /20 average maps to 75% (B+); programs with a B+ (75%) bar dropped per brief, but the mapping is UNCONFIRMED.
- Some Education pages say "minimum overall undergraduate average of 70% (B)" — "overall" may or may not override the last-20-courses rule (UNCONFIRMED; ask).

## 2. Tuition 2026-27, International, Graduate (master's), Full time (uOttawa fee tool)
Source: https://dnn.uottawa.ca/en/Utilities/University-Fees/Tuition-Fees-INTL (embedded in https://www.uottawa.ca/study/fees-financial-support/university-fees/tuition-international); read with Playwright (select year 2026-2027 > Graduate (master's, graduate diploma) > faculty > discipline > Full time > Submit). Same rate at every progress level unless noted.
- Flat rate per term: Arts most disciplines CA$9,720.89; Information Studies / Translation CA$10,000.44; Communication (MC) CA$10,502.33. Education CA$11,419.68; Education (Counselling Psychology) CA$12,798.67. Health Sciences: Interdisciplinary Health Sciences CA$9,815.26; Human Kinetics CA$9,815.26; Human Kinetics (MScHK) CA$10,000.47; Nursing / Nutrition CA$11,990.67; OT / PT / SLP / Audiology CA$9,815.26. Medicine: most CA$9,720.89; Epidemiology CA$9,904.31; Public Health CA$11,025.00. Science (all incl. Math & Stats, Physics) CA$9,720.89. Social Sciences most CA$9,815.26; Environmental Sustainability CA$9,720.89; Psychedelics CA$10,000.00; Social Work CA$10,900.60. Telfer: MSc Management / Health Systems CA$11,851.94; MHA CA$9,552.94; MBA 12-month CA$23,557.41; MBA 24-month CA$11,788.94. Law (Thesis) CA$10,000.44.
- Per unit: Systems Science and Engineering (MSysScEng) CA$1,079.68; MTDI CA$1,079.68; Computer Science (Coursework and Project) CA$1,155.27; ECE/Mech/Civil/Chem/Env/AMM/BME/Entrepreneurial MEng and Engineering Management (Master's) CA$1,421.91; Law (Course/Research Paper) CA$1,428.64.
- Ancillary 2026-27 (from round4, estimating-total-university-fees page, Graduate International): $1,061.91 per Fall/Winter term including UHIP $316.00 and health/dental $258.05; Spring GSAED $85.23 instead of $126.13 (=> ~$1,021.01 if all items charged in Spring; UNCONFIRMED which items apply in Spring).
- CONFIRMED official 3-term example, https://www.uottawa.ca/study/fees-financial-support/university-fees/estimating-total-university-fees (tab "Graduate — International student", "full-time first-year international student in a graduate (master's or graduate diploma) program — three terms", "Based on 2026–2027 university fees"): Tuition "$9,815.26" each term; U-Pass $240.67; Health Services $22.00; Sports $86.59; University Centre $12.47; Insurance (dental and health) $258.05; UHIP $316.00; GSAED $126.13 / $126.13 / $85.23; "Total per term $10,877.17 $10,877.17 $10,836.27" => 3 terms = $32,590.61 (+ faculty association / incidental / administrative fees "varies"). Spring term carries the same ancillaries (incl. UHIP).
  - Non-tuition per Fall/Winter term = $1,061.91; Spring = $1,021.01.
- English (general chart), https://www.uottawa.ca/study/graduate-studies/how-to-apply ("English proficiency test chart"): "IELTS Academic/ IELTS Academic One Skill Retake 6.5 (overall); 6.5 (writing); no partial score below 6". Chart lists TOEFL, IELTS Academic, Cambridge, PTE, CAEL only; no Duolingo row (Duolingo NOT accepted, re-verified 12 Dec 2026). Same page: "average of 70% (B), based on your last 20 courses."
- Program-specific requirements tool: https://dnn.uottawa.ca/en/Utilities/Specific-Requirements/Graduate-programs?Id=N (IDs 1-399 scanned with Playwright; IDs cited below).
- DLI: O19397188593, PGWP "Yes" (round4, canada.ca DLI JSON).

## 3. VIABLE programs

### 3.1 MSc Interdisciplinary Health Sciences, coursework option (Faculty of Health Sciences) — BEST COST / 12 months
- Catalogue https://catalogue.uottawa.ca/en/graduate/master-science-interdisciplinary-health-sciences/ : Language "English / French"; options "with coursework (3 full-time terms; 12 consecutive months)"; "with coursework and co-op (4 full-time terms; 16 consecutive months)"; registration "Full-time".
- Bar: "Hold an honours bachelor's degree with a minimum average of 70% (B), calculated in accordance with graduate studies guidelines." Prerequisite: "previous studies must include a university-level statistics course." Supervisor only for thesis: "For MSc with thesis option, identify at least one professor..." (coursework: none). Possible extra courses: "maximum of 9 course units" set by committee. Co-op needs "80% (A-)".
- Coursework requirements: 15 units of HSS 61xx compulsory modules (1.5 units each, incl. seminar HSS 6102) + 3 units advanced methods + "HSS 6900 Capstone Group Project ... 6 Units" + 3 elective units (= 27 units). "expected to fulfill all program requirements within 12 months". Passing grade "C+".
- Requirements tool Id=378 ("Interdisciplinary Health Sciences coursework option"): International deadline Fall "December 1" (no Winter/Summer intake); "Complete applications received after the application deadline will be evaluated based on available space."; English "IELTS 6.5, 6.5 (Writing); 6 (Individual)"; documents "Letter of intent (2 pages)", "Resume", 1 transcript, no reference letters listed; fee "CA$125.00"; "admission to this program is competitive". Contact fhs.academic.office@uOttawa.ca.
- Cost (2026-27): fee tool "Health Sciences | Interdisciplinary Health Sciences | Full time (flat rate)" "CA$9,815.26" per term = exactly the official 3-term example: 3 x 9,815.26 = 29,445.78 tuition + 1,061.91 + 1,061.91 + 1,021.01 = 3,144.83 ancillary incl. UHIP => 32,590.61 (+ faculty association/incidental "varies"). Fee-increase risk: at +7% (international cap noted in round4) 2027-28 tuition ~31,507 => ~34.7k total.
- Delivery: no online statement in catalogue (assumed in person; UNCONFIRMED). PGWP: 12-month program => PGWP length tied to program length (check canada.ca rules).
- Timing risk: Fall 2027 deadline = 1 Dec 2026 (already passed on 12 Dec 2026); late files "evaluated based on available space". Otherwise Fall 2028 (deadline 1 Dec 2027). No Winter intake.

### 3.2 M.Eng. Systems Engineering, coursework (Faculty of Engineering) — closest technical fit, cost at stretch cap
- See round4 for full quotes. Catalogue https://catalogue.uottawa.ca/en/graduate/master-engineering-systems-engineering/ (re-read 12 Dec 2026): "bachelor's degree in Computer Science, Economics, Engineering, Mathematics, Operations Research, Science or a related area with a minimum average of B (70%)"; prerequisites "probability, linear algebra, differential equations and computer programming"; "30 course units" (GNG 5301, SYS 5100, SYS 5160 + 6 units GNG 5902/SYS 5975 + 15 optional); "Candidates must clearly select the program without thesis on their application form."; language "English"; summer "considered a regularly scheduled break".
- Requirements tool Id=106: International "February 1 (English Program only)" (Fall) / "April 30 (English Program only)" (Winter); "Average time to completion 6 terms"; IELTS 6.5 / 6.5 writing / 6; 1 reference; resume; CA$125. Concentration in Interdisciplinary AI (Id=340): same bar, deadlines and English.
- Cost (2026-27): "Systems Science and Engineering (MSysScEng) | Full time (per unit)" "CA$1,079.68" -> 30 x 1,079.68 = 32,390.40 + 3 study terms x 1,061.91 + summer UHIP 316 = 35,892.13 (4 study terms: 36,954.04). UNCONFIRMED that renamed M.Eng. (and IAI concentration) bills at this rate. Contact engineering.grad@uottawa.ca.

## 4. DROPPED (one reason each; catalogue = https://catalogue.uottawa.ca/en/graduate/<slug>/, tool = requirements tool Id)
Engineering / computing
- M.Eng. ECE, Mechanical, Civil, Chemical, Environmental, Advanced Materials & Manufacturing: cost — fee tool "CA$1,421.91" per unit x 30 = 42,657.30 tuition (bars 70% (B) but discipline degree "or equivalent").
- M.Eng. Biomedical (+ Clinical Engineering): bar — tool Id=18 "B+ (75%) four-year bachelor's degree in engineering, science..."; also cost 1,421.91/unit.
- M.Eng. ECE Applied AI: "minimum average of 75% (B+)". M.Eng. Entrepreneurial Engineering Design: "minimum admission average of 80% (A-)".
- M.Eng. Engineering Management (campus): "A minimum 2 years of experience" + cost 1,421.91/unit. Online version: online (PGWP).
- MCS (coursework and project): degree — "bachelor of science degree with honours in computer science (or equivalent)"; cost 30 x 1,155.27 = 34,658.10 + ancillaries ~3.5k > 36k; IELTS 7.0 (tool Id=33).
- MDTI (+ Data Science, UX) and MSc DTI: "minimum admission average of 75% (B+)". MDTI online / MIAI online: online + "A minimum 2 years of experience".
Health Sciences / Medicine / Science
- MSc IHS concentrations (Integrative Health Biosciences, Population & Public Health, Technologies & Innovation): "with thesis" only (supervisor).
- MHK Sport Management: degree — tool Id=118 "B in a honours Bachelor's degree in Human Kinetics or in a relevent field"; Fall only, international deadline "December 1" (passed for Fall 2027). Cost would be 3 x 9,815.26 (~32.6k) if eligible.
- MHK Mental Performance Consulting: degree (human kinetics or related) + "5 full-time terms" (5 x 9,815.26 = 49,076 tuition).
- MSc Occupational Therapy, Audiology (Audiologie), Physiotherapy (Physiothérapie): French-language / rehab prerequisites; PT "B+ (75%)". SLP: prerequisite courses, competitive.
- MSc Nursing (all): nursing degree. MSc Nutrition, Biology, Earth Sciences, Chemistry, MSc/MA Human Kinetics: thesis only.
- MSc Epidemiology (research paper option): "minimum average of B+"; 4 terms x 9,904.31 = 39,617 tuition.
- MPH (all): "minimum average of B+ (75%)". MSc Health Systems: "at least a 75% (B+)". MHA: "admission average of 75% (B+)".
- MSc Biochemistry / Cellular & Molecular Medicine / Microbiology & Immunology / Neuroscience (research-project option): B+ (75%). MSc Clinical Science & Translational Medicine: "minimum average of 75% (B+)".
- MASc Anatomical Sciences Education (incl. 1-year intensive): "minimum average of 75-79% (B+)".
- MSc Mathematics & Statistics (coursework): "minimum average of 75% (B+)". MSc Physics (courses only): degree "Physics or a related discipline" + 4 terms x 9,720.89 = 38,884 tuition.
- MSc Environmental Sustainability: "minimum average of B+ (75%)".
Telfer
- MSc Management (all concentrations, 1-year project option): tool Id=299/374 "B+ (75%) in an honours Bachelors degree"; GMAT; cost 3 x 11,851.94 = 35,555.82 + ancillaries.
- MBA: "A minimum of three years of full-time managerial or professional work experience is required"; 12-month MBA "CA$23,557.41" per term.
- Master of Business in Complex Project Leadership: "at least 12 years of experience".
Education
- M.Ed. Studies in Teaching & Learning / Societies, Cultures & Languages (in person, 3 terms): tool Id=160/154 "honours bachelor's degree in Education or the equivalent"; IELTS "7 in three individual tests and 6 in the fourth"; international deadline "November 1" (Fall only, passed); cost 3 x 11,419.68 + 3,144.83 = 37,403.87.
- M.Ed. Health Professions Education, Leadership/Policy/Evaluation, Second Language Education, Teaching & Learning (virtual): "offered online" (PGWP). Minority Language Contexts: "French-only". Counselling Psychology: psychology prerequisites, CA$12,798.67/term. MA Education: thesis.
Arts / Social Sciences / Law
- Master of Information Studies: "passive knowledge" of the other language required; "At least 25% of courses must be completed in the second language" (French).
- MA / Master of Communication: Communication major, or other degree "with three or more years of relevant experience".
- MA Psychedelics & Consciousness Studies: "previous graduate-level course in cultural diversity or multicultural counseling".
- MA Sociology (course-based professional): "honours BA in sociology or equivalent field". MA Anthropology, Political Science, Feminist & Gender Studies ("social sciences, health sciences, arts, education or law"), Spanish, Classics, Bilingualism Studies ("Second Language Teaching ... Applied Linguistics"), English, History, Philosophy, Linguistics, Religious Studies, Theatre, Music, Visual Arts, World Literatures: discipline degree (and/or B+).
- MA/MSc Geography: "Honours Bachelor in Geography or in Environmental Studies ... at least (B+)".
- MA Economics "B+" (75%); MA Public Administration, Criminology, GID, Security & Defence: 75% (B+); MA Public & International Affairs: 75% + "2 years of full-time professional work experience".
- Master of Translation / Conference Interpreting / MA Translation Studies: French-English translation competence (not viable without French). MSW: "Offered in French only" (tool Id=103) + social work degree.
- LLM (all): "completed their undergraduate law degree".

## Blocked hosts
None. catalogue.uottawa.ca returns HTTP 202 with an empty body to curl (bot challenge); read with Playwright/headless Chromium instead. Fee and requirements tools (dnn.uottawa.ca) need Playwright (fee tool requires clicking "Submit").
