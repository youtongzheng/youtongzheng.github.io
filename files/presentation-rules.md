# WEAVE Lab presentation rules

Source: https://youtongzheng.github.io/handbook/#presentations (Youtong Zheng's group, University of Houston).

## The rules, in order of importance

### 1. One slide, one message

Why: show everything, and you show nothing. A crowded slide means you don't know your point yet.

- Each slide makes one point.
- The slide title states that point as a full sentence (e.g., "Large storms are too dark in the model"), not a topic word ("Results").
- The body is the evidence: one figure, or one big number. Not a figure plus several number boxes.
- Beyond the title, use about 20 words at most. No paragraphs, no long bullet lists, no footnotes, no info strips listing data, settings, or versions.
- If a slide carries two messages, split it into two slides.

### 2. Big figures, big fonts

Why: stand in the audience's seat. Design for the back row, not for your laptop.

- Figures fill the slide. Do not paste multi-panel paper figures with tiny labels.
- Axis labels, tick labels, and legends are large; lines are thick.
- Remove clutter: unneeded gridlines, legends, and decimals.
- When panels are compared, use the same color scale and map size.

### 3. Use your audience's words

Why: your labels and acronyms are not their words. Each unfamiliar term costs them attention they need for your point.

- Write every title so a colleague from another field understands it.
- No internal labels: experiment names, file or variable names, code versions, method codes.
- Keep acronyms to the few the audience already knows. Define each new term once, in plain words, where it first appears.

### 4. Build it up, tell a story

Why: storytelling is the core of a good talk. Reveal one piece at a time.

- Show only what the speaker is talking about now; hide the rest.
- Add one element at a time (e.g., first the axes and observations, then the model, then an arrow on the difference).
- The talk follows a story: question, what we did, what we found, why it matters. Each slide sets up the next.
- Start with why the question matters. Reach the first result by slide 3 or 4; definitions and methods take two slides at most.

### 5. Number your slides; cut everything else

Why: page numbers let your audience point to a slide when they ask a question. Logos, your institute name, the date, and printed caveats on every slide are noise.

- Every slide after the title slide shows a slide number.
- No logos, institute names, author names, meeting names, or dates on content slides. They belong on the title slide, if anywhere.
- No disclaimers or caveats printed on slides ("not causal", "preliminary", "not final"). Say a caveat out loud when it matters, or put it on a backup slide.

### 6. Keep backup slides for the questions you expect

Why: every talk has a time limit, so the main slides carry only what matters most. Everything else goes into backup slides, ready for Q&A.

- Select only the slides you need for the time slot (about 1 to 1.5 minutes per slide).
- After the final slide, add backup slides for the questions you expect the audience to ask, so you can show them quickly in Q&A.

### 7. Bonus: hook first, end on the takeaway

Not required, but it makes a good talk better. Why: if you can say it in one sentence, you know what you want to convey.

- If possible, show the key takeaway near the start to catch attention.
- End with a takeaway slide that repeats the 1–3 key messages, not "Thank you" or "Questions?"
- The hook and the takeaway carry the same message.

## Why these rules: two ideas

Every rule above comes from two ideas.

**A talk is communication, not a judgment.** Many students treat a talk as being judged, so they try to prove themselves by showing everything they did: many slides, many figures, every detail, every caveat. That confuses the audience. A talk is you and your audience working together on a bigger question. Ask "What do they need to understand?", not "How do I look?" or "What could someone object to?" Put the effort into your everyday work; in the talk, keep only what matters most.

**Your audience owes you nothing.** Most of the time, they don't want to listen to you. Unless they are paid to be there, as a committee is, the only reason they stay is that your talk is worth their time. Every slide has to earn its place.

## Instructions for an AI agent making slides

When the user asks you to make or revise a slide deck:

1. First write the talk's main message in one sentence, and one sentence per slide. If a slide has no sentence of its own, drop it or move it to backup.
2. Follow the rules above. They set limits, so do not add elements the rules do not ask for: no number boxes beside a figure, no info strips, no footnotes, no disclaimers.
3. When the deck is done, delete from each slide every element the audience can understand the point without. Then review it with the steps below.

## Instructions for an AI agent reviewing slides

When the user asks you to review a slide deck against these rules:

1. Read every slide (titles, text, figures, and speaker notes if available).
2. For each slide, check rules 1 to 3. Report the slide number, the rule broken, and a concrete fix (e.g., a rewritten sentence title, which panels to drop, which labels to enlarge). Count the words beyond the title; flag any slide over about 20 words, with footnotes, or with more than one figure or big number. List every acronym and internal label and suggest plain words for each.
3. For the whole deck, check rules 4 to 7: Is there a clear story? Does it say early why the question matters? On which slide does the first result appear? Which slides should be built up step by step? Flag missing slide numbers, repeated logos, footers, or names, and any printed disclaimers on content slides. List the 2–3 questions the audience is most likely to ask and check whether a backup slide answers each; if not, suggest one. Rule 7 is a bonus, not a requirement: suggest a hook or a takeaway slide, but do not count their absence as a failure.
4. Point out slides that seem to be there only to show effort and do not support the main message, and say so gently if the deck looks too long for its time slot.
5. State the talk's main message in one sentence. If you cannot, say so: the deck may not have one yet.
6. Rank your suggestions by the order of the rules above. Be brief and specific.
