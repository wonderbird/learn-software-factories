# Entry Media for Building a Software Factory

Three media to start learning how to build an own software factory that runs
partly without human intervention. They suit a learner who learns best when a
source shows and explains a working mechanism first, and who moves to the
abstract model only after that first hurdle.

**Research date:** 2026-12-12. Prices, cohort dates, ratings, star counts and
availability are as of that date and go stale.

## Selection Criteria

From the learner's answers:

- **Mechanism first:** a source shows a working factory end to end and
  explains it. Abstraction comes after the first hurdle, not before.
- **Tool stack:** no preference.
- **Time and money:** no limit.
- **Format:** any mix of text, video and course.
- **Authors:** recognised practitioners in the field. Every URL below returned
  HTTP 200 or its content was fetched.

## Recommended Three, in Reading Order

### 1. Addy Osmani: `addyosmani/factory`

- **Format:** GitHub repository with documentation: `README.md`,
  `ARCHITECTURE.md`, `GETTING_STARTED.md`, `QUICKSTART.md`, `LIMITS.md`,
  `ADVICE.md`.
- **URL:** <https://github.com/addyosmani/factory>
- **Cost:** free, MIT licence.
- **Why first:** a small, complete reference factory. Its README maps every
  factory concept to a concrete mechanism: a human-owned charter, `factory:*`
  issue labels as the work queue, a structured handoff comment, `gates.sh`, a
  fresh verifier and a human merge. It then walks one issue through the whole
  line. You see the working mechanism in one sitting and can run it on a
  throwaway repository.
- **How to use:** read `README.md`, `ARCHITECTURE.md` and `LIMITS.md`, install
  it into a scratch repository and push one issue through to a draft PR.
- **Caveat:** it runs on stock Claude Code with a thin Codex adapter. The last
  push was on 2026-08-21.

### 2. Matt Wynne and Others: Build a Software Factory

- **Authors:** Matt Wynne (Cucumber co-founder, creator of Example Mapping),
  Aldric Giacomoni, David Laing, Jeremy Lightsmith.
- **Format:** Maven course with 7 lessons and 4 projects. The cohort runs from
  12 January to 5 February 2027 with 3 h per week of live sessions, 2 to 6 h
  per week of practice and 2 h per week of office hours. Recordings are
  available. A self-paced version is in beta.
- **URL:** <https://maven.com/lean-software-production/hands-off-agentic-coding>
- **Free entry:** the 45-minute recording _What is a Software Factory?_ with
  a live factory demo:
  <https://maven.com/p/70dd09/what-is-a-software-factory>
- **Cost:** 2,450 USD for the cohort. The page also shows 995 USD, probably
  the discounted self-paced beta.
- **Rating:** 4.5 of 5 from 14 ratings on Maven.
- **Why second:** teachers take you over the first hurdle while you build your
  own factory on your own work. The course covers shaping work the factory can
  finish, keeping doing and checking apart, views that show a run without
  reading the code, a foreman agent, and simplifying a factory that stops
  converging. It builds on BDD and craft practice, which the learner already
  uses.

### 3. Addy Osmani: Agentic Engineering

- **Format:** O'Reilly book, 350 pages, about 8 h 42 min reading time. The
  whole manuscript is in Early Release; the final edition follows in 2027.
- **URL:** <https://www.oreilly.com/library/view/agentic-engineering/0642572392291/>
- **Cost:** O'Reilly membership; a free trial is available.
- **Why third:** after you have run and built a factory, the book gives the
  systematic model on a higher level. "Autonomy follows verification" and the
  delegation model of depth against stakes tell you which parts of the factory
  may go dark. Part IV covers the software factory, including one run through
  a reference factory, loop engineering, quality gates and review. The author
  is the same as in item 1, so the vocabulary carries over.
- **Focus:** chapter 2 (the two-axis map) and Part IV, chapters 10 to 13.

## Long List

| # | Medium | Author | Format | URL | Standing |
| - | ------ | ------ | ------ | --- | -------- |
| 1 | Factory: a reference software factory | Addy Osmani | Repository | <https://github.com/addyosmani/factory> | 448 GitHub stars |
| 2 | Build a Software Factory | Matt Wynne, Aldric Giacomoni, David Laing, Jeremy Lightsmith | Course | <https://maven.com/lean-software-production/hands-off-agentic-coding> | 4.5 of 5 from 14 ratings |
| 3 | Agentic Engineering | Addy Osmani | Book, Early Release | <https://www.oreilly.com/library/view/agentic-engineering/0642572392291/> | O'Reilly; whole manuscript released early |
| 4 | Software Factories for Real Engineers | Matt Pocock | 2-week cohort, started 2026-11-09 | <https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m> | Author states 13,500+ engineers trained |
| 5 | Harness engineering for coding agent users | Birgitta Böckeler | Article, 2026-04-02 | <https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html> | martinfowler.com; Thoughtworks Technology Podcast episode |
| 6 | Building your own software factory | Eric Zakariasson (Cursor) | Talk, 1 h 24 min | <https://www.youtube.com/watch?v=rnDm57Py54A> | AI Engineer Europe 2026 |
| 7 | Software Factories And The Agentic Moment | Justin McCarthy (StrongDM) | Website, 2026-02-06 | <https://factory.strongdm.ai/> | Origin of holdout scenarios; widely discussed |
| 8 | Harness engineering: leveraging Codex in an agent-first world | Ryan Lopopolo (OpenAI) | Article, 2026-02-11, and talk | <https://openai.com/index/harness-engineering/>, <https://www.youtube.com/watch?v=am_oeAoUhew> | OpenAI engineering; AI Engineer talk |
| 9 | Why Software Factories Fail | Dex Horthy (HumanLayer) | Essay and talk | <https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md>, <https://www.youtube.com/watch?v=Ib5GBkD555M> | AI Engineer World's Fair 2026 |
| 10 | Building a C compiler with a team of parallel Claudes | Nicholas Carlini (Anthropic) | Article, 2026-02 | <https://www.anthropic.com/engineering/building-c-compiler> | Anthropic engineering; wide press coverage |

Why items 4 to 10 are not in the top three:

- **4:** the current cohort is already running; no next date and no rating
  found.
- **5:** a strong mental model of guides and sensors, but no runnable
  mechanism. Good reading after item 3.
- **6:** a practice report tied to Cursor's cloud agents, not a build-along.
- **7, 8, 10:** case reports of large factories. They describe the mechanism
  but do not teach you to build one.
- **9:** the counter-position on dark factories. Read it before you let any
  part of the factory go dark.

## Excluded Candidates

- **masterclaude.dev, _Software Factories with Claude Code_:** a syllabus that
  matches this repository's plan closely, but its author is not identifiable.
- **LaunchDarkly, _Build a software factory small enough to understand_**
  (Alexis Roberson, repository `launchdarkly-labs/small-factory`): a good free
  build-along, but the author is not an established expert in the field. It
  is worth doing as an optional exercise:
  <https://launchdarkly.com/blog/build-a-software-factory-small-enough-to-understand/>
- **Alex Merced and Benedikt Stemmildt, _Building the Agentic Software
  Factory_** (Packt, October 2026): no ratings found, and the authors are not
  established in this field.
- **Steve Yegge, _Gas Town_ series:** the author warns against serious use.
- **Kief Morris, _Humans and Agents in Software Engineering Loops_:** concept
  only, no mechanism.
- **Dan Shapiro, _The Five Levels_:** already known to the learner.

## Experts Consulted

Dan Shapiro, Justin McCarthy, Simon Willison, Addy Osmani, Dex Horthy, Steve
Yegge, Geoffrey Huntley, Birgitta Böckeler, Kief Morris, Ryan Lopopolo,
Nicholas Carlini, Matt Wynne, Matt Pocock, Eric Zakariasson.
