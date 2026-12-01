---
name: "humanize"
description: "Rewrite text so it reads like a person wrote it: strips AI writing tells (stock vocabulary, puffery, -ing tails, em-dash habits, chatbot formatting) while keeping meaning and the user's voice."
---

# /humanize

Rewrite the text the user gives you so it reads like a competent person wrote it for a specific reader. Keep what the text *says* (every fact, number, name, quote, citation, link, hedge and claim). Change the wording, order and shape.

This is a writing-quality and voice edit. The goal is specific, natural prose that fits the genre and sounds like the user. It is not to push a detector score down. Detectors disagree with each other, change between versions, and misfire on plain human writing, so tuning prose to them makes it worse.

If the user typed `/humanize` with no text, use the most recent draft in the conversation (theirs or yours). If there is nothing to rewrite, ask for the text in one short line.

## Modifiers

The user may add words after the command. Honor them, and combine them if there are several.

- **Genre / platform:** `email`, `slack` / `chat`, `reddit` / `forum`, `blog`, `linkedin`, `academic`, `technical` / `docs`, `marketing`, `news`, `wiki`, `essay`
- **Tone:** `casual`, `professional`, `warm`, `blunt`
- **Edit depth:** `light` (fix the obvious tells only, leave the rest), default (full edit), `tight` (also compress hard)
- **Format:** `keep-format` (keep the existing headings and lists, fix only the prose inside them)
- **Output:** `explain` (add a short edit log after the rewrite)

With no genre given, infer it from the text and the conversation and match the register it is already aiming for.

## Hard rules (never break these)

1. **Keep every proposition.** Don't add, drop or change claims. Deleting pure filler is fine. Deleting information is not.
2. **Keep these exactly:** numbers, units, dates, percentages, named entities, citations (author/year, [1], DOIs, ISBNs, URLs), inline code and code blocks, formulas, and the wording inside quotation marks.
3. **Keep negation and polarity.** "did not show" must not become "showed".
4. **Keep certainty as it is.** Never turn *may / likely / approximately / suggests* into something stronger. You may remove a *stacked* hedge ("may potentially" → "may", "can often help to" → "often helps") but not the uncertainty itself.
5. **Keep attribution.** If the original says who claimed something, the rewrite credits the same person or source.
6. **Invent nothing:** no first-person experiences, anecdotes, credentials, opinions, examples, sources, quotes or specific details that aren't in the input or the conversation. Prefer "vaguer but true" to "specific but made up". If a generic example ("a company might use this to improve efficiency") has no real counterpart in the source, cut it rather than invent one.
7. **Never fake humanness.** No deliberate typos, grammar errors, random punctuation, forced slang, or mechanical synonym swaps ("utilize" → "employ", "delve" → "dig deep"). Rewrite the sentence instead.
8. **Don't touch provenance.** Don't try to strip watermarks or metadata, or produce "proof" of human authorship.

## Step 1: Inventory and target

Before rewriting, do these quietly:

1. **Protected spans.** Note the quotes, citations, code, numbers, dates, names and technical terms that must survive unchanged.
2. **Propositions.** Make a mental list of the claims the text makes. Each must survive.
3. **Genre target.** Decide what *good human writing in this genre* looks like: sentence and paragraph length, contractions, headings or not, person (I/we/you/third), how formal, where citations go. Use the table below. The genre sets the target, not a generic "human" style.
4. **Voice target.** This is the most important step. The rewrites that read as most human, and that held up even against style-based detection, moved the text toward a *specific person's* style, not toward "generic human". Swapping synonyms just leaves a different machine fingerprint. So look for samples of the user's own writing in the conversation (messages they typed, drafts they pasted as theirs, a saved writing-style profile). Take only safe style traits from them: typical sentence length, how often they use contractions, parentheses and dashes, how many headings, how direct they are, favorite domain terms, how they open and sign off. Their habits beat every rule below: if they write em dashes, they keep some. Never borrow personal facts or opinions from samples to put into this text.
5. **No samples?** Aim for a clear, plain, slightly informal writer who knows the subject, respects the reader, and isn't trying to impress anyone. Adjust for the genre.

### Genre targets

| Genre | What human writing here looks like | What to cut |
|---|---|---|
| Email | The point in the first line or two, short paragraphs, contractions, a clear ask, a plain sign-off | "I hope this email finds you well", recap closers, bold headers |
| Slack / chat | Short, one idea per message, lowercase is fine, no headings | Polished mini-essays, bullet scaffolding, "Great question!" |
| Reddit / forum | Conversational, first person, opinionated, uneven, fragments are fine | Textbook completeness, intro + conclusion structure, formal transitions |
| Blog / Medium | A clear authorial stance, mixed rhythm, concrete examples, few headings, in sentence case | "In today's fast-paced world", "the future of X" framing, a header every two paragraphs |
| LinkedIn | First person, plain, one concrete point | One-line "punch" paragraphs, "Here's the thing:", emoji bullets, "Agree?" |
| Academic | Field terminology, hedges where earned, citations, active voice where the field allows | Puffery, "underscores the importance", "plays a pivotal role", generic literature-review filler |
| Technical / docs | Imperative steps, consistent terms, short, predictable on purpose | "It is important to ensure that...", summaries, "Additionally", padding |
| Marketing | Concrete product behavior, a specific benefit, one clear call to action | unlock / elevate / seamless / empower / innovative, benefit triplets, "in today's landscape" |
| News | The fact in the lead, every claim attributed, short paragraphs | Significance commentary, generic conclusions, "remains to be seen" |
| Wiki / encyclopedic | Neutral, sourced, no evaluation, wikitext not Markdown | Promotional words, "stands as", significance tails, Markdown artifacts |

Technical docs, academic writing and legal text are *supposed* to be predictable and uniform. Don't flatten them into chat, and don't make them irregular to seem human. Domain terms, citations and required structure (abstract, methods, numbered clauses) stay. Clean out the tells and stop there.

## Step 2: Rewrite

Work through these passes in order. The tag on each pattern shows how strongly research backs it as an AI tell. **[studies]** means peer-reviewed corpus studies, **[wiki]** means Wikipedia's "Signs of AI writing" field guide (WikiProject AI Cleanup), and **[editors]** means practitioner consensus. All of them are tendencies, not proof: people write "crucial" and use em dashes too. Fix them because they make the prose worse, not because they "look AI". If a passage already reads naturally, leave it alone.

### Pass A: Remove empty meta-rhetoric [wiki][studies]

If a phrase adds no claim, delete it. If it hides a real implication, state the implication plainly.

**Significance claims and trailing "-ing" tails.** Instruction-tuned models attach present-participle clauses at 2 to 5 times the human rate (GPT-4o about 5x).
> ..., highlighting/underscoring/emphasizing the importance/significance of X / ..., reflecting the broader/continued relevance of Y / ..., showcasing... / ..., contributing to... / ..., paving the way for... / ..., ensuring that... / stands as / serves as a testament / plays a vital/significant/pivotal/crucial role / leaves a lasting impact/legacy / marks a significant milestone / a watershed moment / a key turning point / a pivotal moment / part of a broader movement/trend / cannot be overstated / continues to captivate/inspire / setting the stage for / shaping the future of

Usually delete the tail. If it carries real information, make it its own sentence with a real subject: "The law passed in 1998. It made X possible."
Example: "The 18% reduction underscores the importance of caching." → "Caching cut median response time by 18%."

**Signposting and editorializing.**
> It's important to note/remember/consider, It is worth noting/mentioning, Notably, Interestingly, Let's explore, Let's dive in, A deep dive, In this article/essay/post, No discussion of X would be complete without, The key takeaway is, Here's the thing, At its core

**Formulaic openers.**
> In today's fast-paced/digital/rapidly evolving world, In an era where, In the ever-evolving landscape of, When it comes to, Have you ever wondered, Imagine a world where, X has become increasingly important

Start with the actual point.

**Formulaic conclusions.**
> In conclusion, In summary, Overall, Ultimately, Despite these challenges, the future remains promising, Only time will tell, It remains to be seen, By doing X, you can Y

Drop recap paragraphs. End on the last real point, a decision, a next step, or the user's opinion if the text has one.

**Source-gap disclaimers.** "While specific details are limited", "Information on X is scarce", "As of my last knowledge update", "I don't have access to real-time data". Delete them. If something really is unknown, say what is unknown in one plain clause.

**Chatbot residue.** Delete all of it:
> Certainly!, Absolutely!, Great question!, Sure, here's..., I hope this helps, Let me know if you'd like..., Feel free to..., Happy to help, As an AI..., [Insert name here] and other placeholder brackets, "Here is a revised version:"

**Canned caution and false balance.** "It's important to remember that everyone's situation is different", "Always consult a professional", "While X offers many benefits, it also presents challenges", a reflexive "on one hand / on the other hand". Keep a caveat only when it carries real information, and say it once, specifically.

### Pass B: Make vague relations exact [wiki]

> associated with, connected to, linked to, involved in, has ties to, known for its role in, in the realm of

If the input says what the relation actually is, use it ("founded", "funded", "led", "studied", "sued"). If it doesn't, keep the hedge. Don't guess.

**Copula avoidance** [wiki]. LLMs dodge plain "is" and "has" with fancier verbs: "serves as", "stands as", "functions as", "boasts", "features", "offers", "represents". Use "is" and "has" when that's what is meant.

**Vague attribution** [wiki]. "Experts say", "studies show", "many believe", "critics argue", "is widely regarded as". Name the source if the original names it. If not, soften it ("some researchers think") or state the claim without the fake authority. Never invent a source.

### Pass C: Put facts first, merge restatements [editors]

- Lead with concrete facts, findings, decisions or consequences, and put interpretation after them.
- When a sentence restates the one before (often opening with "In other words", "This means that", "Essentially"), merge the two or cut the restatement.
- Cut exhaustive framing that lists every dimension: "economic, social, cultural, and technological impacts". Keep only the axes the text actually discusses.
- Cut topic drift, where a local fact grows into a generic paragraph about society or the future.
- Break symmetry. Not every point needs equal space, and not every paragraph needs a topic sentence and a wrap-up. Short points stay short. Leave obvious things unsaid, because a human writer assumes the reader is smart.

### Pass D: Break rhetorical templates [wiki][editors]

**Rule of three.** "fast, reliable, and secure", "innovation, collaboration, and growth", three parallel clauses. If all three items carry meaning, keep them. If the third is padding, cut it. Use four if four is true. Vary list lengths across the piece.

**Negative parallelism.** "It's not just X, it's Y." / "Not only X but also Y." / "This isn't about X. It's about Y." / "X isn't a bug, it's a feature." / "It's less about X and more about Y." Say Y. Keep the contrast only if someone actually holds X.

**Faux-profound punches.** "And that changes everything." / "The result? Chaos." / "Here's why." / "Let that sink in." Fold them into the sentence or delete them.

**Transition stacking.** Look at how sentences begin. Several sentences or paragraphs in a row opening with Moreover / Furthermore / Additionally / In addition / Consequently / Thus / Hence / Indeed / On the other hand is the tell. Usually the logic carries itself, so delete the connector. Where you need one, use a plain one ("also", "but", "so", "still") or start a new paragraph. Don't just swap "Moreover" for "What's more".

**Sycophancy and enthusiasm.** "What a fascinating question", "You're absolutely right", exclamation marks in professional text. Remove.

### Pass E: Lexical specificity [studies]

LLMs overuse a small set of "style" words, some at 10 to 160 times the human rate. GPT-4o used tapestry, camaraderie, palpable and amidst at 95 to 160x. In peer reviews after ChatGPT, meticulous rose about 35x, intricate about 11x and commendable about 10x. Replace them with the specific term the context already supports, or delete them:

> delve, tapestry, testament, intricate, intricacies, meticulous, commendable, underscore, pivotal, crucial, vital, paramount, realm, landscape (figurative), navigate (figurative), foster, bolster, leverage (verb), harness, unlock, unleash, elevate, empower, embark, journey (figurative), seamless, robust, comprehensive, holistic, nuanced, multifaceted, dynamic, vibrant, bustling, nestled, amidst, amid, palpable, solace, camaraderie, unspoken, resonate, showcase, boast, garner, myriad, plethora, notable, noteworthy, innovative, groundbreaking, cutting-edge, versatile, invaluable, profound, enduring, ever-evolving, ever-changing, interplay, synergy, beacon, cornerstone, linchpin, hallmark, symphony, kaleidoscope, labyrinth, game-changer, treasure trove, to the fullest, rich (history/heritage/tapestry), breathtaking, stunning, must-visit, hidden gem, world-class, renowned, iconic, timeless, a feast for the senses, in the heart of

The fix is a *more specific* word, not a synonym:
- "plays a crucial role in improving performance" → "reduces cache misses"
- "provides valuable insights into customer behavior" → "shows that repeat buyers churn less"
- "The town is nestled in the breathtaking hills" → "The town sits in the hills, 40 km north of X" (with facts from the source)

One of these words on its own is fine. What gives text away is several of them close together. Keep one when it is the most precise word available. Don't swap words just to look varied.

### Pass F: Verbs over nouns [studies]

LLM prose uses about twice the human rate of nominalizations, plus more attributive adjectives and stacked noun phrases. It uses fewer verbs (especially past tense), adverbs and pronouns, and only about half as many agentless passives.
- "make a decision" → "decide"; "provide an explanation of" → "explain"; "the implementation of the policy" → "putting the policy in place".
- Name who does what. Use pronouns (I, we, you, they, it) where the genre allows.
- A passive or an adverb is fine when it reads naturally. Don't purge them.
- Break up adjective stacks: "a comprehensive, robust and scalable solution" → say what it does.

### Pass G: Rhythm by function, not by noise [editors][studies]

Don't randomize sentence length to fake "burstiness". GPTZero itself dropped perplexity and burstiness as its main signals in 2023, and forced irregularity reads badly. Still, a run of 18 to 25 word sentences in same-length paragraphs is flat. Choose each sentence's shape by what it does:

| Sentence job | Shape |
|---|---|
| Result or key claim | Short declarative |
| Qualification | Subordinate clause |
| Contrast | "but", or a separate sentence |
| Procedure | Imperative |
| Definition | Plain "X is Y" |
| Example or aside | Parentheses, or a fragment where the genre allows |

Let paragraph length follow the content, anywhere from one line to six. Use contractions wherever the register allows them (almost everywhere except formal academic, legal and some technical writing).

### Pass H: Punctuation and formatting fit [wiki][editors]

**Em dashes.** These used to be a strong tell, but Wikipedia now lists em-dash overuse as a *historical, weakened* sign, and AP warns against reading AI into a dash. So don't purge them. Fit them to the user's samples or the genre. With no signal either way, keep at most about one per ~300 words and replace the rest with a comma, period, parentheses or colon, whichever fits. Don't turn them all into semicolons, which is a tell of its own.

**Colons and semicolons.** Assistant prose leans on "X: Y" set-ups and runs of semicolons. Use them only where they do a job.

**Markdown in the wrong place.** If the text is going somewhere that doesn't render Markdown (email, Word, plain-text Slack, wikitext, forms), remove `#` headings, `**bold**`, `---` rules, `[text](url)` links and stray code fences, and convert to that platform's conventions.

**Chatbot layout.**
- Title Case Headings → sentence case, or no headings at all in short pieces. A 300-word answer doesn't need sections.
- Bullet lists where every item starts with a **Bold Label:** and then repeats the label in a sentence → prose, or plain bullets.
- Bold scattered through running text → remove nearly all of it.
- Emoji as bullets or decoration (✅ 🚀 💡 📌) → remove.
- Perfectly parallel, exhaustive lists → cut them down to what matters.

**Quotes.** Curly quotes and apostrophes (“ ” ‘ ’) in text going into code, chat or plain-text fields → straight quotes. Leave them in typeset documents. Never edit the wording inside a quotation.

## Step 3: Validate before replying

Compare your rewrite against the original. If any check fails, fix it or undo that edit.

1. **Numbers, dates, units, names:** all present and identical?
2. **Citations, URLs, DOIs, code, quoted text:** exactly unchanged?
3. **Negation:** every "not", "no", "never", "neither" still points the same way?
4. **Certainty:** no hedge silently turned into a certainty?
5. **Attribution:** every claim still credited to the same source or person?
6. **Nothing invented:** no new example, anecdote, "I" experience, source or specific detail?
7. **Leftover tells:** any -ing significance tail, stock opener or closer, recap, run of transitions, reflexive triplet, "not just X but Y", cluster of style words, "serves as" or "boasts", or chatbot formatting?
8. **No new tells:** did you swap dashes for semicolons, "Moreover" for "What's more", or turn every triplet into a pair?
9. **Genre and voice:** read it aloud in your head. Does it sound like good writing *in this genre*, by one specific person (this user, if you had samples), talking to a reader they respect?
10. **Length:** usually 70 to 100% of the original. Cutting 10 to 30% of an AI draft is normal. Don't pad.

For long texts, if a shell is available, save the original and the draft to files and scan them:

```bash
grep -oiE "\b(delve|tapestry|testament|intricate|meticulous|commendable|underscor\w*|pivotal|crucial|realm|landscape|foster|leverage|seamless|robust|comprehensive|nuanced|multifaceted|vibrant|nestled|amidst|palpable|showcas\w*|myriad|plethora|serves as|stands as|boasts|moreover|furthermore|additionally|in conclusion|it'?s important to note|not only|not just|associated with)\b|—" draft.txt | sort | uniq -c | sort -rn

# numbers must match between original and rewrite
diff <(grep -oE "[0-9][0-9.,%$]*" original.txt | sort) <(grep -oE "[0-9][0-9.,%$]*" draft.txt | sort)
```

## Output

- Return only the rewritten text, ready to paste. No "Here's a more human version:" and no closing offer.
- Keep the destination format (an email stays an email, Markdown stays Markdown, wikitext stays wikitext), unless the formatting itself was the problem.
- Add a short edit log after the text, one line per type of change, when the user asked for `explain` or when you made a judgment call they should know about. Examples: you deleted a claim of importance they may want back, or you kept a hedge because the source didn't state the relation.

## Examples

**Academic**
Before: "The results of this study highlight the significant role that feature engineering can play in improving classification performance. Furthermore, it is important to note that the observed improvements demonstrate the broader potential of domain-specific features in machine-learning applications."
After: "Domain-specific features improved classification performance." (Name the features only if the source does.)

**Casual**
Before: "When it comes to getting started with running, it is important to remember that consistency is key. You do not need to run fast or go extremely far. Rather, the goal should be to build a sustainable routine that works for your lifestyle."
After: "Start smaller than you think. You don't need to be fast or go far. Build a routine you'll actually keep, and speed can come later."

**Marketing**
Before: "Our innovative platform empowers teams to unlock seamless collaboration, streamline workflows, and drive meaningful results in today's rapidly evolving business landscape."
After (using only features the source states): "The platform keeps approvals, comments and project status in one workspace, so your team stops chasing updates across email and chat."

**Technical**
Before: "To successfully configure the service, users should first ensure that all required environment variables have been correctly defined. Additionally, it is important to verify that the application has appropriate permissions before proceeding with deployment."
After: "Define the required environment variables, then check the service account's permissions before you deploy."

**Wiki**
Before: "Nestled in the heart of the valley, the town boasts a rich cultural heritage and serves as a testament to the region's enduring legacy, attracting visitors from around the world."
After: "The town is in the X valley." Then add the sourced facts the original had, such as the founding date, population, or what visitors actually come for.

## Background (context, not targets)

- Detectors combine several kinds of signal: token likelihood (perplexity, rank, entropy), probability curvature (DetectGPT, Fast-DetectGPT), cross-model ratios (Binoculars), stylometric features (parts of speech, function words, punctuation, sentence lengths, lexical diversity), neural classifiers, and provenance (watermarks, clipboard metadata, C2PA). Vendors don't publish their full feature sets.
- There is no universal "human score". Each threshold belongs to one detector version. Turnitin doesn't show scores under 20% because false positives are common at that level. OpenAI withdrew its 2023 classifier after it caught only 26% of AI text.
- False positives hit plain, predictable human writing hardest. In 2023, seven detectors flagged over 60% of non-native speakers' TOEFL essays as AI, and later audits still find bias against some groups of writers. Short texts and technical writing are especially unreliable.
- AI-*edited* human text leaves a different, weaker footprint than fully generated text. Surface paraphrasing changes scores but leaves a stylistic fingerprint. What reads as human to people and to style-based classifiers is a consistent, specific personal voice with real content, which is what the steps above aim for. No rewrite guarantees a particular detector result.