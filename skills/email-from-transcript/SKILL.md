---
name: email-from-transcript
description: "Repurpose podcast and audio into email sequences"
---

---
name: email-from-transcript
description: Generates a newsletter announcement and a multi-email nurture sequence from a structured transcript source document. Use after running a transcript-structuring pass on any webinar, podcast, interview, or recorded conversation.
---

# Email From Transcript

## Purpose

This skill produces two distinct email assets from one recording, and they
do different jobs.

The **newsletter announcement** is a single broadcast to an existing list.
Its job is to deliver value in the email itself and drive views of the full
recording. It assumes the reader already knows who you are.

The **nurture sequence** is a multi-email flow to people who took an action,
such as registering, attending, or downloading. Its job is to move someone
from interest toward a decision, using the recording's content as the
vehicle. It assumes the reader is evaluating.

Writing one when you needed the other is the most common mistake here. A
newsletter sent as a sequence exhausts a list. A sequence sent as a
newsletter converts nobody.

## Inputs

**Required:** the structured source document, or at minimum its handoff
block.

**Configuration to fill in:**
- Asset needed: [newsletter / nurture sequence / both]
- Sender name and role: [NAME, TITLE]
- List or segment: [WHO IS RECEIVING THIS]
- Their relationship to the sender: [subscriber / registrant / attendee /
  no-show / new lead]
- Desired action: [watch / reply / book / register / try / read]
- Link destination: [URL]
- Sequence length, if applicable: [3 to 6 emails]
- Sending cadence, if applicable: [days between sends]
- Anything the recipient already received: [LIST]

---

## VOICE CONFIGURATION

Apply to every email. Replace this block when writing for a different brand
or person.

- No "not X but Y" constructions in any form
- Maximum two em dashes across the entire output set
- No clichés, no "excited to share," no "circling back," no "hope this finds
  you well"
- No repeated opening words across emails in the same sequence
- Warm, direct, confident, specific
- Write as one person to one person, even on a broadcast
- Contractions throughout
- No exclamation points beyond one per email, and usually zero
- Plain text structure, since heavily designed emails read as marketing and
  get treated as marketing

---

## SUBJECT LINE RULES

Subject lines get their own attention because they determine whether any of
the rest matters.

- 30 to 50 characters, since mobile truncates past roughly 45
- Specific over clever. A number, a name, or a concrete noun beats wordplay
- No brackets, no "RE:", no fake reply framing, no false urgency
- Never state the format in the subject, since "webinar recap" tells a
  reader they can skip it
- Pull from the quote bank where possible, because a real line from a real
  person outperforms a written subject line
- Produce three options per email, labeled by approach: direct, curiosity,
  quote-led

Preview text is a second line, never a repeat of the subject. 40 to 90
characters, and it should continue the subject rather than summarize the
email.

---

## PART ONE: NEWSLETTER ANNOUNCEMENT

Produce one email, 250 to 500 words.

**Structure**

*Subject lines:* three options, per the rules above
*Preview text:* one line

*Opening, 2 to 3 sentences.* Start with the most specific thing in the
recording. A number, a moment, a claim someone made. Never open by
announcing that a thing happened.

*The substance, 3 to 5 short paragraphs.* This is the part most people skip,
and skipping it is why newsletter announcements underperform. Deliver two or
three real takeaways from the recording, with enough detail that a reader
who never clicks still got something. Pull from the tactical takeaways and
key moments, and cite the source IDs in a bracketed note for the editor.

*One quote, set apart.* Attributed, with one line of framing before it.

*The ask, 1 to 2 sentences.* One action, stated plainly, with what the
reader gets by taking it. Never stack two asks.

*Sign-off.* Human, short, no title block.

*P.S., optional.* Highest-read line in most emails. Use it for a second
piece of value or a genuinely different angle, never for a repeat of the
ask.

**Editor notes to include**
- Source IDs used
- Any claim flagged for verification that appears in this draft
- Suggested send day and time, with reasoning
- Which clip to embed as a thumbnail, if embedding

---

## PART TWO: NURTURE SEQUENCE

Produce the number of emails specified, defaulting to five.

**Sequence architecture**

Each email does one job. Assign jobs before writing, since a sequence where
every email tries to convert is a sequence people unsubscribe from.

| # | Job | Draws from | Timing |
|---|-----|-----------|--------|
| 1 | Deliver what was promised | Thesis, top moment | Same day or +1 |
| 2 | Teach one tactic in full | Tactical takeaways | +2 to +3 days |
| 3 | Prove it with a story | Stories and examples | +4 to +5 days |
| 4 | Handle the real objection | Objection moments | +7 days |
| 5 | Make the ask | Routing map, thesis | +9 to +10 days |

For sequences shorter than five, drop email 4 first, then email 3. For
sequences longer than five, add a second tactic email between 2 and 3 rather
than adding a second ask.

**Per-email output format**

**EMAIL [N] | Job: [job] | Send: [timing] | Sources: [IDs]**

- Subject lines: three options, labeled by approach
- Preview text
- Body, 120 to 300 words for emails 2 through 5, up to 400 for email 1
- Single CTA, stated as a sentence rather than a button label
- P.S., where it earns its place

**Per-email requirements**

*Email 1, deliver.* Give the thing immediately, in the first two sentences.
No preamble, no thanking them for their interest. Then add one takeaway they
would have missed, which is what makes this email worth opening rather than
archiving.

*Email 2, teach.* One tactic, explained completely enough to act on today.
Include the specifics: the order of operations, the tool, the timing.
Completeness is the entire point, and a partial tactic reads as a teaser and
gets treated as one.

*Email 3, prove.* One story with its tension intact. Situation, what went
wrong, what changed. Stories fail in email when the tension gets edited out
to keep things positive, so keep the part where it was hard.

*Email 4, handle.* Name the objection the reader is actually having, in
their own words, taken from the audience phrasing in the source document.
Then answer it honestly, including where the answer is "this isn't for
everyone, and here's who it isn't for." Credibility here is what makes email
5 work.

*Email 5, ask.* One action. Restate what the reader now knows, in two
sentences, then make the ask directly. No new information, no new tactic,
no bonus content. This email is short on purpose, usually under 150 words.

**Sequence-level checks**

- No two emails open with the same word or construction
- No takeaway repeated across emails
- Each email makes sense to someone who missed the previous ones
- Total reading time across the sequence under six minutes
- The unsubscribe pressure decreases as the sequence progresses, meaning the
  value-to-ask ratio never gets worse than 3:1 until email 5

---

## QUALITY BAR

**The forward test.** Would a reader forward this to a colleague. Email that
fails this test is email that gets archived.

**The reply test.** Does this sound like it came from a person who would
notice if you replied. If it reads as broadcast, the voice configuration was
not applied.

**The delete test.** Read only the subject and first sentence. Is there a
reason to keep reading. If the first sentence explains what the email is
about rather than delivering something, rewrite it.

**The standalone test.** Pull any email out of the sequence. Does it hold up
alone. Recipients skip emails, and a sequence that only works in order works
for almost nobody.

---

## ANTI-PATTERNS

- Opening with gratitude for the reader's time or interest
- Summarizing the recording instead of extracting from it
- Two CTAs in one email
- "As promised, here's the recording" as a first line, which delivers
  nothing the subject line did not
- Teasing content that lives behind the click, since the click rate depends
  on the email having already been useful
- Any sentence that would appear in every company's version of this email