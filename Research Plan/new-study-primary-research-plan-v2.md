# New Study - Primary Research Plan (v2)

A two-group classroom study of the chatbot's default behaviour and student creativity, co-designed with a research fellow in AI ethics and philosophy of education.

**Note on scope.** Treated as a standalone study, not as an extension of Study 03. The overarching theme is the tension between the chatbot's default behaviour and student creativity. The theoretical framework is presented below as a set of options to choose from with the collaborator before the protocol is locked, rather than inherited from earlier work.

## 1. Choose the framing: four candidate themes

The theme is default vs. creativity. Below are four ways to frame it; each gives the study a different centre of gravity and a different natural journal home. Pick one as the lead frame; a second can be carried as a secondary lens.

| Theme | What it gives the study | Strengths / risks |
|---|---|---|
| **A. Computational creativity** | Frames the question through Boden's combinatorial / exploratory / transformational creativity distinction (and related work in computational creativity studies). The empirical question becomes: does AI use narrow students' creative process toward combinatorial moves and away from exploratory / transformational ones? | Strong empirical traction; well-established constructs; talks comfortably to AI in Education and Computational Creativity readers. Risk: the framework is internal to AI research and may feel under-theorised for philosophy-of-education readers. |
| **B. The AI-as-textbook (hidden curriculum) frame** | Frames the chatbot as a normative cultural artefact in the classroom, comparable to a textbook or a canon. Draws on curriculum studies and the hidden-curriculum tradition (Apple, Eisner, Giroux). The empirical question becomes: what does the AI 'teach' about good writing while purporting only to help, and what is the cost in student creativity? | Naturally bridges empirical and normative work; the collaborator's philosophy-of-education background fits squarely. Risk: needs a careful definition of 'textbook' - the analogy carries a lot of weight. |
| **C. Voice, authorship and originality (writing-studies frame)** | Frames the question through composition and rhetoric debates about voice and originality (Bakhtin's dialogism, Ivanic on writer identity, Elbow on voice). The empirical question becomes: what happens to recognisable student voice and to originality of choice when AI is in the loop versus when it is not? | Discipline-internal to writing pedagogy; the constructs (voice, originality) are widely understood. Risk: 'voice' is contested and hard to operationalise without a clear coding scheme. |
| **D. Divergent vs. convergent thinking (cognitive-creativity frame)** | Frames the question through Guilford's and Torrance's classic distinction. The empirical question becomes: does AI use shift the creative process from divergent (idea generation, fluency, flexibility, originality) to convergent (idea selection, evaluation, refinement)? | Most empirically tractable; instruments exist (Torrance-style tasks, AUT). Risk: the cognitive-creativity tradition is criticised as overly individualist and decontextualised, and the collaborator may want a more situated frame. |

**Recommendation:** I would suggest B (AI-as-textbook) as lead frame with A (computational creativity) carried as a secondary lens. B gives the philosophy-of-education collaborator a load-bearing role; A keeps the empirical constructs sharp. But the choice is yours and the collaborator's.

## 2. Research questions (re-statable once a theme is chosen)

Stated theme-neutrally for now; once the theme in Section 1 is chosen the wording will tighten around its native vocabulary.

**RQ1.** In a comparable writing task, how does the deposited text of an AI-using class differ from that of a non-AI-using class - along dimensions of lexical range, figurative range, register, topical specificity, and formal variation?

**RQ2.** How do students in the two conditions describe their own creative process and their sense of authorship over the final text?

**RQ3.** What does the comparison imply for the chosen theoretical frame, and what does that frame in turn imply for what AI-aware writing instruction ought to do?

## 3. Design: two-group quasi-experiment

- Two intact classes - same course, same instructor where possible, same task sequence, same assessment rubric. One class uses a chatbot as part of the writing process; the other does not.
- Quasi-experimental (intact classes), not randomised. Use a baseline writing sample on day one to estimate pre-existing differences in writing ability between the two classes; report this transparently.
- Instructor blinding is impossible (the teacher knows which class uses AI). Mitigate by scripted lesson plans, the same task prompts, and the same assessment rubric for both classes, with deposited texts blinded for the assessment coding pass.

### 3.1 Classroom size

**Recommended target:** two classes of approximately 25 students each (50 total, ~25 per condition). This is the smallest size that supports a credible group comparison on the quantitative measures and is realistic to recruit through one instructor partner per institution.

If a second site is available, two classes of 30 each (60 total) would be preferable and would allow basic subgroup analysis (e.g., by L1 background).

Below 20 per condition the quantitative comparison becomes underpowered for anything beyond descriptive statistics; above 35 per condition the qualitative depth (Section 3.2) becomes logistically hard to sustain.

### 3.2 Qualitative data: how much, and from whom

**All students (n ~ 50):** structured pre- and post-intervention written reflection (about 300-500 words each), every deposited writing artefact (4 tasks x 50 students = 200 artefacts), and - for the AI class only - every chatbot turn log.

**Focal subsample (n ~ 8 per class, 16 total):** purposively sampled to span perceived ability and AI familiarity. For each focal student: one 30-minute think-aloud during a writing task (mid-intervention), one 45-minute semi-structured interview (end of intervention), and one short follow-up interview four to six weeks after the intervention ends (to ask what, if anything, transferred).

**Instructor data:** a weekly 15-minute structured journal entry from the teacher in each class, and one end-of-study interview.

**Rationale:** this gives breadth across the full cohort (group-comparison RQ1) plus depth on a focal subsample sufficient to triangulate the chatbot-and-creativity claims (RQ2/RQ3) without drowning the team in unmanageable transcript volumes. 16 in-depth participants is at the upper end of the standard qualitative range (Guest et al. report saturation typically around 12); the design accepts that ceiling deliberately.

### 3.3 Duration

**Recommended target:** eight weeks, structured as four writing tasks of roughly two weeks each.

Reasoning:

- **One month (four weeks):** too short to see anything beyond a novelty / first-encounter effect. Most participants in pilot work need two to three sessions with the chatbot before their use stabilises; a one-month study would measure adjustment more than creativity.
- **Two months (eight weeks):** long enough for use to stabilise, for at least one intermediate reflection point to feed back into the next task, and for the post-intervention follow-up interview to land before the term ends. Fits one university writing module cleanly.
- **Three months (twelve weeks):** preferable on paper, but attrition risk rises sharply, the instructor's scripted-lesson commitment becomes harder to honour across more than eight weeks, and the qualitative-data load (think-alouds + interviews) becomes punishing for a two-researcher team.

**Concrete sketch:** Weeks 1-2 baseline + Task 1; Weeks 3-4 Task 2 (chatbot introduced for AI class, equivalent non-AI scaffold for comparison class); Weeks 5-6 Task 3 with mid-intervention think-alouds; Weeks 7-8 Task 4 + end interviews. Follow-up interview at Week 12-14.

## 4. Analytical strategy (sketch)

- Group comparison on deposited artefacts: blinded coding for lexical range, figurative range, register markers, topical specificity, formal variation; pre-task baseline used as a covariate to address class-level differences. Inter-rater reliability target kappa >= 0.80 on a 20% subsample.
- Within-class analysis (AI class only): turn-by-turn behavioural coding of student responses to the chatbot - acceptance, modification, refusal, no-take.
- Qualitative analysis on the focal subsample: thematic analysis of think-alouds, interviews, and reflections, with the theme chosen in Section 1 as the lens.
- Triangulation: each main claim must be supported by at least two of the three data strands (artefact comparison, behavioural coding, qualitative subsample).

## 5. Where the collaborator's contribution sits

Three concrete co-authored deliverables, the same as v1 of this plan:

- Co-author the conceptual / framework section of the empirical paper, and lead-author the conceptual paper that follows from the same data.
- Co-design the chosen-theme-specific lens for the qualitative analysis (Section 4) and the focal-subsample interview protocol.
- Co-design the assessment rubric used for the blinded artefact coding - in particular, the operational definition of 'creativity' to be used in this study. This definition must follow from the theme chosen in Section 1.

## 6. Ethics, instruments, timeline

- **Ethics:** amendment to HKBU REC 24-25/0163 if same site, otherwise new application. Explicit consent for: think-aloud audio, interview audio, deposited writing, and chatbot transcripts. Comparison-class students must be offered an equivalent post-study session with the chatbot if they wish, on equity grounds.
- **Instruments:** baseline writing prompt; four task prompts; blinded assessment rubric; behavioural coding rulebook (AI class); think-aloud protocol; interview guides (mid-study, end-study, follow-up); instructor weekly journal template.
- **Timeline:** theme + framework locked in Month 1; instruments piloted Month 2; REC approval Month 3; field season eight weeks; coding through following two months; first paper draft by end of the following calendar year.

## 7. Decisions to make together before the protocol is locked

- Theme (Section 1). Which of A/B/C/D as lead frame? Which, if any, as secondary lens?
- Sites. One institution (50 students) or two (60)? L1 background - matched or deliberately varied?
- Focal subsample size. 16 (recommended) or push to 20-24 if the collaborator wants richer qualitative depth?
- Duration. Eight weeks (recommended), or are we willing to risk twelve for stronger transfer evidence?
- Definition of creativity. To be drafted jointly once the theme is chosen; lead-paper and rubric depend on it.
- Lead-paper pair. Which two journals are the day-one targets? My current suggestion: the empirical paper goes to the journal native to the theme (IJAIED for A or D, Ethics and Education for B, written-pedagogy outlet for C), and the conceptual paper goes to Philosophy of Technology or AI & Ethics.
- Authorship order, division of labour, data stewardship.

## Next step

Circulate this v2 to the collaborator; use the first meeting to settle Section 7 (theme, sites, focal-subsample size, duration, definition of creativity); then convert Sections 2-6 into a full protocol for REC submission.
