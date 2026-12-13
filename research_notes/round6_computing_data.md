# Round 6: computing / data / IT master's for a BME graduate (13 Dec 2026)

Scope: course-based, in-person master's in computing / data / IT / digital media that accept engineering/STEM or any-degree graduates (possibly with qualifying courses); Duolingo accepted at 125 overall (subscores 115-130); public PGWP-eligible DLI; total tuition + fees + health < CAD 30,000 (stretch ~33,000); Fall 2027 / Winter 2028 deadline open.
Evidence rules: 00_agent_brief.md. Excluded schools listed in the coordinator task are not re-researched.

## Plan
1. Discovery: WebSearch for computing/data master's in schools not yet covered (Lethbridge, TRU, Royal Roads, StFX, Acadia, OCAD U, Centre for Digital Media, KPU, Nipissing, Brock, Moncton, colleges, private universities).
2. DLI JSON check for any new institution.
3. Deep checks only where bar/degree rule might pass.

## Blocked hosts
(filled in as found)

## 1. St. Francis Xavier University (Antigonish, NS): Master of Applied Computer Science (MACS, course-based) - FAIL cost (+ CS-course prerequisite)
- HOST NOTE: www.stfx.ca, stfx.ca and business.stfx.ca return Akamai "Access Denied" (HTTP 403, errors.edgesuite.net reference) to curl and headless Chromium. The official mirror host devl.stfx.ca (redirect target of devl.stfx.ca/node/31466) served the pages below; content dated 2026-27, but it is a "devl" host, so re-verify on www.stfx.ca from a normal browser.
- Program page https://devl.stfx.ca/programs-courses/programs/master-applied-computer-science : "course-based Master of Applied Computer Science (MACS) program, completed over 2 years of full-time study"; Delivery "In-person"; open to "an undergraduate major in Computer Science, or the equivalent combination of courses".
- Bar/degree: "4-year degree in Computer Science (or equivalent) with a minimum average of 70%. (Typically students will have completed at least 12 undergraduate courses in computer science." -> bar would pass on 70.51%; BME with ~6-8 computing courses is short of "12" (F6 doubtful).
- English: IELTS "6.5 with no band below 6"; recognized-tests list (https://devl.stfx.ca/node/21661#ept): Duolingo "115 with no integrated subscore lower than 100" -> PASS for 125.
- Deadline: "May 1 for International students." Contact macs@stfx.ca.
- Fees 2026-27 (https://devl.stfx.ca/student-accounts, "Master of Applied Computer Science"): International tuition $8,615.00 + International Student Fee $8,615.00 + IT 494 + facilities 240 + fitness 141 + SU 209.10 + Bloomfield 25 + H&W 125 + My Virtual Doctor 49 + "International Health Plan (Mandatory)" 1,305 + dental 270 = "Total ... $20,088.10"; "Fees are for 18 credits, taken within the September to April academic year." Two years -> 2 x 20,088.10 = 40,176.20 (39,636 without dental). FAIL F3.

## 2. Thompson Rivers University (Kamloops, BC): MSc Data Science (project option) - FAIL bar
- https://www.tru.ca/science/programs/mscds/admission/admission-requirements.html : "Acceptable four (4) year bachelor degree or equivalent in a discipline of science, or a related discipline with a minimum average grade in the last 60 credits of: B (GPA of 3.00 on a scale of 4.33) for project option"; "Preference will be given to students who have specialized in ... Statistics, Computing Science, Mathematics and Engineering." Degree field would pass (engineering named) but a 3.00/4.33 "B" bar fails F1 (no probationary clause on page). English: IELTS "6.5 with no band below 6.0" (Duolingo not checked). Cost earlier rounds: > $39k (round4_more_options_tech.md). FAIL.

## 3. University of Lethbridge: MSc Management (Business Analytics / Information Systems majors) - FAIL bar (prior-round evidence); HOST TLS ERROR this round
- HOST: www.ulethbridge.ca -> curl "SSL certificate problem: unable to get local issuer certificate" even with --cacert /root/.ccr/ca-bundle.crt; headless Chromium returned an empty DOM. Not verifiable this round.
- Prior-round evidence (opened then): U of L Master of Science "minimum GPA of 3.00 on the last 20 graded" courses (https://www.ulethbridge.ca/future-student/graduate-studies/master-science). The MSc Management (search result https://www.ulethbridge.ca/future-student/graduate-studies/master-science-management) is a U of L MSc; same 3.00 bar assumed (UNCONFIRMED for this major). No new data-science master's found; only a Graduate Certificate in Foundations of Data Science (search snippet, not opened).

## 4. Acadia University (Wolfville, NS): MSc Computer Science, course-based option (16 months) - FAIL F6 (required CS courses)
- https://cs.acadiau.ca/graduate.html : "The course-based MSc in Computer Science will extend your knowledge in the field without involving a thesis."; "Course based ... normally requires 16 months of study. Courses take place in-person"; "21 credit-hours of advanced coursework".
- https://cs.acadiau.ca/grad_guide.html : "Make sure you have a bachelor's degree in Computer Science or equivalent (i.e., BSc in Computer Engineering)."; "Applicants must have completed all courses listed in Table 1 with a B- (70%) or better. Students missing a maximum of two courses from Table 1, may be considered if a faculty member reflected interest to supervise you." Table 1 = Data Structures & Algorithms, Data Communication & Computer Networks, Analysis of Algorithms, Artificial Intelligence I, Operating Systems, Data Base Management Systems, Calculus I, Discrete Mathematics, Statistics 1. The BME transcript lacks at least Data Structures & Algorithms, Analysis of Algorithms, Operating Systems, Discrete Math (and probably Networks/AI) -> more than two missing. FAIL F6.

## 5. Centre for Digital Media (Vancouver; UBC/SFU/ECUAD/BCIT): Master of Digital Media - FAIL bar
- https://thecdm.ca/program/admission-requirements : "Minimum overall average in the B+ range (76% or higher) in third and fourth year courses."; "IELTS (Academic): Overall 6.5, with a minimum of 6.0 in each section." FAIL F1. (Cost not checked; aggregator figure ~$56k, not evidence.)

## 6. Brock University: MSc Computer Science (MRP/thesis) - FAIL F4 (snippets only; host blocked)
- brocku.ca: curl HTTP 403 "Just a moment..." (Cloudflare) on https://brocku.ca/programs/graduate/msc-cosc (13 Dec 2026). SEARCH SNIPPETS, NOT OPENED: graduate calendar "agreement from a faculty advisor to supervise the student is also required for admission"; "at least 4 upper-level half-courses in topics in computer science"; MRP "4 terms (16 months)". No course-only route. FAIL F4 (+F6).

## 7. Nipissing University - no computing/data master's
- 2025-26 calendar index https://academiccalendar.nipissingu.ca/2025/default.html lists master's: MA History, MA Sociology, MEd, MES/MESc, MSc Kinesiology, MSc Mathematics only ("Computer Science" and "Data Science" entries are undergraduate). N/A.

## 8. Humber Polytechnic (Toronto): Master of Engineering in Advanced Manufacturing Engineering (first Humber master's, Fall 2026) - HOST BLOCKED; likely FAIL cost; DLI Grad Program "No"
- humber.ca and appliedtechnology.humber.ca: HTTP 403 from CloudFront ("ERROR: The request could not be satisfied ... Request blocked.") to curl and headless Chromium. Not verifiable.
- Aggregator figures (NOT evidence): "two-year, six-semester"; international ~"$23,320 per year" -> ~ $46k+ for 2 years -> likely FAIL F3. Not computing anyway.
- DLI JSON (fetched 13 Dec 2026): "Humber College | O19376943122 | ... | Grad Program No | PGWP Yes | Public institution" -> a master's here would need a PAL (no graduate-program exemption flag).

## 9. Royal Roads University - host blocked; no IT/data master's found
- www.royalroads.ca: Akamai "Access Denied" (HTTP 403, errors.edgesuite.net reference) to curl on /programs. Search found no RRU master's in IT/data analytics; MA Learning and Technology is "entirely online" (search snippet, not opened) -> F5. Covered also by the parallel round6_health_business agent.

## 10. MacEwan, Mount Royal, Ontario colleges (Conestoga, Centennial, Fanshawe, George Brown) - no master's
- DLI JSON (13 Dec 2026) Grad Program "No" for all; WebSearch found no approved computing/data master's (MRU partnership hosts Royal Roads online graduate certificates only - search snippet). Seneca MAI (cost) and Sheridan MAGIE (degree field/portfolio) already failed in round 2.

## 11. Private / non-Canadian institutions (DLI JSON, 13 Dec 2026) - EXCLUDED (private)
- University of Niagara Falls Canada | O287430643972 | Niagara Falls | Grad Program No | PGWP Yes | Private institution (Master of Data Analytics exists per search; excluded as private, and Grad Program "No" = PAL needed).
- Yorkville University O129034707957 (BC) / O19396019511 (ON): Grad No, PGWP "Details", Private. University Canada West O19377235822: Grad No, PGWP "Details", Private. Trinity Western O19347055392: Grad No, PGWP "Details", Private.
- Fairleigh Dickinson University (Vancouver) O19227134842 and Northeastern University (Vancouver O142031583162 / Toronto O141550844262): PGWP "Details", Private; these award US degrees, and IRCC excludes a program "at a non-Canadian institution located in Canada" (round2_bc_north_pgwp.md) -> not PGWP-eligible.

## 12. French-language (Université de Moncton, Sainte-Anne, Saint-Boniface, Hearst) - FAIL English-only applicant
- All Grad Program Yes / PGWP Yes in the DLI JSON, but instruction is in French; Duolingo English does not satisfy a French requirement. Moncton MScA engineering already FAIL F4 (round 4).

## Blocked hosts (this round)
- www.stfx.ca / stfx.ca / business.stfx.ca: Akamai "Access Denied" HTTP 403 (worked around via official devl.stfx.ca mirror).
- www.ulethbridge.ca: curl "SSL certificate problem: unable to get local issuer certificate" (also with the proxy CA bundle); Chromium empty DOM.
- brocku.ca: HTTP 403 Cloudflare "Just a moment...".
- humber.ca, appliedtechnology.humber.ca: HTTP 403 CloudFront "Request blocked."
- www.royalroads.ca: Akamai "Access Denied" HTTP 403.

## Bottom line (round 6 computing/data)
No computing / data / IT master's clears all filters. The two programs whose grade bars would pass on the 70.51% average (StFX MACS "minimum average of 70%"; Acadia course-based MSc CS "B- (70%)" per required course) fail on cost (StFX: 2 x $20,088.10 = $40,176.20, 2026-27) or on required CS courses (Acadia: more than two of nine Table 1 courses missing). Everything else fails on bar (TRU, Lethbridge, CDM), supervisor (Brock), absence of a program (Nipissing, MacEwan, MRU, colleges), private status, or French language.
