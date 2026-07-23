---
name: social-from-transcript
description: "Turns transcript blogs into social posts"
---

description: Generates a full LinkedIn and X social set from a structured transcript source document. Produces snippet posts, quote posts, a summary post, a LinkedIn carousel, and an X thread. Use after running a transcript-structuring pass on any webinar, podcast, interview, or recorded conversation.
---

# Social From Transcript

## Purpose

This skill turns one recording into a month of social posts across LinkedIn
and X. It reads a structured source document rather than a raw transcript,
which is what keeps every post anchored to a real moment in the recording
instead of a paraphrase of a paraphrase.

Output volume from a single 45-minute recording: 5 to 8 snippet posts, 5 to
8 quote posts, one summary post per platform, one LinkedIn carousel, and one
X thread. That is roughly 25 assets, enough to schedule three to four weeks
of posting.

## Inputs

**Required:** the structured source document, or at minimum its handoff
block. This skill references source elements by ID, so it needs IDs to
reference.

**If working from a raw transcript instead:** stop and run a structuring
pass first. Generating social directly from a transcript produces posts that
all sound the same, because the model reaches for whatever is nearest rather
than what scored highest.

**Configuration to fill in:**
- Posting account: [personal / brand / both]
- Account holder name and role: [NAME, TITLE]
- Primary audience: [WHO]
- What this content should drive: [awareness / registrations / replies /
  traffic / community growth]
- Link to include, if any: [URL]
- Hashtag policy: [none / 1 to 3 / brand-mandated set]
- Posting cadence available: [posts per week]

---

## VOICE CONFIGURATION

Apply these rules to every post. Replace this block when writing for a
different brand or person.

- No "not X but Y" constructions in any form
- Maximum two em dashes across the entire output set
- No clichés, no "game-changer," no "unlock," no "in today's fast-paced"
- No repeated opening words or verbs across posts in the same set
- Warm, direct, confident, specific
- Write like a practitioner talking to peers, never like a brand talking to
  a market
- First person singular for personal accounts, first person plural only when
  the brand genuinely did the thing
- No engagement bait, no "agree?", no "thoughts?", no fake questions
- Contractions are fine and usually better

---

## PLATFORM RULES

### LinkedIn

- Hard limit 3,000 characters, target 900 to 1,600 for most posts
- The first 200 characters show before the "see more" fold, so the hook has
  to land in two lines or fewer
- Line breaks carry the pacing. One idea per line block, blank line between
  blocks, no walls of text
- No links in the body of a post that needs reach, since LinkedIn suppresses
  them. Put the link in the first comment and say so at the end of the post
- Native video outperforms linked video, so snippet posts assume an uploaded
  clip
- Hashtags at the end, three maximum, specific over broad
- Carousels are PDF uploads, 8 to 12 slides, one idea per slide

### X

- 280 characters per post, and posts that use every character read as
  cramped, so target 200 to 260
- Threads: open with the strongest single line in the set, and never open a
  thread with "a thread" or a number count
- Each post in a thread stands alone well enough to be quoted by itself
- Video autoplays, so the first two seconds of a clip matter more here than
  anywhere
- Links suppress reach, so put the link in the final post of a thread
- One hashtag maximum, usually zero
- No thread longer than 9 posts

### Cross-platform

The same source element gets different treatment per platform, and copying
a LinkedIn post to X with a trim is the most common failure in this
workflow. LinkedIn rewards context and narrative setup. X rewards the claim
with the setup removed.

---

## OUTPUT

Produce all five sections below.

---

### SECTION A: SNIPPET POSTS

For each clip candidate in the source document, produce one LinkedIn post
and one X post. Generate 5 to 8 pairs, prioritizing clips that pass the cold
open test.

**SNIPPET POST 01 | Source: [CL-##] | Clip: [start] to [end] | [duration]**

*LinkedIn version*
- Hook (first two lines, under 200 characters)
- Body
- Close
- Suggested caption overlay for the video, under 8 words
- Hashtags

*X version*
- Post text, under 260 characters
- Suggested caption overlay, under 6 words

*Production note:* what the clip needs, such as captions burned in, a cold
open trim, or a title card

---

### SECTION B: QUOTE POSTS

Generate 5 to 8 quote posts, drawn from the quote bank and weighted toward
contrarian and empathy categories, since those travel furthest.

**QUOTE POST 01 | Source: [Q-##] | Category: [category]**

*LinkedIn version*
- The setup, one to three lines establishing why this quote matters
- The quote, set apart on its own line, attributed
- The application, two to four lines on what a reader does with it
- Hashtags

*X version*
- Post text, under 260 characters, with the quote carrying most of the
  weight and minimal framing

*Design note:* whether this works as a plain text post or as a quote card,
and if a card, the visual treatment in one line

Never post the same quote to both platforms on the same day. Stagger by at
least four days.

---

### SECTION C: SUMMARY POSTS

One per platform, drawn from the single moment that best represents the
whole recording.

**SUMMARY POST | Source: [M-##]**

*LinkedIn version*
- 900 to 1,400 characters
- Opens with the specific thing that happened or the specific claim made,
  never with "we recently recorded"
- Names two or three concrete takeaways
- Closes with where to find the full thing, with the link in comments

*X version*
- Single post, under 260 characters
- Link included, since this post exists to drive traffic rather than reach

---

### SECTION D: LINKEDIN CAROUSEL

One carousel, 8 to 12 slides, built from the tactical takeaways in sequence.

**Slide 1, cover:** the promise, 6 to 10 words, plus a one-line subhead
**Slides 2 through N:** one takeaway per slide, with a 3 to 6 word headline
and 15 to 30 words of body
**Second to last slide:** the summary, restating the sequence in one line
**Final slide:** the CTA, specific and singular

For each slide, include:
- Slide number
- Headline
- Body copy
- Source ID
- Visual suggestion, one line

Then produce the accompanying post copy, 400 to 800 characters, that gets
someone to open the carousel.

---

### SECTION E: X THREAD

One thread, 5 to 9 posts, built from the chapter map so it follows the
recording's actual argument.

**Post 1:** the strongest claim in the entire source document, standing
alone, with no throat-clearing
**Posts 2 through N:** one idea each, each quotable on its own
**Final post:** the link, with one line on what someone gets by clicking

For each post, note the source ID and character count.

---

## SCHEDULING RECOMMENDATION

Close the output with a suggested posting order across the available
cadence. Sequence by descending value rather than by section, so the
strongest assets go out first and the tail carries the long-term reach.

Note any two posts that should not run within a week of each other because
they draw on the same moment.

---

## QUALITY BAR

Every post must pass these four checks before it ships.

**The specificity check.** Does the post contain a number, a name, a tool, a
step, or a concrete example. Posts made entirely of abstractions get no
engagement and teach nobody anything.

**The stranger check.** Would this make sense to someone who has never heard
of the recording, the speakers, or the brand. If it needs the video for
context, it needs more context in the post.

**The swap check.** Could a competitor publish this exact post by changing
the logo. If yes, the point of view is missing and the post needs to go back
to a higher-distinctiveness source element.

**The voice check.** Read it aloud. If it sounds like a press release, a
LinkedIn thought-leadership template, or a brand account trying to sound
human, rewrite it from the quote outward.

---

## ANTI-PATTERNS

- Opening more than one post in the set with the same word
- Starting a post with "I recently," "We just," or "Last week I had the
  chance to"
- Explaining the value of the content instead of delivering some of it
- Ending with a question the writer does not actually want answered
- Turning a specific claim into a general one to make it safer, which
  removes the only reason anyone would stop scrolling
- Posting the quote without the reason it matters