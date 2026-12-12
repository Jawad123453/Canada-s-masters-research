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
