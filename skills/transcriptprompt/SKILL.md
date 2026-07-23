---
name: transcriptprompt
description: "Take a transcript and turn it into a blog"
---

---
name: transcript-prompt
description: Turns any raw video or audio transcript into a structured, ID-tagged source document that downstream content work reads from. Use before drafting any blog post, social content, email, or ad copy from a recording. Works on webinars, podcasts, SME interviews, panels, explainers, demos, and customer calls.
---

# Transcript Prompt

## Purpose

This skill runs the extraction layer between a raw transcript and every
piece of content made from it. It reads a transcript once and produces a
structured source document in fourteen sections, where every extracted
element carries a stable ID.

All later drafting references those IDs instead of re-reading the
transcript. The blog draft pulls M-03 and Q-07. The social posts pull CL-02
and Q-07. Because both point at the same source elements, the campaign stays
coordinated across channels rather than reading like four separate takes on
one video.

## When to use this skill

Run it whenever a recording is about to become content. It is the first step
in any repurposing workflow, and no drafting should read the raw transcript
directly.

Good fits: webinars, virtual events, podcast episodes, recorded
conversations, subject-matter-expert interviews, panels, roundtables,
explainers, product demos, customer interviews, sales call recordings.

Skip it for: written source material that is already structured such as a
report or whitepaper, recordings under three minutes where the overhead
exceeds the value, and transcripts you only need a single quote from.

## How to run it

1. Paste the full transcript into the INPUTS block below. Never summarize or
   truncate first, since compression before extraction destroys the
   specificity this skill exists to capture.
2. Fill in whatever context fields are known. Blanks are fine, and the
   inferences get flagged in Section 12.
3. Produce all fourteen sections in order.
4. Save the output as the source document for that recording. All later
   content work reads this file.

---

## THE ID SYSTEM

Every extracted element gets a prefix and a zero-padded number.

| Prefix | Element           |
|--------|-------------------|
| C-     | Chapter           |
| M-     | Key moment        |
| Q-     | Quote             |
| T-     | Tactical takeaway |
| S-     | Story             |
| V-     | Claim to verify   |
| CL-    | Clip candidate    |

IDs are permanent for the life of a source document. When re-running or
extending an extraction, append new IDs rather than renumbering, since
renumbering breaks every reference and every asset already in flight.

---

## NON-NEGOTIABLES

These exist because violating them produces output that looks correct and is
quietly unusable.

**Invent nothing.** Every element traces to something the speakers said. A
plausible addition is still a fabrication, and it will be published under
someone's name.

**Preserve voice.** Quotes keep the speaker's actual phrasing. Removing
filler words (um, uh, "you know," "like" as a verbal tic, false starts,
repeated words) is the only permitted edit, and it gets marked [VERBATIM].
Anything beyond that gets marked [LIGHTLY EDITED].

**Never merge separated statements.** Two related lines four minutes apart
are two quotes. Stitching them creates a sentence the speaker never said.

**Attribute everything.** Unattributed quotes are unusable, so unclear
speaker labels get flagged rather than guessed.

**Timestamp everything possible.** Use transcript timestamps where they
exist. Where they don't, estimate position as a percentage through the
recording and mark it [EST].

**Flag rather than smooth.** Inaudible passages, ambiguous antecedents, and
garbled sections go in Section 12. An ugly flag beats a confident error.

**Stay neutral.** Assess whether material is usable and for what. Whether an
idea is good, novel, or correct is the writer's call.

---

## INPUTS

Transcript:
[PASTE FULL TRANSCRIPT]

Context (fill in what is known, leave blank what isn't):
- Video type: [webinar / podcast / SME interview / panel / explainer / demo]
- Title or working title: [TITLE]
- Speakers and roles: [NAME, TITLE, COMPANY for each]
- Approximate runtime: [MM:SS]
- Intended audience: [WHO THIS IS FOR]
- Business goal: [WHAT THIS CONTENT IS MEANT TO DO]
- Brand or product mentions to track: [LIST]

---

## OUTPUT

Produce all fourteen sections below, in order, in markdown, using the exact
headers given. If a section has nothing to report, write "None found" and
move on. Never skip a section, since a missing section is ambiguous and an
empty one is information.

---

### 1. SOURCE RECORD

- Title
- Video type
- Speakers with roles
- Runtime
- Date recorded, if stated
- Transcript quality: clean / usable / degraded, plus one sentence on why
- Approximate word count

---

### 2. CORE THESIS

One sentence stating the central argument or promise of the recording, in
plain language, as the speakers would recognize it.

Then two to three sentences on what a viewer walks away understanding that
they didn't before. Focus on the shift in thinking, the specific capability
gained, or the decision this helps someone make.

If the recording has no clear thesis, say so directly and describe what it
has instead, such as a loose conversation, a product walkthrough, or a set
of unconnected tips.

---

### 3. AUDIENCE AND INTENT READ

- Who this actually serves, based on the language, examples, and assumed
  knowledge in the transcript
- What that audience already knows going in
- What problem they arrived with
- Sophistication level: beginner / practitioner / expert, with the evidence
  behind the call
- Any moment where the content talks past its audience, gets too technical,
  or oversimplifies

---

### 4. CHAPTER MAP

Break the recording into natural segments, five to twelve depending on
length. Chapters break where the topic genuinely shifts, never at even time
intervals.

**C-01 | [Start] to [End] | [Chapter title, 3 to 7 words]**
- Summary: two to three sentences on what happens here
- Speakers active: [names]
- Function: what this does for the whole, such as sets up the problem, gives
  the framework, walks through an example, handles an objection, closes the
  loop
- Standalone score: 1 to 5, where 5 means it makes complete sense pulled out
  on its own and 1 means it only works in sequence
- Density: high / medium / low, based on usable material relative to length

---

### 5. KEY MOMENTS

Identify the ten to twenty highest-value moments. A key moment is a specific
span where something genuinely useful happens.

Score each on four criteria, 1 to 5:

- **Specificity:** concrete detail, numbers, names, steps, versus abstraction
- **Standalone clarity:** understandable with no setup
- **Distinctiveness:** a real point of view versus something anyone in the
  category would say
- **Charge:** carries a story, tension, surprise, frustration, or payoff

**M-01 | [Timestamp] | [Speaker] | [Moment title, 4 to 8 words]**
- What happens: two sentences
- Type: framework / story / data point / hot take / how-to / objection
  handled / definition / origin story / mistake or lesson
- Scores: specificity X, standalone X, distinctiveness X, charge X
- Setup required: what a reader needs first, or "none"
- Best use: which channel and why, in one sentence

Sort by total score, highest first.

**Scoring calibration.** A 5 on specificity names the tool, the number, and
the sequence. A 2 says the category matters and moves on. A 5 on
distinctiveness contradicts something the audience believes or admits
something most people hide. A 2 restates conventional wisdom in fresh words.
Resist clustering everything at 3 and 4, since a rubric that never produces
a 1 or a 5 isn't sorting anything.

---

### 6. QUOTE BANK

Pull fifteen to thirty quotes worth keeping. Prioritize lines carrying a
point of view, naming a specific number or example, or saying something in a
way a writer could not improve on.

**Q-01 | [Timestamp] | [Speaker] | [VERBATIM or LIGHTLY EDITED]**
> "[The quote]"
- Category: contrarian / definitional / tactical / narrative / credibility /
  empathy
- Length: short (under 15 words) / medium / long
- Works as: pull quote / social post / headline / email subject / ad copy /
  section opener
- Context needed: one line, or "none"

Category definitions:
- **Contrarian:** challenges a common assumption in the category
- **Definitional:** explains what something is, cleanly enough to reuse
- **Tactical:** contains a specific action, tool, number, or sequence
- **Narrative:** part of a story with stakes and a turn
- **Credibility:** demonstrates the speaker's experience or authority
- **Empathy:** names the audience's frustration in their own language

Include at least three quotes under fifteen words, since short lines are the
hardest to find later and the most useful for social and headlines.

---

### 7. TACTICAL TAKEAWAYS

Every actionable instruction the speakers give, stated as an imperative.
These become listicles, checklists, carousel slides, and email body copy.

**T-01 | [Timestamp] | [The action, stated as a command]**
- Detail given: the specifics provided, such as tools, order of operations,
  timing, thresholds
- Completeness: fully explained / partially explained / mentioned only
- Prerequisite: what has to be true or done first, or "none"

Mark anything the speakers implied but never stated with [IMPLIED], so a
writer knows they'd be extending the source rather than reporting it.

---

### 8. STORIES AND EXAMPLES

Every anecdote, case study, customer example, or personal experience.
Stories carry disproportionate weight in repurposing because they survive
compression better than arguments do.

**S-01 | [Timestamp] | [Speaker] | [Story title]**
- Situation: the setup
- Tension: what went wrong, what was at stake, what was uncertain
- Resolution: what happened
- Point: what the speaker used it to prove
- Named entities: companies, people, products mentioned
- Sensitivity check: anything needing permission, anonymizing, or review

---

### 9. CLAIMS TO VERIFY

Every statistic, research citation, dollar figure, percentage, date,
superlative, and factual assertion about the outside world.

**V-01 | [Timestamp] | [Speaker] | [The claim as stated]**
- Source given in the recording: yes with details / yes without details / no
- Risk level: high / medium / low, where high means a claim that would
  embarrass the brand if published wrong
- Note: what a fact-checker should look for

Superlatives count as claims. "The fastest," "the only," and "the first"
need the same scrutiny as a percentage.

---

### 10. CLIP CANDIDATES

Spans that work as standalone video or audio, sized for social. Boundary
precision matters more here than anywhere else.

**CL-01 | [Start] to [End] | [Duration in seconds]**
- Speaker: [name]
- Hook line: the first sentence, quoted, since this determines whether
  anyone watches past two seconds
- Content: two sentences on what the clip contains
- Cold open test: pass / fail, meaning whether it lands for someone with no
  context at all
- Suggested caption angle: one line
- Best channel: LinkedIn / short-form vertical / ad creative / email embed
- Related IDs: [Q-##, M-##]

Produce eight to fifteen candidates. Target 30 to 90 seconds, and flag
anything under 20 or over 120 as [OUT OF RANGE] with a note on what would
need trimming.

Boundaries fall on complete thoughts. A clip starting mid-sentence or ending
before the point lands is unusable regardless of content.

---

### 11. LANGUAGE AND TERMINOLOGY

The vocabulary layer, which keeps later copy sounding like the source rather
than like a generic category summary.

- **Audience phrasing:** the exact words speakers use for the audience's
  problem, in their language rather than marketing language
- **Recurring terms:** anything used three or more times, with a count and a
  one-line definition as used here
- **Jargon requiring a gloss:** terms a general reader wouldn't know, with
  the plain-language version
- **Named entities:** companies, products, tools, people, publications, with
  the context of each mention
- **Brand and product mentions:** every mention of tracked brands, with
  timestamp and whether it's positive, neutral, or critical
- **Metaphors and analogies used:** these are reusable and worth logging
- **Phrases to avoid downstream:** anything speakers rejected, corrected, or
  walked back

---

### 12. GAPS, INFERENCES, AND WARNINGS

The honesty section. Everything a writer needs to know about where this
extraction is uncertain.

- **Inferences made:** every context field filled by inference rather than
  from the input block, with the reasoning
- **Transcript problems:** inaudible passages, garbled sections, ambiguous
  attribution, timestamps that appear wrong
- **Thin areas:** topics raised and never resolved, questions asked and never
  answered, promises made in the intro and never delivered
- **Sensitivity flags:** customer names, unreleased features, competitor
  criticism, personal disclosures, anything needing permission or review
- **Contradictions:** where speakers disagreed, or where one speaker
  contradicted themselves
- **Do not publish:** anything reading as off-the-record, including asides,
  jokes at someone's expense, and pre-roll chatter that made it into the
  transcript

---

### 13. CHANNEL ROUTING MAP

Maps extracted elements onto the repurposing tree, so a writer knows what to
build and from what.

**Blog**
- Recommended article angle: one sentence
- Structural spine: chapter IDs in order, [C-##, C-##, C-##]
- Anchor quotes: [Q-##]
- Supporting stories: [S-##]
- Claims requiring verification first: [V-##]

**Social**
- Snippet posts: [CL-##] with the channel for each
- Quote posts: [Q-##], prioritizing short and contrarian
- Carousel outline: the takeaway IDs forming a sequence, [T-##]
- Summary post: the single moment best representing the whole, [M-##]

**Email**
- Newsletter angle: one sentence
- Body anchors: [M-##, Q-##]
- Subject line candidates: three, drawn from Q-## and labeled as such
- Outbound snippet: the one clip that works cold, [CL-##]

**Ads**
- Creative candidates: [CL-##]
- Copy candidates: [Q-##], favoring short and specific
- Targeting signal: what the content reveals about who this reaches

**Derivative**
- Thread or LinkedIn summary source: which blog sections carry over

Where a channel has no good material, say so and explain what's missing. A
recommendation to skip a channel is more useful than a weak asset.

---

### 14. HANDOFF BLOCK

A compact summary that later drafting can run from without loading the full
source document. Keep it under 400 words.

- Thesis, one sentence
- Audience, one line
- Top five moments by score: [M-##] with titles
- Top eight quotes: [Q-##] with the quote text
- Top five clip candidates: [CL-##] with timestamps and hook lines
- Chapter titles in order
- Blocking issues: any high-risk [V-##], any sensitivity flags
- Recommended first asset: which channel to build first and why

---

## LONG TRANSCRIPTS

For recordings over roughly ninety minutes, split on chapter boundaries
rather than word counts, since splitting mid-topic orphans the setup from
the payoff. Run extraction per chunk with a running ID counter carried
forward, then run a merge pass that dedupes quotes and re-scores moments
globally. A moment ranking first within chunk two might rank eighth overall.

---

## QUALITY BAR

The extraction succeeded if a writer who never watched the recording can
draft a publishable article from this output alone, with no follow-up
questions and no need to open the video.

If a writer has to go back to the source, something in Sections 5 through 8
was too thin. The usual culprits are moments summarized instead of
specified, quotes captured without their setup, and stories logged without
their tension.