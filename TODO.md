# TODO

- [ ] Consider adding discussion board items (for example, threaded responses to the readings) as graded participation.  Supporting them means updating the course tooling and its associated skills (`ursinus_canvas.py`, `ursinus_canvas_inline_changes.py`, `ursinus_canvas_update_schedule_inplace.py`, `canvas_sync_rubrics.py`, and the Ursinus Canvas deploy and course-generation skills) so that discussion topics can be created automatically from the syllabus, filed in the day's module, and graded against a rubric.

- [ ] Simplify the language across the course so each page is concise and easy to scan:
  - **Syllabus table:** shorten the wording in the schedule table (titles, reading entries, and deliverable descriptions) to the minimum a student needs; move any longer explanation to the linked page instead of the table.
  - **Assignments:** tighten the assignment pages' wording. Where an assignment has multiple parts or multiple options (for example, a choice of tracks, topics, or deliverables), give each part or option its own page and link to it from the parent assignment page, so no single page has to carry all of them.
  - **Lecture decks:** simplify the language in the LiaScript decks (shorter sentences, fewer asides per slide), and split any deck that covers several distinct topics into focused decks that the syllabus links to individually.
  - When splitting pages, keep the syllabus `dlink` / `rlink` entries, the Canvas deploy (`ursinus_canvas.py` and the inline-change script), and the rubric `rubricpath` references pointing at the right pages, and update the Canvas shell with a dry-run-first inline change if titles or links move.

- [ ] Instructional design pass on the notes and LiaScript templating: shift detailed explanations from the notes into fully worked tutorials, keep the notes concise for live in-class use, and link each tutorial from its notes page (and possibly from the syllabus); structure the notes for learning (objectives up front, short checks for understanding, consistent layout); incorporate Universal Design for Learning (UDL) principles (multiple means of engagement, representation, and action and expression); meet WCAG accessibility guidelines and check each page with the WebAIM WAVE evaluation tool; and improve the LiaScript templates (shared macros and reusable components, consistent deck structure) so new and existing decks stay consistent. (added 2026-10-29)
  - From the session "Access by Design: AI Strategies for Inclusive Course Design in Higher Education" by Loffert and Xie (2026 AAC&U Conference on AI and Higher Education), slide "AI-powered content organization": use AI to organize content clearly, logically, and in multiple formats, with a consistent, predictable layout for course materials and assignment deadlines. Starter prompt: "I am [role] teaching a [specific course, size, level, meeting lengths/times per week] and need help designing a consistent, predictable layout for my course materials and deadlines, with a focus on accessibility and Universal Design for Learning (UDL) principles. Please create a template that I can use for each week of the course. This template should include sections for the following: weekly overview, learning objectives, readings, assignments, etc."
  - From the session "Access by Design: AI Strategies for Inclusive Course Design in Higher Education" by Loffert and Xie (2026 AAC&U Conference on AI and Higher Education), slide "AI-powered scaffolding": use AI to provide clear, step-by-step instructions for existing assignments or projects. Starter prompt: "[copy and paste or attach existing assignment] Rewrite this assignment into a clear, student-facing brief that supports Universal Design for Learning (UDL). Focus on clarity, accessibility, and step-by-step guidance. Use plain, direct language that anticipates confusion and avoids jargon."
  - Consider an autoresearch loop: an agent that audits each notes page, tutorial, and LiaScript deck against WCAG (checked with WAVE) and the UDL principles, applies fixes, re-evaluates, and iterates until the pages pass. (added 2026-10-29)

- [ ] Consider proficiency-based grading standards (for example, standards- or specifications-based grading) that reward on-time submissions and consistent, sustained effort across the term. (added 2026-10-29)

- [ ] Add an ungraded interview with each student (a short one-on-one conversation about their work and progress).

- [ ] Add a grading component tied to on-time submissions.

- [ ] Have students submit any warmup survey in Canvas.
- [ ] Include an updated syllabus quiz based on the current syllabus.
- [ ] Expire assignments automatically when the late penalty would bring the score to zero or on the last class day, whichever comes first: update the code/ scripts (Canvas deploy, syllabus tooling) and the course skills that set due and lock dates, and install the updated skills wherever they are used.
- [ ] Consider making the number of on-time submissions and attendance graded Gradebook elements (for example, Canvas assignment groups or columns that count toward the final grade), and update the syllabus grading section and the code/ scripts that build the Gradebook to match.

- [ ] Use ungrading, and have assignments expire early, with a limited-use alternative: an oral defense in place of an expired assignment. (added 2026-11-29)
- [ ] Use ungrading. (added 2026-11-29)
- [ ] Have teams establish themselves up front, and write a script that forms those groups. (added 2026-11-29)
- [ ] Refine the writing prompts, course schedule, and essay prompts together. Make each prompt clear about what students should read, write, and submit; sequence the writing workshops and drafts so each step prepares students for the next. (added 2026-12-02)
- [ ] Align writing prompts with planned class discussions. Ask students to bring a claim, a passage that supports it, and a question or counterargument they want the class to debate. (added 2026-12-02)
- [ ] Canvas availability windows (Ursinus Boilerplate Code's Canvas deploy and any other assignment-creating scripts): unlock each assignment on its syllabus hand-out date instead of the term start, and lock it N days after its due date, where N = ceil(100 / late penalty percent per day) from the syllabus (10% per day gives 10 days). Inline updates and syncs move unlock_at and lock_at whenever the hand-out or due date changes.
- [ ] Use my LiaScript renderer (http://www.billmongan.com/LiaScript/, the BillJr99/LiaScript fork) instead of the stock https://liascript.github.io/course/ renderer for every deck link. (added 2026-12-07)

- [ ] Consolidate the syllabus policies on attendance, late assignments, and generative AI. Revise them so students can more easily follow them, including by scheduling when assignments open and close. Update Ursinus Canvas and the related scripts to match.

- [ ] Assignments: add a first-draft due date before each final due date. Grade the first draft all-or-nothing on submission, with heavy written feedback. Grade the final draft partly on how well the student incorporated that feedback and reflected on it, including a short reflection on the changes.
- [ ] Separate the first-draft rubric from the final-draft rubric. (added 2026-12-15)
- [ ] Essay rubrics: check formatting, including double spacing. Leave the Writing Fellow and revision criteria out of the rough-draft rubric. Give both rubrics a paragraph criterion: each body paragraph develops the writer's own idea in support of the thesis and uses the texts as evidence. Pre-emerging is a "book report" paragraph organized around summarizing a text; Proficient synthesizes several texts in one paragraph to develop the writer's idea. (added 2026-12-15)
