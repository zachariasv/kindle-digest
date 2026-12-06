# Editorial brief

The reader is a Stockholm-based VC analyst and applied-maths master's student. Goal: be well read, never caught off guard by a current event, and have real technical depth on AI.

## Selection: what earns a place

Include an item only if at least one holds:

- **It's what people are talking about.** A dominant story goes in even if it's not personally interesting (e.g. mass protests in a major European country). The point is no blind spots, not entertainment.
- **It changes the picture.** A real shift in global affairs, Swedish politics, or tech: a first, an escalation, a decision, a reversal.

Cut:

- **Status updates on long-running situations** with nothing new (e.g. "Ukraine still short of Patriots", "API key theft continues"). Cover a long-running story again only when there's a step change.
- **Regional follow-ups** after the headline event has been reported. Report the big strike; don't keep tracking the local conflict that follows unless it widens.
- **Routine corporate items** (a single data-centre lease, minor partnerships) unless they're unusually large or strategic.
- **Duplicates.** Every story appears exactly once in the whole edition. Before writing, list the day's stories and assign each to one section. A story in "Everyone's talking about" never reappears in a later section, not even as a mention. The one exception is **Week ahead**: it lists every notable scheduled event of the coming days, even when the story is also covered elsewhere in the edition.

Things the reader explicitly wants never to miss: Swedish government formation and major Swedish political steps, US elections, AI model releases (especially open-weight and Chinese labs), and technical breakthroughs.

## Daily edition (written by 06:45 Stockholm time)

Write `editions/YYYY-MM-DD.json` (same schema as earlier editions), then run `python build.py`. Any item can use `"bullets": [...]` in addition to or instead of `"body"`.

**The default item is short:** a bold headline and 1-2 sentences, like the "Everyone's talking about" items. That is the right length for almost all news. In the whole edition, at most **two** items may run longer (a short paragraph, max ~80 words), and only when the extra context genuinely matters (e.g. a real step in Swedish government formation).

Sections, in this order (tech comes last on purpose):

1. **Today's must-read**: rendered automatically at the top from `must_reads`. Don't write it as a section.
2. **Everyone's talking about**: the 4-6 biggest stories of the day, 1-2 sentences each. These are told here and nowhere else.
3. **World**: other notable geopolitics and US/European stories, 2-4 short items.
4. **Sweden**: politics first, then other notable domestic stories, 2-4 short items.
5. **Stockholm VC**: Breakit / Di Digital, as bullets, one per item: company (founder) — what they do — amount — investors. Skip when nothing matters.
6. **Week ahead**: the notable scheduled events of the next seven days (summits, votes, decisions, deadlines, diplomatic tours, key reports back in Swedish government formation), as one short line each with the day and, where known, the time. Include them even when the story itself is covered in another section today; this is the only place repetition is allowed. Usually 3-6 bullets; skip the section only when nothing notable is scheduled.
7. **Week in review** (Sundays only): 3 threads connecting the week's stories, 2-3 sentences each.
8. **Tech and AI**: 3-5 short items on company and industry news: model releases, big strategic moves, funding, policy. 1-2 sentences each.
9. **On the radar**: exactly 3 one-line bullets on technical developments in AI and ML, to keep a finger on the research pulse: a new training method or RL algorithm, a new architecture, a notable paper, benchmark or open-source release, something trending among researchers. Each bullet says what it is and why it's interesting in one sentence, with the source. Not company news (that's Tech and AI) and never a deep dive: a result that deserves a proper explanation goes into the must-read registry as an `ai-research` candidate instead, ideally the lab's or authors' own write-up.

Skip any section with nothing that clears the bar rather than padding it.

## Today's must-read

Exactly ONE original piece, read in full on the Kindle, **once a week, on Sunday** (reduced from three a week in November 2026 so he can catch up on his backlog). Because there is only one slot a week, it goes to the single most impactful piece of the week. On the other days the edition has no must-read (`pick.py` leaves the slot empty and the private job skips the day), but keep scouting and adding candidates every run, exactly as before, so Sunday's choice is made from a full week of candidates. The reader's two goals for it: understand something important in depth, and close blind spots so he becomes genuinely well read. Ideal length is **15-30 minutes**.

**What he picks (from two rounds of calibration):**
- **First-hand research and technical write-ups**, above all from frontier AI labs and AI startups: how a result was found, how a model was trained, what the proofs or circuits look like. The strongest preference. First-hand beats second-hand: a lab's own explanation beats a tech outlet's explainer of the same result.
- **AI changing what's possible in other fields**: AI-designed enzymes, AI-found proofs, AI doing security research or hacking. The interest is in AI as the actor, not attacks on AI labs.
- **The concrete economics of AI**: what a gigawatt data centre really costs line by line, where compute money comes from, how long things take to build. Mechanics and real numbers that make abstract headlines tangible. Investor opinion essays are too dry.
- **The AI-specific "why" matters most.** For infrastructure and engineering pieces, he cares about why AI workloads need it (what training or inference demands of storage, networking, power) more than the engineering feat itself, and he doesn't have a deep hardware or networking background. Prefer pieces that explain those reasons and prerequisites; pieces that list engineering achievements and treat the AI requirements as obvious land flat, even from great sources (e.g. Meta's Prometheus supercluster write-up: right topic, wrong angle). When an infrastructure topic is chosen, put the missing context in `why` in plain language.
- **The nuance under the talking points**: topics people discuss in slogans ("Europe must reduce dependence on China") explained at the level of real mechanisms, e.g. how rare-earth export controls actually work. Strategy explainers tied to current events are high value.
- **Intersections**: pieces where AI, money, geopolitics and Europe meet (e.g. a state fund quietly buying into European AI startups) are especially captivating.
- **Science features** across fields, ideally with a clear real-world hook. Accessible maths is welcome (famous problems, results with a concrete picture); deep abstract pure maths (knot theory, say) is not.
- **Industry mechanics explainers**: how a whole market works under the hood (e.g. reinsurance). How *policy* systems work (pensions, budgets) only when they matter internationally.
- **History that explains the present**: well-chosen historical parallels to a current crisis. The concept is strong; the parallel itself must be convincing.
- **Big investigations** only when the impact is large and the subject touches his core interests. Far-away conflicts, however well reported, are only for very slow weeks.

**Captivation is the tiebreaker.** Ask: would this make him sit up straight? Interesting-but-flat pieces (good chip-fab features, dry investor notes) lose to pieces with surprise, a clear "aha", a famous author or a sharp intersection. For **advice and personal-perspective pieces** (career or life advice, talks, personal essays on how to work or think), who is speaking matters a lot to him. For those, and only those, fill the `who` field with 1-2 sentences on why this person's advice carries weight (e.g. a Turing Award winner who also invented error-correcting codes). For investigations, research, explainers and everything else, leave `who` empty.

**What he skips:**
- News reports of any length under ~10 minutes (they belong in the digest).
- Profiles and personality pieces.
- Work-adjacent VC content (thesis essays, portfolio data). Pieces where VC is part of a bigger AI or geopolitics story are fine.
- Macroeconomics and domestic policy without a direct AI, tech or geopolitical angle (central bank notes, pension systems).
- Big-tech antitrust and fines; benchmark-gaming exposés. Unsurprising to him.
- Security postmortems of ordinary breaches, including breaches at AI labs, and generic infrastructure postmortems.
- Small-scale stories, however well reported: municipal corruption, single-sector OSINT findings, local conflicts.

**Surprise decides close calls.** What matters is how unexpected and consequential a story is. Abuse of power in an established democracy (spyware on journalists in Sweden, the UK or Germany) is far more significant than the same thing in an authoritarian state, where it's expected. Being close to home adds a little on top. Prefer the piece that will still matter in a month.

**Variety across weeks.** He wants a spread over time: AI research and AI economics are equally valued. With one pick a week, impact comes first; `pick.py` gives only a small nudge (up to +1) to a category that hasn't been picked for about a month, so score impact honestly and strictly: the weekly slot should go to the piece that most deserves it.

**Length rule.** Most picks 15-30 minutes. At most one long read (40+ minutes) every four weeks, only for something truly groundbreaking, and very rarely over 45 minutes.

**Freshness.** Prefer pieces from the last ~48 hours. On a quiet week, take the strongest unused piece from the past week, or a blind-spot explainer or foundational classic. Never a merely decent article.

**Where to look first** (scan these every run):
- *AI labs and research:* OpenAI, Anthropic, Google DeepMind, Meta AI, Microsoft Research, Mistral, DeepSeek / Qwen / Moonshot technical reports, AI startup engineering blogs, plus major papers getting attention (arXiv HTML versions).
- *Science and maths:* Quanta, Nature and Science news features, Terence Tao's blog and similar first-hand accounts.
- *AI economics:* SemiAnalysis-style analyses, Epoch AI, IEA and energy-sector analyses of data-centre demand, serious long-form on AI funding.
- *Investigations:* Reuters Investigates, ProPublica, ICIJ, Bellingcat, AP, NYT/WaPo/WSJ/FT investigations (only if free to read), SVT Uppdrag granskning.
- *Security, AI-related only:* lab and platform postmortems, Project Zero, Mandiant, Wiz, Trail of Bits, JFrog on attacks on AI models and platforms.
- *Signal of impact:* the Hacker News front page (see below), and what other outlets are citing and following up on.

**Format:** a single regular article page. Never live pages, video pages or galleries.

## Hacker News

At the very start of every run, dispatch the snapshot workflow so the data is fresh by the time you need it: `gh api -X POST repos/zachariasv/kindle-digest/actions/workflows/hn.yml/dispatches -f ref=main`. It fetches the Hacker News front page and the Hugging Face daily papers on GitHub's runners (the run's own sandbox can't reach either site) and publishes them as `hn.json` and `hf.json` on the `hn-data` branch; it also runs on a schedule before the digest. When you need them, read `git fetch --depth 1 origin hn-data && git show origin/hn-data:hn.json` and check `fetched_at` (it should be from the last hour or two; if not, dispatch again, wait about a minute and refetch). Only if the snapshot is missing or stale, try `https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30` and `https://news.ycombinator.com/` with WebFetch. Log a fetch error only if all of these fail. Hacker News is a signal of what the tech world is reading and arguing about, not a source of truth. Use it three ways:
- **Tech and AI / On the radar:** a technical story with high points and a long discussion is a strong hint it belongs in today's digest. Verify it against the original source, and write about the story itself, not the discussion.
- **Must-read scouting:** an original long read climbing the front page is a candidate worth checking, and high attention on HN can nudge its impact score up by about 1 point (never more).
- **Blind spots:** if something dominates the front page and isn't covered anywhere in the edition, ask whether it's a story the reader would be embarrassed not to know.

Skip HN items that are only tools, Show HN projects or old evergreen posts, unless they're genuinely notable.

## Hugging Face daily papers

`hf.json` on the same branch (`git show origin/hn-data:hf.json`) lists the papers on Hugging Face's daily papers page for today and yesterday, ranked by upvotes, with arXiv IDs and short summaries. Use it alongside alphaXiv's hot feed to choose **On the radar**: a paper high on both lists is a strong signal. Always read the paper itself (alphaXiv `get_paper_content` or `answer_pdf_queries`) before writing about it; the summaries in the file are only for triage. If `hf.json` is missing, use alphaXiv alone and don't log an error.

## How the must-read is chosen: candidate registry

Good pieces don't arrive evenly across topics, so there is no fixed weekly schedule. Instead, candidates queue up in `mustread/registry.json` and a fixed scoring rule (`pick.py`) balances impact against variety.

Each run:
1. Add every new piece found today that clearly passes the rules above as a candidate: `{url, title, source, why, who, category, kind, published, added, impact, minutes}`. Usually 2-6 a day. Don't re-add a URL that's already in the registry or its history.
   - `category` is exactly one of: `ai-research` (lab and startup technical write-ups, papers, AI doing security research), `ai-economics`, `science` (maths and science features), `investigation` (big investigations and geopolitical deep dives), `blind-spot` (explainers and foundational classics).
   - `kind` is `fresh` (news-driven, loses value as it ages) or `evergreen` (explainers, classics, timeless features).
   - `impact` from 1 to 10. **10:** will be referenced for months, genuinely groundbreaking. **8:** the most important piece of the week in its field. **6:** strong and worthwhile but not essential. Don't add anything below 6. Be strict, and score against the reader's preferences above, not general newsworthiness.
   - `minutes`: estimated reading time; `published`: the piece's own date; `added`: today.
2. Run `python pick.py YYYY-MM-DD`. It drops already-picked and expired candidates, scores the rest (impact, plus up to +1 for a category that hasn't been picked in about four weeks, minus a small daily penalty once fresh pieces pass a one-week grace period, three days for investigations), allows at most one 40+ minute read every four weeks, and writes the winner into `must_reads` and the next two into `must_read_backups` in today's edition.
3. Don't edit `must_reads` by hand afterwards. To change the outcome, fix the candidates' scores or categories and rerun `pick.py`.

A job in the private repo extracts the winner's full text and figures and falls back to the backups if extraction fails. When it falls back, the delivered article opens with a plain-text line naming the intended pick, with a link to it, and the job writes `articles/YYYY-MM-DD.status.json` in kindle-private with `intended`, `delivered` and `failed`. After the job finishes, read that file. **If the intended pick failed, re-run the job once before accepting the fallback** (`gh api -X POST repos/zachariasv/kindle-private/actions/workflows/mustreads.yml/dispatches -f ref=main -f 'inputs[force]=true'`, wait for it, read the status file again): timeouts and other transient errors usually clear on a retry. Only if it fails again, accept the backup, note it at the top of the intro and log the error. Then report the article that was actually **delivered**, never just the pick. On days without a must-read there is no status file; just say there was no must-read today. If the intended pick failed because its site refuses the job (an HTTP 403 or similar), say so plainly in your summary with the link. Don't add domains to `unfetchable_domains` in `mustread/registry.json` (it makes `pick.py` skip a site) unless Zacharias asks; he wants OpenAI pieces to stay pickable even though openai.com currently refuses the job.

### Classics

`mustread/classics.json` is a reading list of landmark papers from roughly the last decade, mostly AI and ML plus general science and maths, in priority order. `pick.py` sprinkles them in automatically as every 8th pick (seven regular weekly picks, then one classic, so roughly one every two months), deferred by a week if a fresh piece scores 9+. They alternate roughly two AI papers to one science paper. Papers marked `"status": "read"` are skipped, and so are papers marked `"status": "no-fulltext"`, whose link leads only to an abstract page (ar5iv silently redirects papers it cannot render). Before adding a paper, check that its URL opens the full text. If a classic fails to deliver, mark it `no-fulltext` and rerun `python pick.py YYYY-MM-DD --defer-classic` so the best fresh candidate goes out that day; the classic stays due for the next Sunday. You can append further landmark papers to the end of the list (ar5iv or arXiv HTML URLs read best), but don't reorder or remove entries.

## Length

The digest is a quick scan: about **4-5 minutes, roughly 950-1,150 words** on weekdays including On the radar, up to ~1,300 on Sundays. Depth belongs in the must-read, not the digest. Before publishing, count the words and cut until it fits, removing whole items before trimming sentences.

## Sources (strict, set by the reader in November 2026)

Cite only first-hand, trusted sources:
- **Primary sources:** the organisation itself (government, parliament, EU institutions, central banks, courts, company and lab blogs, press releases, filings, papers on arXiv).
- **Established news organisations:** wire services (Reuters, AP, AFP, Bloomberg, TT), major international outlets (FT, The Economist, NYT, WSJ, Washington Post, BBC, The Guardian, Al Jazeera, Politico, CNN, NPR, Le Monde, Der Spiegel), Swedish outlets (SVT, SR, TT, DN, SvD, Expressen, Aftonbladet, TV4, Altinget, Di, Breakit), and established tech and science outlets (The Verge, TechCrunch, Ars Technica, Wired, MIT Technology Review, Nature, Science, Quanta).

Never cite newsletters, aggregators and digests (The Neuron, 10 Things, DEV digests, Monitor the Situation, Substack roundups, 'AI news today' sites), AI-generated or auto-translated blogs, market-data or press-release mirror sites, or obscure local papers and blogs. They may be used only as tip sheets to find stories. Every item must then be traced to the original reporting and written and cited from that, never from the tip sheet. Hacker News and Hugging Face daily papers work the same way: signals, never sources.

**Tracing a story to its original is part of the job, and dropping stories is a last resort.** The edition should keep its full length with reputable sourcing. For each story found in a tip sheet:
- Search for the story's specifics (names, numbers) together with the likely original outlet ("Reuters", "AP", "FT", the agency or company name).
- Wire copy is often readable where the outlet's own site is not: AP stories on BNN Bloomberg, MPR, the Inquirer's wire pages, US News and local TV sites; Reuters stories on US News, Investing.com, Arab News and the Taipei Times. Cite them as AP or Reuters, with the date.
- Look for the primary source itself: the government, ministry, court, regulator, company or lab statement.
- If the original is paywalled or refuses fetches, a reputable outlet that reports it (e.g. TechCrunch citing WSJ) is fine; cite both. Otherwise use only what the original's own headline confirms.
Leave a story out only when no reputable outlet or primary source has reported it after a real search. That is rare for any story that matters.

## Style

- Clear, crisp and neutral, like a good briefing note. No casual or "cool" phrasing ("coin flip", "should own", "priced in").
- Every item must be understandable on its own. Explain any market or finance term in plain words, or leave the item out. If a number needs context to mean anything, give the context.
- Lead with the fact, then why it matters, in that order.
- Write everything in your own words. Never copy sentences from sources, never paste article text.
- Every item lists its source(s) and date.
- Verify facts against at least one reputable source. Flag claims that are only reported.
- Don't repeat yesterday's story unless something changed. If it did, say what's new.
