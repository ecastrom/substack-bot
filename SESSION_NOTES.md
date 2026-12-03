# SESSION_NOTES.md — Substack essays

**Last update:** 2026-12-02 ("¿Predecir o comprender?" PUBLISHED on Substack)

## Project state

- **Active work:** drafting and reviewing Substack essays.
- **Substack-bot codebase:** ABANDONED.
- **Drafts location:** `Substack essays/`
- **Style guide:** `Substack essays/STYLE_GUIDE.md` (2026-10-29), derived from the published posts; use it for drafting and review.
- **Three essays exist:**
  - `my-favorite-coworker-complains-a-lot.md` — published; reference voice.
  - `who-can-stop-whom.md` — full rewrite 2026-05-15; awaiting review.
  - `los-mercados-que-nos-negamos-a-tener.md` — Spanish essay on repugnant markets and surrogacy. **Published 2026-11-14**: https://edgarcastrom.substack.com/p/los-mercados-que-nos-negamos-a-tener. Repo file matches the published text (the post also has a Substack subscribe button). Footnote 12 verified and corrected on the web version and here on 2026-11-14 (Coahuila art. 491 was repealed in 2015; see CHANGELOG Session 7); the email went out with the old text. Review history in `los-mercados-REVIEW.md`.
- **Cross-conversation memory:** `~/.claude/projects/C--Users-L03574200-Documents-GitHub-substack-bot/memory/`

---

## Draft in progress: "Why Do Economics Experiments Need Incentives?" (2026-11-22)

- **File:** `Substack essays/why-do-economics-experiments-need-incentives.md`. English, ~2,150 words, 6 headers, 19 footnotes (draft 3). Draft 2 (reframed around the title question, 2026-11-22), not published, not committed.
- **Popper section added 2026-11-22 at Edgar's request** ("A test that cannot fail", placed after the concessions). Argument: every experiment rests on auxiliary assumptions (understood, cared, tried); a slope makes "they did not care enough" testable (Enke et al. tested it and it failed); under a flat payoff that assumption is invoked after the fact and only for nulls, so both outcomes have a reading and the design forbids nothing. Footnote states that Smith (2002) is himself less Popperian. Sources: Popper, *Logic of Scientific Discovery*, sections 19–20 (section numbers and the rule on auxiliary hypotheses are from memory plus a secondary summary, **check against the book**); Smith 2002, *Experimental Economics* 5(2), DOI confirmed in Crossref, content confirmed only from a search summary of the abstract. This adds a second named frame next to Smith's; the style guide prefers one.
- **Draft 2 structure (Edgar approved the plan 2026-11-22):** the essay answers the title question. Subtitle: "Because without them the treatment is a breath strong enough to put out a candle, blown against the wind." Opening (Monopoly, the weak answer "people must be paid to take it seriously", the better answer) -> The slope, not the currency -> What a slope buys (control, effort) -> A test that can fail (Popper; Enke et al. as the dial turned) -> Blowing against the wind -> The best case against the rule -> A rule about slopes. The claim is stated early as narrower than "results change when you pay".
- **Recent literature added in draft 2 (abstracts read in Crossref):** Fehr, Senn, Epper and Henkel 2026, *Experimental Economics*, registered report (hypothetical stakes: little effect on modal choices and types; overestimation and less precision in structural estimates). Brañas-Garza, Espín and Jorrat 2026, *IJGT* 55(1), art. 27 (hypothetical dictator choices LESS dispersed, clustered at equal split; more selfish with real 5 pounds; many participants under hypothetical instructions still expected payment). Ahles, Palma and Drichoutis 2024, *AJAE* 106(4) (paying 10 % or 1 % of participants gives bids indistinguishable from paying all; all lower than hypothetical). Found but not used: Grewenig et al. 2022, *J. Econometrics* 231(1); a call for a special issue of *Experimental Economics* on incentivization (seen only in a search result; could be a hook, verify first).
- **Lab-versus-field section added 2026-11-22 at Edgar's request** ("What randomization cannot do", after the wind section; essay now has 7 headers, one over the style guide's 4-6). Argument (Edgar's): lab economists get credibility from control, field economists from randomization; randomization does the heavy lifting for causality but the outcome is still exposed to the environment, here social desirability. Case: Paler, "Keeping the Public Purse", *APSR* 107(4), **2013** (Edgar remembered it as 2020; Crossref and the PDF say 2013). **Read in the primary PDF** (author's site copy): p. 714 (surveys costless and subject to social desirability bias; postcard as revealed-preference measure; about a 10-minute walk to the mailbox), Table 2 (tax treatment: +0.05 on "willing to monitor the budget", RI p = 0.003; postcard turnout 0.00, p = 0.883; sanctioning 0.01 n.s.), p. 716 (78 % returned postcards; fn. 24: 99 % in each group said they planned to vote), p. 717 and Figs. 3-4 (information treatment: +43/+45 points "doing worse than expected"; postcard participation +3/0), p. 720 (tax raised postcard sanctioning by 6 points in the low-information arm, p = 0.041). Precision on Edgar's claim: the paper does not test the costly measure against the costless one; they measure different things and tell different stories. The footnote says this.
- **Harrison (1989) flat-maximum argument removed 2026-11-22 at Edgar's request** (paragraph and footnote). Its closing sentence, the question of how much a participant gives up by choosing otherwise, was kept in the previous paragraph. The Harrison items in the secondary-verified list below no longer apply.
- **Vocabulary rule (Edgar, 2026-11-22, emphatic): no "slope", "gradient", "steepness", "dial" or "flat-payoff" language.** That framing was mine and he rejected it. Use his terms: incentives, non-incentivized, choices that change (or do not change) payoffs. Section headers are now: Paying is not the same as incentivizing / What incentives buy / A test that can fail / Blowing against the wind / What randomization cannot do / The best case against the rule / What the rule should ask for. Earlier notes in this file that mention "slope" describe superseded drafts.
- **DRAFT 3 (2026-11-22) supersedes everything above about structure.** Edgar said the position did not read and corrected my framing. His position, now stated flatly in the opening: a non-incentivized design cannot test a hypothesis about what people choose, and random assignment does not rescue it. His three corrections, all built in:
  1. **Imaginary payments are still payments.** Hypothetical stakes, points, beads and Monopoly money all give the participant a payoff structure. So the real-versus-hypothetical literature (Holt and Laury, Hackethal, Brañas-Garza, Fehr, Gneezy's review) is evidence about *currency*, and does not speak to the truly non-incentivized design, where the answer changes nothing at all (stated attitudes, stated support, stated willingness).
  2. **Beliefs versus choices.** That incentives matter little for belief elicitation (Danz et al.) is a different claim from incentives not mattering for choice.
  3. **Truly non-incentivized designs are rare in economics**, which is why the case is Paler, a political science paper (*APSR* 2013). The essay says so.
  - Structure: opening with the position -> Three designs where we usually see two -> What incentives buy -> A test that can fail -> Blowing against the wind -> What randomization cannot do -> What the answer has to cost. 6 headers, 19 footnotes, ~2,150 words.
  - Removed in draft 3: the "narrower claim" paragraph, the separate "best case against the rule" section, the paragraph undercutting Monopoly money, "I accept these results", the "what I ask is modest" list; footnotes Murphy et al. and Camerer and Hogarth. The one concession left is that imaginary payments are a weaker currency (Smith 1976 quotation; Fehr).
  - My own flag for Edgar: under Smith's saliency precept a purely hypothetical choice is arguably not salient (no real claim on the reward). The essay handles this by saying the second design meets the condition "in a weakened form" and citing Smith 1976 on role-playing instructions. A referee may still push on it.
- **CURRENT VERSION (2026-11-22, end of session): `Substack essays/why-do-we-need-incentives-in-economic-experiments.md`.** Edgar did not like my drafts ("overall, I don't like it") and pasted his own version, titled "Why Do We Need Incentives in Economic Experiments?" (7 numbered sections plus conclusion, corruption/reelection as the running example, reference list). He asked me to "simply improve it a bit" and said "we don't need to cite 20 authors to make a convincing point". **Rules for this essay from here on: his text is the base; touch it lightly; no added literature beyond the five references; add rigor only as specific facts from papers already cited.** My draft 3 (`why-do-economics-experiments-need-incentives.md`) was deleted on his instruction on 2026-11-22; it was never committed. Notes above that refer to that file describe superseded drafts.
  - My additions to his text, all short: (1) sec. 1, Smith's caveat with the 1976 quotation, and three sentences on hypothetical stakes ("imaginary payments are still payments", his point); (2) sec. 3, one sentence with his candle image; (3) sec. 5, two sentences citing Levitt and List (2007), which was in his reference list but uncited; (4) sec. 6, one sentence citing Harrison and List (2004), also uncited before, and Paler's specifics read from the paper (1,863 citizens, ten-minute walk, +5 points on stated willingness to monitor, about 78 % postcard return with no treatment difference, 99 % said they planned to vote); (5) Popper (1959) added to the reference list; DOIs put on the references.
  - Not changed: his structure, his examples, his conclusion, and his many "is not X. It is Y" sentences, although STYLE_GUIDE sec. 11 bans that shape. Flagged to him; his call.
  - Still to check against originals: the Smith 1976 quotation (confirmed only via Gneezy 2026); the Levitt and List characterization (scrutiny, context, stakes) is from memory.
- **Three distinctions Edgar says I kept confusing (2026-11-22). Keep them straight in this essay:**
  1. **Compensated** = paid for taking part, whatever the participant does (show-up fee, flat completion fee).
  2. **Incentivized** = what the participant chooses changes an outcome they care about, in money or not (Monopoly is incentivized and not compensated; a flat-fee survey is compensated and not incentivized). Hypothetical stakes still give a payoff structure, so real-versus-hypothetical evidence is about the currency.
  3. **Choice versus elicitation.** Observing a choice is different from eliciting a belief or attitude. Evidence that incentives add little (or distort) in belief elicitation does not carry over to choice.
  - Caveats added to his version on his instruction ("add few caveats, like before"): the three terms defined in sec. 1; real-versus-hypothetical literature as a caveat about currency (Fehr et al. 2026); choice versus elicitation in sec. 2 (Danz et al. 2022); two caveats on Paler in sec. 6 (measures differ and are not tested against each other; postcard responded by 6 points in the no-information arm); incentives are not sufficient by their mere presence in sec. 7. References now seven. Also softened the candle sentence in sec. 3 ("little next to the wind"), which he found too strong.
- **Popper citations added 2026-11-22 (Edgar: "you can add Popper citations").** Sec. 4 now cites Popper 1959 section 6 (falsifiability as demarcation), Popper 1959 sections 19-20 (auxiliary assumptions; new short paragraph applying the rule to "participants were not paying attention"), and Popper 1963 *Conjectures and Refutations* for "severe test". **All section numbers and the attribution of severity to the 1963 book are from memory; check against the books before publishing.** References now eight.
- **Section 6 renamed** "Why are field experiments different?" and **section 4 example changed** (both 2026-11-22, Edgar): the Popper example is now the theory that paying taxes makes citizens hold government to account while windfalls do not, replacing the corruption-tolerance theory. I added one two-sentence paragraph saying the prediction is about a costly decision, so the argument still follows. Sections 2 and 3 still use the corrupt-politician example.
- **Independent review of section 4 (2026-11-22), fixes applied with Edgar's approval:** (1) "perfectly compatible with the theory" was wrong for the taxes theory (it predicts a difference); now: not falsified because the theory makes no prediction about free talk, and a difference would not count for much either; (2) added that the costly-decision scope condition is stated in advance and testable by varying the cost; (3) "no way to test" inattention softened to "few ways to check"; (4) "empirically meaningful" changed to "empirical, in his sense" (Popper rejected falsifiability as a criterion of meaning); auxiliary-assumption rule now cited to section 20 (confirmed by the reviewer in a secondary source quoting pp. 82-83). Not applied: changing "decisive falsification tests" to "severe tests". **Added to sec. 6 on 2026-11-22 with Edgar's approval (one paragraph, "opposite verdicts"):** in Paler's data the costless survey item moved (+5 points) and the costly postcard showed no main effect, so by section 4's logic the more severe test went against the taxes theory except in the no-information arm; the essay reports the numbers but does not draw this. Unanswered objection: a small lab cost is not the real cost of accountability (partly answered in sec. 5). Still unverified: Popper section 6 for demarcation; location of "severe test" (1963 ch. 10; LSD ch. 10 is earlier).
- **Sec. 6, CORRECTED 2026-11-22.** I misread Edgar: the 'simulated tax as imaginary money' paragraph below was my reading and has been removed. His actual point, now in the essay: in the field a question about a real decision carries the real incentives with it (ask people in Monterrey whether they would re-elect their mayor and they answer with the actual decision in mind, even though nothing is realized); the same question in the lab carries none of that, so the researcher must create the environment. He named Samuel García and called him mayor; from my memory García is governor of Nuevo León, and Mexican governors cannot be re-elected, so the essay says 'their mayor' without a name. Flagged to Edgar; confirm before naming anyone. Superseded note follows. **Sec. 6, imaginary-money point added 2026-11-22 (my misreading, removed):** Paler's design is like playing with imaginary money while people still face real incentives, and that does not translate to the lab. Facts used, all read in the paper: the tax was simulated on a game board and participants in both conditions kept 10,000 rupiah (p. 711, fn. 11); 93 % of households had paid at least one tax in the previous 12 months (fn. 17); the campaign ran in the three months before district head elections (p. 716).
- **Edgar, 2026-11-22: "you can be more concise, you add details of the paper that we don't need."** Sec. 6 trimmed: no sample size, no walking time, no percentages; three short paragraphs say the postcard was costly, the survey was free, the two gave opposite verdicts, with a one-sentence caveat. Do not re-add paper details. Applies to my chat replies too: shorter.
- **Substack draft created 2026-11-22, NOT published:** https://edgarcastrom.substack.com/publish/post/226096132 (draft id 226096132). Edgar said "post it on my substack". Body checked block by block against the repo file (110 blocks, identical text; 8 links, 8 italics; level-4 headings; references as plain paragraphs; no subtitle). Publishing is on hold for the header photo: Edgar sent a product photo of a Monopoly set taken from a Google image search and said "use this foto". I did not use it: it is a retailer's product photograph (copyright), and I do not have the file. Offered a free stock photo from Substack's own library instead, or he adds his photo himself in the editor. Publish (everyone, email) once he decides.
- **PUBLISHED 2026-11-22 (20:30 UTC): https://edgarcastrom.substack.com/p/why-do-we-need-incentives-in-economic** (post id 226096132; everyone; email and web), on Edgar's explicit "Yes, publish". Header: stock photo "Playing Monopoly board game" by Maria Lin Kim on Unsplash, from Substack's library, with its credit line (Edgar chose "free stock photo" over the product photo he had sent). Substack added two subscribe buttons (after the second paragraph and at the end), accepted as in earlier posts. No subtitle. Published text = repo file `Substack essays/why-do-we-need-incentives-in-economic-experiments.md` (110 text blocks checked before publishing; same count after). The photo and buttons exist only in the Substack post. Went out with three items not checked against the originals: the Smith 1976 quotation (confirmed via Gneezy 2026), Popper section 6 / location of "severe test", and the one-line description of Levitt and List 2007 (search summaries support scrutiny and stakes). If any proves wrong, the web version can be corrected; the email cannot.
- **Audience (Edgar):** economists, especially experimental economists.
- **Thesis (Edgar's):** "non-incentivized" means the payoff is flat in the choice, which is different from "unpaid" (beads, points, Monopoly money still give a slope). A flat-payoff experiment still has a treatment, but it is like blowing against the wind: the breath has the force that puts out a candle, and it cannot beat the wind (Edgar corrected my first reading, which had a candle standing in the wind; there is no candle outdoors, the candle only measures the breath). Edgar corrected an earlier, stronger wording ("nothing the experimenter designed is driving the choice" is too strong); the candle image is his and is the spine.
- **Frame:** Vernon Smith, induced value theory (1976) and the precepts (1982). Opposing view engaged in full: Gneezy (2026, JEBO).
- **Open items for Edgar:**
  1. Opening scene: Edgar confirmed the Monopoly table on 2026-11-22 ("Keep Monopoly"). Closed.
  2. No personal stake in the close yet (his own experiments, classroom games, budget limits). Add if he wants.
  3. Named target: the essay criticizes the practice generically (vignette studies with flat fees). **Decided by Edgar 2026-11-22: keep it general.** The essay grew out of a disagreement with a coworker who proposed a non-incentivized framing design on the natural resource curse; Edgar does not want the essay to be specific to him. Do not write the coworker, his project, or the resource-curse design into the essay.
- **Verification status of sources (Maxim 5):**
  - Metadata of all 16 references checked against Crossref or publisher/RePEc pages (authors, year, journal, volume, pages, DOI). Smith 1976, Smith 1982, Harrison 1989, Cox-Smith-Walker 1992 have no DOI (AER pre-DOI); Smith 1976 has a JSTOR stable link.
  - Findings read in the source abstract: Smith and Walker 1993 (31 studies, variance), Camerer and Hogarth 1999 (74 experiments, modal result), Enke et al. (1,236, 100x, 40 %), Hackethal et al. (working-paper abstract), Brañas-Garza et al. (N = 2,038, 0.18 SD), Falk et al. 2023 (item selection), Danz et al. 2022, de Quidt et al. 2018 (0.13 SD).
  - **Verified only through a secondary source, not the primary text:** Holt and Laury 2002 scale factors 20/50/90 and the hypothetical result (from Gneezy 2026, sec. 5.3.2); Smith 1976 "weak, erratic…" quotation (from Gneezy 2026, sec. 5.1); Smith 1982 precept names and "show-up fee is not salient" (from P.J. Healy's lecture slides); Harrison 1989 result in expected-payoff space and the Cox-Smith-Walker reply (search summaries of RePEc and a paper citing them); Murphy et al. 2005 figures 28 / 83 / 1.35 (from Gneezy 2026, sec. 5.6); Hertwig and Ortmann 2001 remark on publication (quoted in Gneezy 2026, p. 2, as 2001 p. 390); "more than a month's income" in Enke et al. (search summary and Gneezy). Check these against the PDFs before publishing.
  - Note: Gneezy (2026) describes Smith 1976 as stressing "monotonicity, salience and dominance"; Smith 1982 uses nonsatiation, saliency, dominance, privacy, parallelism. Both labelings are in use.

---

## Essay: "¿Predecir o comprender? Sobre el propósito de la ciencia económica" (2026-12-02)

- **File:** `Substack essays/predecir-o-comprender.md`. Edgar's text, unchanged (reply to Stan Maldonado's Substack notes). Only additions: markdown headings, italics on titles, and Knetsch 2021 completed to 78(4), 615–633 (checked in Crossref, DOI 10.1007/s10640-021-00546-0).
- **Substack draft created 2026-12-02, NOT published:** https://edgarcastrom.substack.com/publish/post/227614575. Body = repo file (86 blocks checked one by one; 5 links, 12 italics; level-4 headings; references as plain paragraphs). Fields filled by me: subtitle (Edgar's own closing line: "Si mañana una máquina puede decirme qué va a suceder en la economía, todavía querré saber por qué."), SEO title and description. No header photo.
- **PUBLISHED 2026-12-03 02:54 UTC (2026-12-02 local): https://edgarcastrom.substack.com/p/predecir-o-comprender-sobre-el-proposito** (post id 227614575; everyone; email and web), on Edgar's explicit "Yes, publish". Substack added two subscribe buttons (accepted, as in earlier posts). Published text = repo file (86 text blocks, same count after publishing). No header photo. Post language left as "en" (the API ignored my change to "es").
- **Web version updated 2026-12-02 (no new email), Edgar approved:** Lucas critique attributed (Friedman's critique as a version of it), Phelps credited + Phelps 1967 in readings, falling-bodies analogy credited to Friedman 1953. Repo file matches. The email carries the original text. Second update the same day: observational-equivalence point credited to Sargent (1976), + Lucas pointer; Sargent 1976 in readings. Repo file matches. Third update: Edgar does not present himself as a behavioral economist (new AP, 2026); toned-down passages on Rubinstein, Friedman and "el conocimiento científico"; Smith 1976 and Bernheim-Rangel 2009 cited in text. Repo file matches. Rule for his essays: he should not sound grandiose or claim a field he has not contributed to. Fourth update: header photo (Friedman 1976, Eddie Adams, PD-US-no notice, Wikimedia Commons; also social image); Friedman paragraph made fair to Friedman (critique aimed at an instrumentalist reading, not at him). Later the same day: section rewritten as "Mi problema con el instrumentalismo" (Edgar's point: a bad explanation predicts but misleads), and the Phillips curve section removed (Edgar is not a macro person); Lucas cited once, in the Sargent paragraph. Repo file matches the web version. English translation `Substack essays/predict-or-understand.md` (reviewed by a fresh agent; 18 fixes applied) PUBLISHED WEB ONLY 2026-12-03: https://edgarcastrom.substack.com/p/predict-or-understand-on-the-purpose (id 227631019). Any future change to the Spanish text should be mirrored in the English post. Edgar asked on 2026-12-03 to make the GitHub repo private; GitHub required his own sudo confirmation.

---

## Current essay: "Who can stop whom?"

- **Title:** Who can stop whom?
- **Subtitle:** *Why the stupidest moment to weaken separation of powers is when you like the president.* *(updated to make the topic explicit and align with the central thesis)*
- **Filename:** `who-can-stop-whom.md`
- **Length:** approximately 2,900 words.
- **Status:** Full structural rewrite delivered 2026-05-15. Awaiting Edgar's review and fact-verification.

---

## Structure of the rewrite (the spine)

The central thesis is now load-bearing throughout: **separation of powers is the architecture that makes power fight power; it is the loser's protection against a winning majority, and the worst time to weaken it is precisely when you like the people in power.**

Sections in order:

1. **Open — Peruvian lunch (personal anchor).** Establishes the cast and the February 2026 impeachment-as-theater story. Closes with the framing question: *who can stop whom?*
2. **The loser's power.** Scalia on rights-on-paper; the most-important-democratic-institution-is-the-loser's-power thesis; the five "Congress / Courts / Central banks / Local governments / Opposition" beats; explicit introduction of Scalia's *"love the gridlock"* as a load-bearing image.
3. **Today's shortcut, tomorrow's environment.** Generational frame (Edgar at 36, Great Moderation, Colombia without hyperinflation); Levitsky-Ziblatt attribution for the 21st-century-democracies-die-slowly thesis; the four "if firms / judges / legislators / citizens learn..." beats; closes with *"the stupidest moment to weaken constraints is when you like the president."*
4. **Mexico — when no one can be stopped.** Edgar's regression-to-the-mean historical sweep (71 yrs PRI, revolution, Porfiriato, unstable republic, two wars, two failed monarchies); the old PRI logic; Morena as resurrected PRI in redistributive costume.
5. **American exceptionalism, shattered.** Acknowledges American institutional strengths, then the concrete post-Jan-2025 deterioration list (pardons, IEEPA tariffs, Fed pressure, DOJ, judges). Constitutional opportunism. *Separation of letterhead.*
6. **Peru, again — the case for dysfunction.** The original hostage-taking / demolition-crew framing, then Edgar's reframe: maybe Peru's gridlock is doing useful selective work after all. Scalia's *love the gridlock* paid off. Bridge to Mexico via the "too much power vs. too little stability" couplet.
7. **Colombia — more complicated than it looks.** Edgar's clientelism / *gobernabilidad* / Robinson paragraph; the BanRep / 1991-constitution paragraph; Petro's reaction; Cepeda + the constituent assembly with El País and La Silla Vacía sources.
8. **Hope, but not cheap hope.** Hungary April 2026 as counterexample; *losing possible* as the key phrase.
9. **The architecture that makes power fight power.** Closes with the love-separation-of-powers-in-the-moments-it-frustrates-you move, the warning against confusing victory with ownership, Scalia's uncomfortable point, the return to the Peruvian lunch, and the final closer: *"Rights on paper are easy. The hard part is keeping someone strong enough to say no, and honest about when to say it."*

---

## Material from prior drafts that was kept verbatim (or near-verbatim)

- The Peruvian-lunch opener
- The five-things-must-still-matter list (loser's power)
- The four if-X-learn beats (firms, judges, legislators, citizens)
- "Today's shortcut becomes tomorrow's institutional environment."
- "Everyone learns where power lives. Everyone adapts."
- "The stupidest moment to weaken constraints is when you like the president."
- The Mexico section's PRI body paragraphs and the "burying neoliberalism / resurrecting the PRI" closer
- "Constitutional opportunism." / "Separation of letterhead."
- The Peru-too-much-power-vs.-too-little-stability paragraph
- The Hungary paragraph
- "Losing possible. That is the key phrase."
- The closing return to the lunch + "Rights on paper are easy. The hard part is keeping someone strong enough to say no..."

## Material from prior drafts that was cut or compressed

- The mid-essay standalone "In Peru, no one can govern" paragraph (the new Peru-thesis paragraph at the opening, plus the integrated Peru-again reframe, do its work better)
- The mid-essay standalone "Who can stop whom?" body line — the question is now framed in the opener and answered through the rest of the essay
- The "balanced harmony" addendum to the Scalia paragraph (textbook-sounding; the meaning is carried by *love the gridlock* and the architecture closer)
- The mid-paragraph aside about Petro splitting (typographical artifact)

## Material that I added

- The thesis sentence in the opener: *"the most important question in a democracy is not who wins? but who can stop whom?"* — to make the central question explicit and connect title to body.
- The "frustration is the point" beat in §2 — to set up *love the gridlock* before Peru's reframe pays it off.
- A few transitional sentences between sections to keep the spine visible.

---

## Things flagged for Edgar (decisions / verifications pending)

1. **Subtitle.** I changed it to *"Why the stupidest moment to weaken separation of powers is when you like the president."* The change makes the topic explicit and ties to the title's question. If you prefer your original *"Why the stupidest moment to weaken constraints is when you like the president,"* revert — both work.

2. **Facts to verify before publication (Maxim 5):**
   - Levitsky-Ziblatt attribution as written. (*How Democracies Die*, 2018, Crown — verified accurate)
   - Mexican history sweep (compressed; defensible but worth a sanity check).
   - U.S. events paragraph — each item is publicly reported (Jan 6 pardons Jan 2025, IEEPA tariffs early 2025, Powell/Fed pressure 2025, DOJ political prosecutions, judicial attacks). Read it once against current news.
   - Robinson clientelism cite — `[^robinson-note]` is a placeholder; needs a specific work or interview.
   - Hungary opposition win April 2026.
   - Peru elections April 12-13 2026.

3. **Mexico previous-entry link.** The `[my previous entry](#)` is a placeholder — fill once you have the prior post URL.

4. **Footnote rendering on Substack.** Pandoc `[^name]` footnotes will not render natively in Substack paste. Two options: (a) inline the citations as `([El País](URL))` and remove the `## Sources` block, or (b) keep `## Sources` and re-create the footnotes using Substack's footnote tool in the GUI after pasting. Decision needed before publication.

5. **The Peru-reframe tension.** The section now holds two readings in productive tension: "Peru is dysfunctional" + "but the dysfunction might be doing useful selective work." This is by design — per `essay_voice_notes.md` this is one of your signature moves (contrarian-economist reframe). Read it once and decide whether the two readings strengthen or undercut each other in your voice.

6. **Length.** ~2,900 words. Longer than the reference essay (~1,800) but tighter than the previous version of this one (~3,400). The four country cases plus the generational frame justify the length — but if you want a tightening pass to bring it closer to 2,400, I can do that.

---

## Working Maxims (NON-NEGOTIABLE — copied from global CLAUDE.md)

1. Do not touch raw source data. Worked products are NOT raw data; no backup copies.
2. Do not force results.
3. Academic honesty is a categorical imperative.
4. Highlight epistemic risks.
5. Verify all references twice.
6. Make assumptions explicit.
7. Protect user data wisely — proportionate.
8. Respect user edits. Read before overwrite. No `.bak`/`-old`/`_backup`.
9. Read before overwrite; do not hoard versions.
10. Test after writing.
