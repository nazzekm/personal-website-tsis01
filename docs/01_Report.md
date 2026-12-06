# TSIS #01 — Engineering report draft

**Project:** Nazerke Moldakhan personal website  
**Repository:** `nazzekm/personal-website-tsis01`  
**Status:** Local first prototype. Deployment, test evidence, peer review, and final reflection are pending.

## 1. Requirements baseline and Agile plan

### Audience, goals, scope, and boundaries

- **Audience:** classmates, instructors, and people interested in Nazerke's studies and projects.
- **Visitor goals:** learn about her education, coursework, school projects, interests, future direction; switch language; open her GitHub profile.
- **Scope:** one responsive portfolio page in Kazakh, Russian, and English.
- **Constraints:** use only facts supplied by Nazerke and the TSIS presentation; use free hosting and an InfinityFree free subdomain; no paid hosting or domain; no login or backend is needed.
- **Exclusions:** student ID, phone number, home address, grades, private records, unverified claims, other people's personal details, and authentication.

### Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Home introduces Nazerke and includes a clear language selector. |
| FR-02 | Essential content is available in Kazakh, Russian, and English. |
| FR-03 | Visitors can navigate to About, Education, Projects, and Interests. |
| FR-04 | Education identifies KBTU and the Information Systems programme (АТжИМ in Kazakh), and Lyceum No. 39 named after S. A. Khodzhikov. |
| FR-05 | Coursework presents supplied subjects in all supported languages. |
| FR-06 | Projects describes 2023 and 2024 wind-turbine science projects and reported placements. |
| FR-07 | Page presents hobbies, barista work, future plans, and a suitable GitHub contact link. |
| FR-08 | Site includes a privacy note and excludes the student ID from public content. |
| FR-09 | Language selection updates page language, metadata, image alt text, and course names. |
| FR-10 | Mobile navigation can be opened and closed by keyboard and pointer. |
| FR-11 | Projects section describes current university exploration through electives, starting with IT audit and continuing with machine learning. |

### Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | Layout adapts to desktop and mobile widths. |
| NFR-02 | Use semantic HTML, visible keyboard focus, useful image alt text, and reduced-motion support. |
| NFR-03 | Do not collect visitor data; saved preference is limited to language choice. |
| NFR-04 | Do not expose personal identifiers, phone, address, grades, or private records. |
| NFR-05 | Keep implementation maintainable with plain HTML/CSS/JS and no package dependencies. |
| NFR-06 | Deployed site uses HTTPS and has no broken essential links or assets. |
| NFR-07 | Translations preserve meaning and are reviewed by the student. |
| NFR-08 | Page loads without third-party fonts or a JavaScript framework. |

### User stories and Given / When / Then criteria

| ID | Story and acceptance criteria |
|---|---|
| US-01 / AC-01 | As a visitor, I want to read the portfolio in my language. **Given** the home page is open, **when** I choose ҚАЗ, РУС, or ENG, **then** copy, courses, metadata, and alt text use that language. |
| US-02 / AC-02 | As a mobile visitor, I want to navigate sections. **Given** a narrow viewport, **when** I open the menu and choose a section, **then** the page reaches that section and the menu closes. |
| US-03 / AC-03 | As an instructor, I want to understand the student's education. **Given** I open Education, **when** I read it, **then** KBTU, the Information Systems programme, school, and coursework are visible. |
| US-04 / AC-04 | As a visitor, I want an accurate account of the science projects. **Given** I open Projects, **when** I read the card, **then** I see the wind-turbine topic, third place in 2023, and second place in 2024. |
| US-05 / AC-05 | As a visitor, I want to learn about interests and future direction. **Given** I open the relevant sections, **when** I read them, **then** music, series, history and English videos, Almaty walks, barista work, and the stated goal are described. |
| US-06 / AC-06 | As the site owner, I want a public portfolio that limits personal information. **Given** the site is ready to publish, **when** I inspect it, **then** ID, phone, address, grades, and private documents are absent and a privacy note is visible. |

### Prioritized backlog and iterations

| Priority | Work item | Iteration | State |
|---|---|---|---|
| P0 | Confirm scope, public/private facts, content | 1 | Drafted from student's details; final review pending |
| P0 | Build semantic responsive site | 1 | First local prototype prepared |
| P0 | Add three-language copy and selector | 1 | Drafted; student language review pending |
| P1 | Prepare sitemap, wireframes, UML/architecture source | 1 | Drafted in `design.md` |
| P1 | Traceability table and test plan | 2 | Drafted; execution pending |
| P1 | Peer test and defect fixes | 2 | Pending |
| P1 | Record teacher checkpoint feedback and resulting changes | 1–2 | Pending; no checkpoint feedback supplied |
| P0 | Deploy to InfinityFree HTTPS subdomain and test hosted site | 2 | Pending |
| P1 | Capture launch evidence and write final reflection | 2 | Pending until launch |

**Iteration 1 log:** requirements, content inventory, design source, and first local prototype prepared. No teacher feedback has been supplied, so no checkpoint changes are claimed.  
**Iteration 2 plan:** review public content and translations; execute checks; ask one other person to test; fix defects; deploy; capture evidence; write the final reflection.

## 2. Content, privacy, and ethics

### Content inventory

| Item | Languages | Source / owner | Public use |
|---|---|---|---|
| Name, program, university/school, interests, work, future goal | KK/RU/EN | Supplied by Nazerke; translations drafted for this project | Included in local draft; review before launch |
| Wind-turbine topic, 2023 third place, 2024 second place, Taraz participation | KK/RU/EN | Supplied by Nazerke | Included in draft; confirm exact wording |
| Coursework | KK/RU/EN | Chat list and supplied screenshot; screenshot itself is not published | Transcribed; check course spellings before submission |
| Grey-suit portrait | Language-neutral | Supplied and selected by Nazerke; she confirms it is permitted for use | Included in the About page |
| Red-suit event photo | Language-neutral | Supplied and selected by Nazerke; she confirms it is permitted for use | Included in the Projects page |
| GitHub profile link | Language-neutral | Handle supplied by Nazerke | Public professional link |
| Future education plan | KK/RU/EN | Student plans to pursue a master's degree and is considering the United States or Asia | Included as an aspiration, not a confirmed admission |
| University elective projects | KK/RU/EN | Supplied by Nazerke: first IT audit, current machine-learning project | Included as personal project exploration |
| Icons and visual motifs | Language-neutral | Text symbols and CSS shapes created in this project | Original project code |

### Privacy classification

| Detail | Class | Decision |
|---|---|---|
| Name, study area, school, selected photos, interests | Public by student choice | Included in local draft; review before launch |
| GitHub profile | Public | Included as contact route |
| Student ID | Private identifier | Excluded from site and repository documentation |
| Address, phone, grades, private records | Private / omitted | Not requested or published |
| Other people's identities or photos | Omitted | None added |

### Ethics and risks

- **Oversharing:** a public portfolio may connect a name with school information. The student ID and direct contact details are excluded; review name and photos before launch.
- **Copyright and ownership:** photos were supplied and selected by Nazerke, who confirms they are permitted for use. Photographer names were not supplied; no photo-credit sentence is shown on the site at her request. Do not add other third-party media without recording its source and permission/license.
- **False claims:** results, course names, and school history are based on student-provided details. Verify exact course spelling and results before submission; do not embellish Taraz participation.
- **Translation quality:** translations are drafted from the Russian description and should be reviewed by the student, especially Kazakh terminology and course names.
- **Account security:** no login, form, or secret is present. Never place GitHub or hosting passwords in the repository or demo file.
- **Contact:** GitHub profile link is used instead of a phone number or personal email.

## 3. Software design

See `design.md` for sitemap, low-fidelity wireframes, and editable Mermaid diagrams. The site is static: semantic HTML describes sections; CSS controls responsive presentation; JavaScript switches translations, page metadata, alt text, semester course cards, and mobile menu. The language preference is saved in localStorage; if storage is unavailable, the page defaults to Russian. No server-side storage or account is used.

### Design decisions and trade-offs

1. **Static one-page site:** simple hosting and no backend; trade-off is no dynamic project management or contact form.
2. **Language dictionary in one JS file:** easy to audit three versions together; trade-off is that all translations need coordinated updates.
3. **No external font service or framework:** fewer dependencies and third-party requests; trade-off is typography relies on system fonts.
4. **Collapsible mobile navigation:** saves space on small screens; trade-off is one extra tap to open sections.

### Implementation notes

- Semantic landmarks and headings, keyboard focus, skip link, reduced-motion CSS rule.
- Language switching updates `html[lang]`, title, description, alt text, navigation labels, and semester course cards.
- No form is included because no safe contact address was supplied; GitHub is the contact/professional link.
- Photo files were re-saved to remove embedded metadata before adding them.

### Diagrams

[[SITEMAP]]

[[USECASE]]

[[COMPONENTS]]

## 4. Testing, security, and quality

### Requirements traceability

| Criterion | Tests | Result |
|---|---|---|
| AC-01 | T01–T03 | Local browser language switching passed; student review of the translated wording pending |
| AC-02 | T04–T05 | Desktop navigation passed; mobile keyboard and pointer use partly checked; touch input remains untested |
| AC-03 | T06 | Local content checked against supplied information; student confirmation pending |
| AC-04 | T07 | Draft matches the supplied years, topic, and places; student confirmation pending |
| AC-05 | T08 | Copy is present in all three languages; full translation review pending |
| AC-06 | T09 | Local scan found no student ID, email, phone pattern, or course IDs; final student privacy review pending |
| NFR-01 | T10–T11 | No horizontal overflow at 320, 390, 1280, and 1440 px in local browser |
| NFR-02 | T12–T13 | Skip link, mobile-menu keyboard opening, and localized image alt text checked; broader keyboard review pending |
| NFR-03 | T14 | Not run |
| NFR-06 | T15–T16 | Local links and assets passed; HTTPS and hosted URL checks await deployment |
| NFR-07 | T08, T17 | Three-language display checked; student proofreading and peer review pending |

### Test cases (at least 12 must be executed for final submission)

| ID | Test | Expected result | Status / evidence |
|---|---|---|---|
| T01 | Load home in Russian | No missing content; Russian is default | Passed on a fresh local origin; Russian loaded by default. |
| T02 | Switch to Kazakh | Copy, metadata, courses, and alt text change | Passed on the final local version; language, term cards, title, and alt text updated. |
| T03 | Switch to English | Copy, metadata, courses, and alt text change | Passed on the final local version; language, term cards, title, and alt text updated. |
| T04 | Use desktop navigation links | Each reaches its section | Passed; desktop navigation reached the Education section. |
| T05 | Use mobile menu by keyboard and touch | State is announced; chosen section opens and menu closes | Partially passed at 390 px: keyboard Enter opened the menu and pointer selection of Projects navigated and closed it; touch-specific input was not tested. |
| T06 | Review education and coursework | Check semester grouping and course titles against supplied screenshots | Passed; four cards show 23 semester entries from the screenshots, including repeated courses; course codes are omitted at the student’s request. |
| T07 | Review project claims and images | Years, placements, and Taraz wording match student facts | Passed against supplied years, placements, wind-turbine topic, and Taraz participation; student proofreading remains useful. |
| T08 | Review interests and future plan in all languages | Meaning remains consistent | Passed display check in all three languages; student proofreading still pending. |
| T09 | Search page/repository for ID, address, phone, grades | None are present | Passed local scan: supplied ID, email, phone pattern, and course IDs absent from the rendered coursework; student privacy review remains pending. |
| T10 | View at desktop widths 1440 and 1280 px | No overlap or horizontal overflow | Passed at 1280 and 1440 px; document width matched viewport. |
| T11 | View at mobile widths 390 and 320 px | Text and controls fit; no horizontal overflow | Passed at 320 and 390 px; document width matched viewport. |
| T12 | Navigate with keyboard only | Focus is visible; skip link and controls work | Passed; Tab focuses the visible skip link; keyboard opens the mobile menu. |
| T13 | Inspect screen-reader labels and image alt text | Useful alt text uses selected language | Passed; both images expose localized alt text in the accessibility tree. |
| T14 | Disable browser storage | Language still switches and failure is graceful | Not run; browser storage was not disabled. |
| T15 | Check all links and local assets | Links resolve; images and styles load | Passed; internal anchors resolve and both local images load; external hosting checks remain pending. |
| T16 | Check deployed URL, HTTPS, languages, and mobile | Hosted release works as local version | Pending deployment. |
| T17 | Manual user test with one other person | Feedback, defects, and fixes recorded | Pending peer test. |

**Local verification environment:** ChatGPT in-app browser with a local static server, 2026-12-06. Final version checked at 320, 390, 1280, and 1440 CSS pixels. Thirteen local cases (T01–T04, T06–T13, and T15) passed; T05 was partially exercised (keyboard and pointer, not touch). T14 was not run; hosting and peer testing remain pending. Six prompt/response records are now in the AI evidence log; student/instructor review remains pending.

### Security and dependability

No authentication, form, server code, secret, or personal-data collection exists. Course labels are inserted with `textContent`. External GitHub links use `noopener noreferrer`. Before launch, verify HTTPS and hosted assets, keep a source backup, and never commit account passwords.

## 5. Deployment and launch evidence

Target: InfinityFree free subdomain over HTTPS, as required by the presentation. Account setup, subdomain choice, upload, and public URL checks have not been recorded.

| Evidence | Value |
|---|---|
| Public HTTPS URL | Pending |
| Final commit identifier | Pending |
| Launch date | Pending |
| Desktop/mobile/language screenshots | Pending |
| Hosting limitations | Pending |
| 400–600 word reflection | Pending until launch and test results are available |

### Remaining work before submission

- Have the student proofread the final name, translations, and project wording; she confirmed the supplied photographs may be used.
- Complete T14 if browser storage behavior must be demonstrated, and obtain a genuine peer test with recorded feedback.
- Push the reviewed release to GitHub and publish it on InfinityFree only after approving the public content; verify HTTPS and capture screenshots.
- Review the six actual prompt/response pairs now preserved in the AI evidence log; confirm they meet the instructor’s evidence format.
- Record the pushed commit ID and launch date, then write the required 400–600 word reflection from actual launch and test results.

### Reflection (complete after launch)

The assignment requires a 400–600 word reflection on changes from first prompt to launch, what was verified, remaining limitations, and the next improvement. Write it after deployment and actual tests. Do not submit a placeholder as a completed reflection.
