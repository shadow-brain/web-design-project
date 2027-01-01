# Axisoma — Project Brief

| Project information | Details |
| --- | --- |
| Project name | Axisoma (working name) |
| Project type | Educational and interactive calisthenics website |
| Course | Web Design |
| Programme | Economics and IT Applications |
| Institution | University of Szczecin |
| Document date | 1 January 2027 |
| Status | Initial planning |

## 1. Project overview

Axisoma is a web platform designed to help people learn and progress in calisthenics. The idea is to bring exercise information, skill progression pathways and practical training tools together in one accessible website. Rather than presenting exercises as an unstructured list, Axisoma will help users understand how individual movements relate to their goals and record their development over time.

The initial version is an academic, non-commercial project. Its primary purpose is to demonstrate the full web design and development process while creating a useful product for people interested in bodyweight training.

## 2. Problem and opportunity

People starting calisthenics may not know which exercises to learn first, how to approach a new skill or how to measure improvement. More experienced practitioners may want a clear way to organise their next progression and track milestones. Information and tools are often spread across different websites, videos and apps.

Axisoma will address this opportunity by combining clear exercise information, visual progression paths and simple interactive tools. This problem statement is a starting hypothesis; competitor research and user feedback will be used to refine it.

## 3. Mission and objectives

**Mission:** Make calisthenics progression accessible, structured and measurable for people at every experience level.

**Main objective:** Create a responsive, user-friendly website that helps users understand and manage their calisthenics development.

Supporting objectives:

- Present exercise and skill information in a clear, organised format.
- Help users explore progression pathways based on their individual experience and goals.
- Provide useful calculators and interactive training utilities.
- Encourage users to track their achievements and progress at their own pace.
- Deliver a consistent visual identity and intuitive navigation across devices.
- Demonstrate semantic HTML, CSS, JavaScript, responsive design, accessibility, SEO and performance optimisation.
- Document design decisions, development, AI assistance, feedback, testing and improvements throughout the project.

## 4. Target audience

The website is intended for people interested in calisthenics, regardless of their experience level.

| User group | Needs |
| --- | --- |
| Beginners | Understand foundational exercises, terminology and accessible starting points. |
| Intermediate practitioners | Explore skill prerequisites, more challenging exercise variations and personal milestones. |
| Advanced practitioners | Review advanced skill progressions, training metrics and progress records. |

Users may train at home, outdoors or in a gym, with different levels of equipment and available time. The interface should be welcoming, readable and suitable for different levels of digital experience. The audience assumptions will be tested during research and usability feedback.

## 5. Brand concept and storytelling

**Name:** Axisoma (working name)

Axisoma is a coined name inspired by *axis* (a pivot or central line) and *sōma* (σῶμα, the Greek word for body). It expresses the idea of the body's axis and connects with balance, control, strength and movement. It is not presented as an established Greek word or literal Greek translation.

**Core message:** Progress is built through consistent effort, control and continuous learning.

**Brand values:** Progression, accessibility, discipline, clarity and body control.

**Tone of voice:** Motivating but realistic, educational, direct and inclusive. Content should avoid unrealistic promises or shaming users for their experience level.

**Visual direction:** To be developed through research and prototyping. The initial proposed approach is an athletic, modern identity combining strong typography, movement-oriented imagery and clear data-oriented interfaces. Logo, colours, typography and visual guidelines are not yet finalised.

### Preliminary name availability check — 1 January 2027

- An exact-name public web search did not surface a clearly identified calisthenics platform using Axisoma. This is not a comprehensive search.
- A public domain listing dated 21 December 2026 includes `axisoma.com`; its current registry status and ownership could not be verified directly. Do not assume the domain is available.
- An older bibliographic source also mentions the name “Axisoma Print” in a different industry. Its current status is unknown.
- Trademark availability is unconfirmed. Search exact and similar names (for example, AXISOMA and AXIOMA) in [TMview / EUIPO](https://www.euipo.europa.eu/en/trade-marks/before-applying/availability) and the [WIPO Global Brand Database](https://www.wipo.int/en/web/global-brand-database/index), especially for relevant fitness, training and software services.
- Check domain status using [ICANN Lookup](https://lookup.icann.org/) and verify social handles before a public brand launch.

The working name can be revisited before publication if the checks reveal a conflict. The preliminary search does not establish a right to use or register the name.

Research references:
- [Axis — Etymology](https://www.etymonline.com/word/axis)
- [Sōma — Etygram](https://appsweb-cepam.unice.fr/etygram/node/87)
- [Domain listing dated 21 December 2026](https://com.all-url.info/3/13/)
- [Bibliographic reference to Axisoma Print](https://cicde.md/wp-content/uploads/2023/03/studiu-educatie-electorala_ro_3942534.pdf)

## 6. Proposed website structure

| Page or section | Purpose | Scope |
| --- | --- | --- |
| Home / Landing page | Introduce the platform, explain its value and guide users to key features. | Required |
| About Us | Explain the mission, purpose and academic project context. | Required |
| Impressum | Provide applicable publisher and contact information, reviewed before publication. | Required |
| Privacy Policy | Explain actual data processing and local browser storage, if used. | Required |
| Skill progressions | Explore step-by-step paths for selected calisthenics skills. | Proposed core |
| Exercise library | Browse exercises by level, movement and equipment. | Proposed core |
| Training tools | Access calculators and workout utilities. | Proposed core |
| My Progress | Track completed milestones locally on the device. | Proposed extension |

Additional pages can be implemented as separate pages or sections depending on the final sitemap and wireframes. The four required pages already have placeholder files in the repository.

## 7. Functional scope and priorities

| Priority | Feature | Proposed functionality |
| --- | --- | --- |
| Must have | Navigation and required pages | Clear navigation, responsive layouts and working links. |
| High | Progression roadmaps | Present selected skills such as pull-up, muscle-up, handstand and front lever as organised pathways with milestones. |
| High | Exercise library | Display exercise descriptions, difficulty levels, equipment and filter controls. |
| High | Training calculators | Calculate total repetitions, sets or hold time from user input, with validation and clear results. |
| High | Workout timer | Provide start, pause and reset controls for workout or rest intervals. |
| Medium | Progress tracking | Store selected achievements locally in the browser using localStorage, with a way to remove saved data. |
| Optional | Workout builder, logs and charts | Develop these only if time permits after core functionality is complete. |

The exact number of exercises, progression paths and calculators will be defined during content planning and design. Exercise information and progression criteria should be checked against credible sources before they are presented to users. Progressions are educational guidance rather than guaranteed readiness assessments or individualised training prescriptions.

## 8. Technical and quality requirements

- **Development:** Semantic HTML5, CSS and vanilla JavaScript; no backend, accounts or payment system planned for the first version.
- **Responsive design:** Layouts usable on desktop, tablet and mobile devices.
- **Accessibility:** Aim for WCAG 2.2 AA principles, including clear text contrast, keyboard navigation, visible focus, meaningful alternative text, form labels and readable content. This is a target, not a claim of compliance.
- **SEO:** Unique page titles and descriptions, logical heading hierarchy and meaningful page content.
- **Performance:** Optimised images, lightweight scripts and styles; use Lighthouse to record initial and final results.
- **Privacy:** Minimise data collection; avoid unnecessary tracking. Document any local storage and data handling accurately.
- **Hosting:** Planned public deployment through GitHub Pages after implementation.

## 9. Development and testing process

1. **Research and discovery:** Confirm name availability, analyse competitors, define audience and validate requirements.
2. **Branding and UI/UX:** Develop logo, colour palette, typography, sitemap, user flows, wireframes and responsive prototype.
3. **Development:** Implement page structure, styles, responsive layouts and JavaScript features; commit incremental changes to GitHub.
4. **Optimisation:** Check semantic structure, keyboard accessibility, contrast, metadata, assets and Lighthouse results.
5. **Testing and feedback:** Perform functional, responsive and cross-browser tests using at least three browsers and two operating systems (for example, Chrome, Firefox and Edge on Windows plus a second accessible operating system). Record actual browser versions, operating systems, devices, dates and results, including unsuccessful tests.
6. **Improvements and delivery:** Create bug and feedback tickets, implement and retest fixes, publish the website and prepare the final report.

No testing or performance scores have been recorded at this stage.

## 10. Success criteria and deliverables

The project will be considered complete when:

- The four required pages are implemented, linked and responsive.
- The selected core JavaScript features work with valid inputs, handle invalid inputs and are usable by keyboard.
- The visual identity is consistent and the content communicates a clear purpose.
- Accessibility, SEO and performance have been reviewed, with evidence of improvements where needed.
- Tests cover at least three browsers and two operating systems, with dates, results and screenshots recorded.
- Received feedback, identified bugs and implemented improvements are traceable in GitHub Issues and project logs.
- AI usage is recorded transparently, including tasks, outputs, checks and human decisions.
- The repository contains source code and supporting documentation; the final project report includes screenshots, results, design rationale, technologies, links to the website and source code, and conclusions.

## 11. Constraints and assumptions

- The project is designed for the scope of a university Web Design course.
- The initial website will be static and use client-side functionality.
- No commercial activity, personal account system or paid services are planned.
- Final branding, feature priorities, testing environments and content sources are subject to review.
- Timelines and final implementation choices will be determined during project planning.

## 12. Documentation and AI usage

The README, requirements, brand guidelines, design decisions, testing log, feedback log, screenshots and changelog will provide evidence for the final report. GitHub Issues will be used to document bugs and feedback.

ChatGPT helped draft this initial brief, structure the feature proposal and perform a preliminary public-web name check on 1 January 2027. The project author will review the proposed scope and verify research, content and relevant decisions. Further AI use will be documented in [ai-usage.md](ai-usage.md).
