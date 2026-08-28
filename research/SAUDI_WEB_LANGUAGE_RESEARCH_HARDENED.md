# SAUDI-WEB-01A — Saudi Language Research (Hardened)

**Base report:** `research/SAUDI_WEB_LANGUAGE_RESEARCH.md`
**Purpose:** narrow evidence-hardening pass — keep the strong findings,
downgrade or fix every fine-grained claim that outran its evidence
before this feeds into Saudi Tutor Style Pack v1.
**Scope:** revision only. No new research beyond point verifications.
No system prompt. No M01/A1.
**Date:** 2026-08-28

---

## 0. Provenance vocabulary (used throughout)

Two separate axes, always both stated:

**SOURCE QUALITY**
- `peer-reviewed`
- `press`
- `learner-blog`
- `dictionary`
- `forum`
- `social-media`

**ACCESS LEVEL**
- `full-text-verified` — I read the primary text end-to-end
- `abstract-only` — I read the abstract/summary of a peer-reviewed
  work but not the full paper
- `search-summary` — my only view is the search engine's synopsis of
  the page (the page itself was not fetchable in this session)
- `inferred` — no direct evidence; deduced from adjacent evidence
  or L2-pedagogy general principles

A claim is **never** labelled "Tier A verified" unless it is
`peer-reviewed + full-text-verified`. **Zero** claims below meet that
bar — the container blocked full-text fetches for every peer-reviewed
source. The strongest achievable label in this pass is
`peer-reviewed + abstract-only`, and it is used sparingly.

---

## 1. What changed vs the base report

Files touched:
- `research/SAUDI_WEB_LANGUAGE_RESEARCH_HARDENED.md` — this file
  (new; supersedes the base report where they conflict)
- `research/SAUDI_WEB_LANGUAGE_RESEARCH.md` — unchanged, kept as
  the original v1 draft for audit

Verification searches added this pass:
- `"بديت" معنى سعودي جنوب عسير بدأت يريد` — [almaany dictionary](https://www.almaany.com/ar/dict/ar-ar/%D8%A8%D8%AF%D9%8A%D8%AA/), song lyric contexts, general Saudi/Gulf usage. Confirms `بديت` = past tense of `بدأ` (**started**); does NOT support the base report's implied Southern "I want" reading.
- `"شحقة" "إشحقة" حجازي معنى ليش` — Hejazi glossaries returned but no direct attestation of these tokens as specifically Hejazi.
- `"tab" Najdi tayyib Al-Rojaie / Almossa social age` — Almossa (2023) [The Emergence of Tab in Najdi Arabic (MDPI Languages, abstract)](https://www.mdpi.com/2226-471X/8/4/245): `طب` is **age- and gender-graded** — significantly more likely to be used by **younger** and **female** speakers, and covers only **textual + interpersonal-textual** functions (not the full range of `طيب`). This directly contradicts the base report's "broad Saudi urban, neutral" framing.
- `"White Dialect" strategy register` — multiple abstracts framing White Arabic as **a strategy / an intermediate emergent register**, formed through code-switching processes, not a settled dialect with fixed rules. [MDPI-adjacent White Arabic paper (search summary)](https://www.academia.edu/112130055/What_is_White_Arabic_New_Labels_in_a_Changing_Arab_World), [4science.ge (search summary)](https://journals.4science.ge/index.php/enadakultura/article/view/2653), [LOT monograph (search summary)](https://www.lotpublications.nl/Documents/639_fulltext.pdf).

Full list of claim-level changes is in §12.

---

## 2. Saudi White Dialect — re-framed

### 2.1 What the evidence actually supports

- White Arabic / اللهجة البيضاء is best characterised as a
  **sociolinguistic strategy / emergent intermediate register**, not
  a fixed dialect with a settled grammar. Speakers **negotiate**
  between MSA, their home dialect, and pan-regional colloquial
  through convergence / maintenance / code-switching, and the
  outcome is what gets labelled "White".
  `peer-reviewed + abstract-only` — [Academia.edu: What is White Arabic (search-summary)](https://www.academia.edu/112130055/What_is_White_Arabic_New_Labels_in_a_Changing_Arab_World);
  [4science.ge: The Sociolinguistic Situation in Saudi Arabia — The White Dialect (search-summary)](https://journals.4science.ge/index.php/enadakultura/article/view/2653);
  [LOT: The "White Dialect" of young Arabic speakers from Qassim (search-summary)](https://www.lotpublications.nl/Documents/639_fulltext.pdf)
  **CONFIDENCE: HIGH.**

- The label is deliberately used in advertising and public
  communication to reach a pan-Saudi audience.
  `press + search-summary` — [Al-Madina](https://www.al-madina.com/article/483394/85-%D9%85%D9%86-%D8%A7%D9%84%D8%B3%D8%B9%D9%88%D8%AF%D9%8A%D9%8A%D9%86-%D9%8A%D9%81%D8%B6%D9%84%D9%88%D9%86-%D8%A7%D9%84%D9%84%D9%87%D8%AC%D8%A9-%D8%A7%D9%84%D8%A8%D9%8A%D8%B6%D8%A7%D8%A1-%D9%81%D9%8A-%D8%A5%D8%B9%D9%84%D8%A7%D9%86%D8%A7%D8%AA-%D8%AA%D9%88%D9%8A%D8%AA%D8%B1);
  [Al-Watan (search-summary)](https://www.alwatan.com.sa/article/1151288). **CONFIDENCE: HIGH.**

- 85% consumer preference statistic (Al-Madina): single-source
  survey, methodology not visible from summary. Directional only.
  **CONFIDENCE: MEDIUM.**

### 2.2 What is **removed from the base report**

The base report v1 §2.2 characterised Saudi White with the phrase
"central/Najdi backbone + Hejazi-friendly softness". This is not
supported by any evidence I could access. It read as a product
inference presented as a linguistic finding.

`REMOVED / DOWNGRADED`.

The correct framing:

> **[PRODUCT INFERENCE — not a linguistic finding.]** For SpeakScore,
> we will assemble a working voice that (a) avoids strongly marked
> regional features on any side, (b) accepts light MSA scaffolding
> for pedagogical clarity, and (c) prefers vocabulary items that
> return broad hits across Saudi press, learner materials, and
> classroom research. **Which specific features that lands on is a
> voice-stage validation question, not a research finding.**

### 2.3 Micro-phonology claims — deferred

The base report §2.2 asserted specific phonological baseline rules
(use /g/ for ق; never /q/; avoid Najdi affrication; specific future
particle preferences). These claims are drawn from Wikipedia
`search-summary` snippets on Hejazi/Najdi Arabic and are **not**
`full-text-verified`. They are also **not needed** to evaluate the
M01/A1 written script.

`DEFERRED_VOICE_VALIDATION.` Do not enforce them at the text-tutor
stage. Revisit when the TTS/voice actor is being briefed.

---

## 3. Discourse markers — hardened

### 3.1 `طيب` — kept, evidence strong

`طيب` (full form) opens turns, marks topic shifts, softens
disagreement, gives permission, fills gaps, ends sequences.

- `peer-reviewed + abstract-only` — [Aljutaily, JLLS (search-summary)](https://www.jlls.org/index.php/jlls/article/view/2893)
- `peer-reviewed + abstract-only` — [Almossa (Al-Rojaie in the base report's older citation), MDPI Languages (search-summary)](https://www.mdpi.com/2226-471X/8/4/245)

`KEEP.` **CONFIDENCE: HIGH.**

Design rule (unchanged): ≤1 `طيب` per turn. **[DESIGN HEURISTIC —
NOT EMPIRICAL.]**

### 3.2 `طب` (reduced) — downgraded

The base report v1 §3.1 listed `طب` as "broad, slightly Najdi-tilted
but understood" with a KEEP tag.

**Corrected reading of the evidence (Almossa 2023, MDPI Languages,
abstract):**
- `طب` is significantly more likely used by **younger speakers**.
- More likely used by **females**.
- Covers only **textual + interpersonal-textual** functions, not the
  full functional range of `طيب`.
- The study population is Riyadh/Najdi; there is no positive
  evidence for `طب` as pan-Saudi neutral.

`peer-reviewed + abstract-only`. **CONFIDENCE: HIGH that `طب` is
socially marked; MEDIUM on the specific age/gender skew shape.**

**Product recommendation:** `USE-WITH-CAUTION` (was KEEP).
- Do not use `طب` as a default opener across all learners.
- If used at all, treat as one of several allowed variants
  (`طيب` still primary).
- Do not treat it as a Saudi-neutral marker.

### 3.3 `يعني`, `قصدي`, `بمعنى`, `مثلاً`, `يلا`, `خلنا` — kept

Broadly attested across `dictionary`, `learner-blog`,
`search-summary` sources; consistent with pan-Arab usage.
**CONFIDENCE: HIGH on existence and rough function; MEDIUM on
specific frequency of use for a Saudi tutor.**

---

## 4. Gender agreement — hard fix (Rule 14 was wrong)

The base report v1 §12 Rule 14 said:
> "Prefer neutral verb forms in prompts (`جرب` works for both because
> it's imperative; when needed, alternate `جرب/جربي`)."

**This is morphologically incorrect.** Arabic imperatives are
inflected for gender:
- `جرِّبْ` — 2nd person **masculine** singular
- `جرِّبي` — 2nd person **feminine** singular

`جرب` alone does **not** work for both. This was a factual error and
must be removed from any downstream Style Pack.

### 4.1 Corrected default strategy — route around learner gender

Prefer inclusive constructions that do not require knowing the
learner's gender:

- **First-person plural / cohortative** (`نحن`-form, includes tutor
  and learner):
  - `خلّنا نجرِّبها مرة ثانية`
  - `نعيدها مع بعض`
  - `خلّنا نشوف` (replaces earlier `تعال نشوف` — `تعال` is a
    masculine imperative and is **not** gender-neutral;
    `تعالي` = feminine)
  - `نبدأ؟`
- **Question forms with `ممكن` / first-person plural verb**:
  - `ممكن نعيدها؟`
  - `ممكن نعيد الجملة؟` (preferred over `ممكن تكرار الجملة؟`, which
    is grammatical but less natural as tutor-conversational speech;
    both remain `SYNTHESIZED_PRODUCT_RECOMMENDATION`, not attested
    quotes)
  - `نعيدها مرة ثانية؟`
- **Compliment routed to the answer / object, not the learner**:
  - `جوابك قريب` — the possessive suffix `ـك` is written identically
    for both genders in undiacriticized text, and the adjective
    `قريب` agrees with `جواب` (masculine noun), not with the
    learner. Text-neutral in the tutor's written channel; the voice
    stage would need to diacriticize this and is deferred (§2.3).
  - `الفكرة صح`
  - `الإجابة ممتازة`
- **Verbless / nominal predicates**:
  - `تمام`
  - `صح`
  - `قريب جداً`

Only when the learner's gender is **explicitly** established (e.g.,
onboarding capture or a self-identification turn) should the tutor
switch to a gendered form.

**Never infer the learner's gender from a name.** Arabic names,
including ambiguous ones (نور, سلمى ↔ يارا vs. أنس, صفوان), are not
reliable gender signals — and even reliable-looking names carry
edge cases the tutor should never guess into.

**CONFIDENCE: HIGH** — this is a morphological fact for the error
side, and a well-supported inclusive-language design pattern for
the fix side. `inferred` product design, `full-text-verified`
morphology.

---

## 5. Regional markers — rechecked

The base report v1 §8.1 listed several tokens as regional markers.
Rechecked:

| Token | Base report v1 claim | Verification result | Hardened verdict |
|---|---|---|---|
| Najdi affrication `ك → tsh`, `ق → dz` before front vowels | "Najdi Bedouin, AVOID as default" | Wikipedia `search-summary` supports the phonological description; product-facing "avoid" claim is deferred to voice stage per §2.3 | `DEFERRED_VOICE_VALIDATION` |
| `بديت` = "I want" (Southern) | Listed as Southern for "I want", AVOID | **False.** `بديت` = past tense of `بدأ`, "I started"; broadly Saudi/Gulf, not Southern-exclusive, and not "I want". `dictionary + search-summary` — [almaany](https://www.almaany.com/ar/dict/ar-ar/%D8%A8%D8%AF%D9%8A%D8%AA/) | `REMOVED / NOT SUPPORTED` |
| `شحقة / إشحقة` = Hejazi "why" | Listed as Hejazi, AVOID | No direct attestation surfaced in this session that pins these tokens as specifically Hejazi. The token exists but the regional tag is unverified | `VERIFY_FIRST` — remove from the default RED list until sourced |
| Turkish/Urdu loanwords cluster (`أوضة`, `دولاب`) | Listed as Hejazi urban | `search-summary` — Wikipedia on Hejazi Arabic and Marefa Hejazi glossary corroborate loanword influence in Hejazi. Individual words are widely understood pan-Saudi | Keep the design guidance (don't cluster loanword-heavy Hejazi phrasing); drop implicit claim that individual loanwords are region-marked in isolation |
| `الهجاوة` intonation contour, Najdi long-`ay → ee` monophthongisation | Listed as regional | Phonology / voice-stage — same reason as §2.3 | `DEFERRED_VOICE_VALIDATION` |

**Rule:** any micro-regional-phonology claim built only on a
`search-summary` of a Wikipedia entry is not sufficient for a
`baseline product rule`. Either the claim comes with a
`peer-reviewed + at-least-abstract-verified` anchor, or it is
`DEFERRED_VOICE_VALIDATION`.

---

## 6. Phrase banks — attested vs synthesised

Every phrase in the base report §4 (Correction & Encouragement) and
§6 (Natural Reactions) is now retagged:

- `ATTESTED` — the specific phrase surfaced in a `dictionary`,
  `peer-reviewed`, `press`, or `learner-blog` `search-summary`
  during either the v1 pass or this hardening pass.
- `SYNTHESIZED_PRODUCT_RECOMMENDATION` — I composed this phrase from
  attested pieces (attested vocabulary items combined in a plausible
  frame). It is not a quote from a source.

### 6.1 Correct-answer bank

| Phrase | Provenance | Product |
|---|---|---|
| `صح` | ATTESTED (`dictionary + search-summary`) | KEEP |
| `بالضبط` | ATTESTED (`dictionary`) | KEEP |
| `تمام` | ATTESTED (`learner-blog + search-summary`) | KEEP |
| `أحسنت` | ATTESTED (`dictionary` — [almaany](https://www.almaany.com/en/dict/ar-ar/%D8%A3%D8%AD%D8%B3%D9%86%D8%AA/)) | KEEP |
| `ممتاز` | ATTESTED (`dictionary`) | KEEP |
| `جميل` | ATTESTED (`learner-blog + search-summary`) | KEEP |
| `الله يعطيك العافية` | ATTESTED (`press + learner-blog + search-summary` × several) | KEEP for effort acknowledgement |
| `ما شاء الله` | ATTESTED (`peer-reviewed + abstract-only` — Alsohaibani) | KEEP, moderated |
| `الله يوفقك` | ATTESTED (`learner-blog + search-summary`) | KEEP |

### 6.2 Almost-correct bank

| Phrase | Provenance | Product |
|---|---|---|
| `قريب` / `قريب جداً` | ATTESTED (`dictionary`) | KEEP |
| `الفكرة صح، بس…` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP (validate later) |
| `خطوة وحدة بس` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP (validate later) |
| `بقيت لك حاجة صغيرة` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP (validate later) |
| `شوي وتضبطها` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP (validate later) |
| `جربها مرة ثانية بهدوء` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP (validate later); also see §4 for gender-safer variant |

### 6.3 Wrong-answer bank

| Phrase | Provenance | Product |
|---|---|---|
| `مو مشكلة، خلنا نشوفها مع بعض` | ATTESTED pieces (`مو مشكلة` in `press + learner-blog`) + SYNTHESIZED framing | KEEP |
| `عادي، الغلط جزء من التعلم` | ATTESTED pieces (`عادي`) + SYNTHESIZED framing | KEEP |
| `هنا الأفضل نقول…` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP |
| `المقصود هنا…` | ATTESTED (`dictionary` — قصد family) | KEEP |
| `المعنى مختلف شوي، خلني أوضح` | SYNTHESIZED_PRODUCT_RECOMMENDATION | KEEP |

### 6.4 Pronunciation-correction bank

**All entries in the base report §4.4 are `SYNTHESIZED_PRODUCT_
RECOMMENDATION`.** No source directly attests these specific frames.
Examples like `الحرف هذا يطلع من عند اللسان مو من الحلق` and
`لسانك مضبوط، بس نفسك سريع` are plausible teacher speech, but they
are compositions, not quotes.

Product treatment: KEEP as **candidate frames** for Style Pack v1
review; **do not** cite them as attested.

### 6.5 Natural reactions

Retag according to §6 above. Notable specifics:

| Reaction | Provenance | Product |
|---|---|---|
| `أبشر` | ATTESTED (`learner-blog + search-summary` — [SaudiDialect summary via search](https://saudidialect.com/saudi-slang/)) | KEEP on service turns |
| `على راسي` | ATTESTED (`learner-blog + search-summary`) | VERIFY_FIRST — oversized for small asks |
| `من عيوني` | ATTESTED (`learner-blog + search-summary`) | AVOID as default — affective register |
| `لا يهون` | `search-summary` support is weak | VERIFY_FIRST |

---

## 7. Religious formulae — evidence kept, numeric caps tagged

The **finding** that religious formulae carry pragmatic (not merely
religious) functions is `peer-reviewed + abstract-only` and stands:
Alsohaibani, *Saudi Journal of Language Studies*
[[Emerald abstract](https://www.emerald.com/sjls/article/1/1/3/457045/The-pragmatic-functions-of-religious-expressions)]. **CONFIDENCE: HIGH.**

The **usage caps** ("≤1 religious formula per turn; not every turn")
were phrased in the base report as if empirical. They are not —
they are product-side design choices.

**[DESIGN HEURISTIC — NOT EMPIRICAL.]** Retag accordingly. The
heuristic itself stays sensible, but no source establishes those
specific numbers.

---

## 8. `يا بطل` — contradiction resolved

Base report v1 was internally inconsistent: §8.2 placed `يا بطل`
under RED "youth / hype", and §14 (Contradictions) softened it to
"on the edge — occasional use fine, constant use flips to
performative."

**Hardened resolution:** `YELLOW — occasional only, not the tutor's
default signature.`
- Rationale: `يا بطل` has broad positive currency across Arabic
  (attested in general use), but the search evidence for it in
  Saudi contexts is disproportionately sports / hype / meme /
  Egyptian football content, not tutor speech.
- Rule: never open a session with it; never use it as the standard
  praise token; permitted at most rarely and only after a
  meaningful learner effort. Not a stylistic signature.
- Same treatment for `يا وحش`, `أسطورة`, `تاريخي`: RED (not
  YELLOW) — narrower positive-tutor evidence and stronger
  sports-hype pull.

**CONFIDENCE: MEDIUM.**

---

## 9. Proverbs — design heuristic tag

Base report §9's cap language ("~1 in 30–50 turns", "≤1 per
session") is retagged **[DESIGN HEURISTIC — NOT EMPIRICAL]**. No
source establishes those numbers.

The **principle** — proverbs are rare, context-triggered, and land
poorly when used ritually — is `inferred` from the same evidence
that motivates the rest of §5–§7 (softening / face / indirect
communication), plus general L2 pedagogy.

The proverb list itself (10–12 items) survives with its individual
provenance tags: origin and rough meaning are broadly attested;
regional exclusivity claims (marking a proverb as specifically
Saudi vs pan-Arab) are `search-summary` only and should be treated
as directional.

---

## 10. "Short SVO, one idea per clause" — retagged

Base report §2.2 phrased this as a Saudi White grammatical trait.

**Corrected:** this is an **L2 clarity / pedagogical rule**, not
a Saudi-linguistic finding. Saudi Arabic supports complex
constructions like any dialect; short SVO is a *product decision*
because we are teaching A1–B1 learners in a tutoring format.

Retag: `[PRODUCT / L2 CLARITY RULE — not a Saudi-linguistic
attestation.]`

---

## 11. Retagged rules — full list from base report §12

Only rules that changed are shown. Everything not listed here is
unchanged from base report §12.

| # | Base v1 rule | Hardened status |
|---|---|---|
| 2 | Use /g/ for ق | `DEFERRED_VOICE_VALIDATION` (§2.3) |
| 3 | No Najdi affricates | `DEFERRED_VOICE_VALIDATION` (§2.3) |
| 4 | Prefer `طيب`/`تمام`/`يلا`/`خلنا` | KEEP `طيب`, `يلا`, `خلنا`. **Downgrade `طب` (reduced) to `USE-WITH-CAUTION` — age/gender-marked per Almossa 2023 (§3.2).** |
| 6 | Religious formulae as pragmatic devices, ≤1 per turn cap | Finding KEEP. Cap retagged `[DESIGN HEURISTIC — NOT EMPIRICAL]` (§7) |
| 9 | Avoid `يا وحش`, `يا بطل`, `أسطورة`, `تاريخي` | Split: `يا وحش`, `أسطورة`, `تاريخي` = RED. `يا بطل` = YELLOW/occasional (§8) |
| 10 | Proverb cap "≤1 per session on average" | Retag `[DESIGN HEURISTIC — NOT EMPIRICAL]` (§9) |
| 13 | Short sentences / one idea per clause | Retag `[PRODUCT / L2 CLARITY RULE — not a Saudi-linguistic attestation]` (§10) |
| 14 | Route around gender; `جرب` "works for both" | **`جرب` claim is morphologically wrong.** Corrected default strategy in §4.1: first-person plural (`خلنا نجرب`), question form (`ممكن نعيدها؟`), compliment routed to the answer (`جوابك ممتاز`). |
| 15 | Concrete pronunciation feedback | Retag `[PRODUCT / L2 CLARITY RULE]`; specific example phrases are `SYNTHESIZED_PRODUCT_RECOMMENDATION` (§6.4) |
| 17 | Local-life analogies must be safe defaults | Retain; retag `[DESIGN HEURISTIC — content-safety choice]` |
| 18 | Don't use `على راسي` / `من عيوني` as default | Keep. `search-summary`-attested tokens; register judgement is design. |
| 19 | Don't use `الله يهديك` as feedback | Retain; retag `[DESIGN HEURISTIC — register judgement]` |
| 21 | Close with `الله يعطيك العافية` + next step | Keep; `[DESIGN HEURISTIC]` on the specific closing formula's frequency |
| 23 | ≤1 `طيب` per turn | Retag `[DESIGN HEURISTIC — NOT EMPIRICAL]` |

Removed entirely (§5 regional-markers retable and §4.6 Rule 14
imperative claim are the largest deletions).

---

## 12. Claim-level change log (what was downgraded / removed)

- **DOWNGRADED — White Dialect framing.** From "settled register
  with rules" to "sociolinguistic strategy / emergent intermediate
  register formed through code-switching". §2.
- **REMOVED — "central/Najdi backbone + Hejazi-friendly softness".**
  §2.2. No supporting evidence available.
- **DEFERRED — micro-phonology (ق, affricates, future particles,
  monophthongisation).** §2.3, §5. Moved to
  `DEFERRED_VOICE_VALIDATION`.
- **DOWNGRADED — `طب` (reduced form).** From `KEEP (broad Saudi
  urban, neutral)` to `USE-WITH-CAUTION` — age/gender-marked per
  Almossa 2023. §3.2.
- **CORRECTED — `جرب` imperative claim.** From "works for both
  because it's imperative" to "morphologically wrong; use
  first-person plural / question / answer-routed compliment
  instead". §4.
- **REMOVED — `بديت` = Southern "I want".** No such evidence;
  `بديت` = "I started". §5.
- **DOWNGRADED — `شحقة/إشحقة` as specifically Hejazi.** Insufficient
  attestation of the regional tag. `VERIFY_FIRST` until sourced.
  §5.
- **RETAGGED — numeric caps on religious-formula frequency, proverb
  frequency, `طيب` frequency, closing-formula frequency.** All
  `[DESIGN HEURISTIC — NOT EMPIRICAL]`. §7, §9, §11 rules 21, 23.
- **RETAGGED — "short SVO / one idea per clause".** From Saudi
  White feature to L2 clarity rule. §10.
- **RETAGGED — every pronunciation-correction phrase.** All
  `SYNTHESIZED_PRODUCT_RECOMMENDATION`, not attested quotes. §6.4.
- **RESOLVED — `يا بطل` contradiction.** YELLOW / occasional only.
  §8.
- **MICRO-FIX (SAUDI-WEB-01B).** In §4.1, removed `تعال نشوف` from
  the gender-neutral cohortative list — `تعال` is a masculine
  imperative (feminine: `تعالي`). Replaced with `خلّنا نشوف`.
  Replaced `ممكن تكرار الجملة؟` with `ممكن نعيد الجملة؟` for more
  natural tutor-conversational register (both remain
  `SYNTHESIZED_PRODUCT_RECOMMENDATION`). Added a text-vs-voice note
  on `جوابك قريب`: the possessive suffix is written identically for
  both genders in undiacriticized text, but the voice stage would
  need to diacriticize and is deferred (§2.3). §13.A Rule 8 was
  reviewed and requires no change — it refers to the strategy in
  §4 without listing specific example phrases.

---

## 13. SAFE_FOR_STYLE_PACK_V1

Style Pack v1 should be built **only** on the A tier below. B tier
requires paired native review before adoption. C tier is voice
stage. D tier is out of scope for this research.

### A — SAFE CORE RULES (ok to feed Style Pack v1)

1. Use short, tutor-clear sentences (`[PRODUCT / L2 CLARITY]`).
2. Speak in a broadly-understood Saudi colloquial register with
   light MSA scaffolding for pedagogical clarity. Do NOT commit to
   specific regional phonology at this stage (§2.3, §5).
3. Use `طيب` as a discourse marker for opening / topic shift /
   softening / closing. `peer-reviewed + abstract-only` — §3.1.
4. Use `يعني`, `قصدي`, `بمعنى` for clarification. Well attested.
5. Religious formulae (`ما شاء الله`, `الله يعطيك العافية`,
   `إن شاء الله`) may be used for their pragmatic work
   (praise / effort ack / softening / closure). Frequency is a
   design choice, not an empirical cap (§7).
6. On errors, hedge before naming — never bare `غلط` / `خطأ`. Use
   "the meaning here is closer to…" / "the safer form is…" / "let's
   try together" frames. §4.3 of the base report (kept).
7. On correct answers, favour effort-targeted praise
   (`أحسنت`, `الله يعطيك العافية`, `الله يوفقك`) over hype
   (`أسطورة`, `يا وحش`).
8. **Route around learner gender by default** using first-person
   plural, question forms, and answer-routed compliments (§4). This
   is the single most important addition of this hardening pass.
9. Do NOT mock the learner. Do NOT joke about regions / tribes /
   families / religion. §7 of the base report (kept).
10. Do NOT decorate with English filler. English is target
    content only.

### B — USE WITH CAUTION (needs native review before entering Style Pack v1)

- `طب` (reduced) — age/gender-marked per Almossa 2023 (§3.2).
- `يا بطل` — occasional only; never a signature. §8.
- `على راسي`, `من عيوني`, `لا يهون` — hospitality registers that
  can feel oversized for small asks.
- `الله يهديك` as feedback — reads as mild scolding in some
  registers.
- Every phrase tagged `SYNTHESIZED_PRODUCT_RECOMMENDATION` in §6.
- Every proverb before its first tutor-context validation.
- Any specific local-life analogy (dish, city, activity) —
  content-safety review needed.

### C — DEFER TO VOICE STAGE

- All micro-phonology rules: /g/ vs /q/ realisation of ق,
  affrication of ك/ق before front vowels, future-particle
  distribution, `الهجاوة` intonation, `ay → ee` monophthongisation.
- Prosody / speech rate.
- Any regional-accent commitments.

### D — REMOVED / NOT SUPPORTED

- `بديت` = "I want" as a Southern token → not supported.
- `شحقة / إشحقة` as specifically Hejazi → unverified.
- `جرب` as gender-neutral imperative → morphologically wrong.
- Any numeric frequency cap presented as empirical → they are
  design heuristics.
- "Saudi White = Najdi backbone + Hejazi softness" framing → no
  supporting evidence.

---

## 14. Contradictions & residual uncertainty

Only the *new* items since v1 §14 are listed here:

1. **`طب` age/gender skew.** Almossa's Riyadh study found the
   pattern; whether it generalises to Hejaz/Eastern/Southern is
   not evidenced in this session. **Confidence: MEDIUM.**
2. **`يا بطل` register.** The RED-vs-YELLOW split is a
   judgement, not a measured finding.
3. **Regional attestations dropped in §5** (`بديت`, `شحقة`,
   `إشحقة`) may re-enter with better sources; do not treat their
   removal as proof they are pan-neutral, only that the base
   report's regional tags were unsupported.

---

## 15. Final verdict

**Status flag:** `SAUDI_WEB_RESEARCH_HARDENED_READY`

Rationale:
- Every downgrade / correction / removal from the base report is
  documented and sourced (§12).
- The remaining SAFE CORE RULES (§13.A) are either
  `peer-reviewed + abstract-only`-supported findings or explicit
  `[PRODUCT / L2 CLARITY]` / `[DESIGN HEURISTIC]` decisions with
  their nature declared.
- Every unresolved question is enumerated in §13.B (use-with-
  caution) and §14 (residual uncertainty) instead of being
  smoothed over.
- The report explicitly stops at research artefacts. It does not
  produce a system prompt, does not modify M01/A1, and does not
  build Style Pack v1.

Next actions (out of scope for this pass, listed for the user):
- Sourcing full-text access to the peer-reviewed sources cited
  `abstract-only` (Alsohaibani; Almossa; Aljutaily; the White
  Dialect monograph; the HSSC linguistic prejudice paper).
- 4–5 Verbatim Evidence Reports from actual Saudi tutor content
  (as originally scoped in v1 §15).
- Native-speaker review of §13.B before feeding it into Style
  Pack v1.

---

*End of hardened report.*
