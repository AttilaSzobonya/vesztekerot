# Vesztek erőt website development instructions

## Project purpose

Develop a modern, polished public website for the Vesztek erőt evangelisation event in Budapest, 22–24 April 2027. The audience includes Christians, people who do not identify as Christians, and people who are curious about faith. Make registration the primary conversion goal while keeping all event claims grounded in the source material.

## Workflow

Work in these stages and keep changes reviewable:

1. **Discovery and traceability.** Read `SOURCE_MATERIAL.md`, inspect the current Hugo configuration, content, assets, and Redlab templates. Record which source passages support each public-facing fact. Identify contradictions and missing details before relying on them. Preserve the source file.
2. **Content architecture.** Plan the homepage and supporting pages around visitor questions: what the event is, who is welcome, what happens on each day, where it takes place, how registration works, and practical arrangements. Make the Saturday gathering legible and inviting to someone unfamiliar with church language. Keep detailed FAQs findable without making the homepage a wall of text.
3. **Creative direction.** Set a coherent visual direction suited to a hopeful, contemporary Budapest gathering. Use supplied, approved event identity and photography where available. Do not present generic theme-demo imagery, logos, testimonials, partner marks, or speaker photos as event assets. Keep typography, contrast, spacing, and mobile layouts deliberate.
4. **Hugo implementation.** Build with the existing Hugo and Redlab setup. Prefer project-level overrides and assets over editing vendored theme files. Remove or replace irrelevant demo content and navigation from the public experience. Keep navigation, registration calls to action, metadata, and language behavior consistent.
5. **Rendered-site QA.** Build and inspect the rendered site at desktop and mobile widths. Check navigation and all links, registration status and destinations, dates and locations, FAQ readability, accessibility basics, image loading, and console/build errors. Fix issues found and summarize what was checked.

## Source of truth and factual accuracy

`SOURCE_MATERIAL.md` is the primary source for event facts. Do not invent dates, times, prices, registration URLs, contact details, venue directions, transport or parking details, program items, accessibility provisions, livestream plans, speaker biography, or promises of healing or other outcomes. Where the source says information will follow, say it is forthcoming or omit the detail. Do not turn hopes, prayers, or expectations into guarantees. Attribute beliefs and theological claims clearly to the organizers or event.

Current supported facts include:

- The event is titled “Vesztek erőt” and is planned for Budapest, 22–24 April 2027.
- 22 April (Thursday) and 23 April (Friday) are leader, pastor, and ministry gatherings at BOK Sportcentrum, C terem. Planned hours are Thursday 10:00–19:00 and Friday 09:00–19:00; detailed program and arrival details remain forthcoming.
- 24 April (Saturday) is a public gathering at BOK Sportcentrum, A csarnok. The source welcomes all interested people, regardless of denomination, and encourages inviting people who do not know Jesus or are seeking God.
- Advance registration is required for all three days, but registration is not yet open and no registration destination, prices, or final attendance options are supplied. Use an honest “Registration opening soon” state until an official destination is provided. Never fabricate a form, URL, urgency, or scarcity claim.
- The source says the venue has finite capacity, seating is first-come, and floor and seating tickets have different registration fees; do not imply a particular price or availability.
- The source says child care is available for ages 3–12 and that need should be indicated during registration; attendance itself has no age limit.
- The source says Hungarian interpretation, food and refreshments, bring-in food and drink, and venue accessibility are available; interpretation details are still to be confirmed.
- Parking, public transport, door opening, personal prayer availability, livestream, replay, and full speaker biography are not finalized or supplied.

When an essential fact is absent, keep a visible content note in the implementation plan or ask the user for the official information. Do not silently fill gaps with plausible guesses.

## Audience and voice

Write primarily in Hungarian unless the user asks for another language. Use clear, warm, direct language. Explain church-specific terms when they are needed. Welcome non-Christians without assuming prior belief or pressuring them. Preserve the Christian and evangelistic purpose of the gathering without sensational promises, insider-only shorthand, or claims that attendance guarantees a spiritual, medical, or personal result. Keep dates, venue names, capitalization, and terminology consistent.

## Design and implementation guidance

- Make the date, Budapest location, open Saturday invitation, and registration status easy to understand at first glance.
- Give the registration action strong visual priority. While registration is closed, direct it to a clear on-page status explanation rather than a dead or invented external link.
- Distinguish the two-day ministry gathering from the Saturday public gathering in both content and navigation.
- Use semantic headings, descriptive links, accessible contrast, keyboard-visible focus, meaningful image alternatives, and responsive layouts. Respect reduced-motion preferences for any animation.
- Avoid fake endorsements, invented participant stories, placeholder contact details, broken social links, and leftover Redlab demo copy.
- Preserve useful source detail in a structured FAQ or information page; do not flatten material caveats into overconfident marketing copy.

## Hugo and repository conventions

- The site is in **project-setup**: root `hugo.toml`, `config/`, `content/`, and `themes/redlab-hugo/`. Do not run `project-setup` or `theme-setup` unless the project structure changes and the user asks for conversion.
- Redlab is vendored under `themes/redlab-hugo`. Prefer overriding templates in the project-level `layouts/` directory and styling in project assets. Do not make routine edits directly in the vendored theme.
- The theme uses Hugo templates and project conventions documented in `themes/redlab-hugo/AGENTS.md`; read and follow the relevant instructions before changing templates, styles, content, configuration, or scripts.
- Detect the package manager from the lock file and use its project scripts. The repository has `pnpm-lock.yaml`; use the project’s documented `pnpm` scripts when running project tasks.
- Keep `SOURCE_MATERIAL.md` intact and separate from published page content unless the user explicitly asks to publish it. Do not overwrite unrelated user changes.

## Reporting

Before substantial design decisions, report the repository structure, source-material location, and essential missing event information. During implementation, keep content decisions traceable to the source. At completion, summarize the pages and key design changes, list any unresolved facts that affect launch readiness, and report rendered-site checks and their results. Do not claim checks that were not performed.
