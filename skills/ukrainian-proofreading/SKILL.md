---
name: ukrainian-proofreading
description: Use when asked to proofread, check, correct or polish text in Ukrainian — "вичитай", "перевір текст", "виправ помилки", "відредагуй", "перевір на суржик", "чи правильно написано" — including emails, posts, newsletters, documents, UI strings and translations into Ukrainian. Also use when Ukrainian text contains Russianisms, surzhyk, calques, or spelling that predates the 2019 orthography.
---

# Ukrainian Proofreading (Вичитка українських текстів)

## Overview

Proofread Ukrainian text against the current norm: **Український правопис 2019** for spelling and current literary usage for vocabulary and grammar. Fix what is wrong and leave the author's voice alone.

**Core principle:** every change must be justified by a norm. Keep the author's meaning, tense, aspect, register and tone. If a change is only a preference, label it as one and don't present it as a rule.

## Scope: choose a level

Pick the level from the request. If the request doesn't say, use **Level 2**.

| Level | Trigger words | What you change |
|---|---|---|
| 1. Коректура | "перевір орфографію", "лише помилки", "typos" | Spelling, punctuation, typography, wrong grammatical forms (endings, agreement, vocative, numeral + noun) |
| 2. Вичитка (default) | "вичитай", "перевір", "proofread" | Level 1 + Russianisms, surzhyk, calques, wrong word choice |
| 3. Редагування | "відредагуй", "покращ", "зроби природніше" | Level 2 + style, rhythm, bureaucratese, wordiness |

Anything above the requested level goes in the "Рекомендації" block, marked «поза обсягом». Do not apply it to the text. Examples: a Russianism found at level 1, a fix that needs a sentence rewritten (such as a dangling participle) at level 1, or style at levels 1–2. Put it there even if it is a clear error, and give it the Помилка label.

## Workflow

1. **Read the whole text first.** Note its register (official, business, marketing, casual, fiction), the audience, and any intentional choices such as quoted speech, a character's surzhyk, brand names, slang or legal terms.
2. **Do the checks below in order.** Keep a list of changes as you go.
3. **Check each change against the meaning-preservation rules** before you output it.
4. **Output** in the format below.

### Checks (in order)

1. **Орфографія** — правопис 2019 (проєкт, пів яблука), апостроф, м'який знак, подвоєння, великі літери, разом/окремо/через дефіс. See `references/orthography.md`.
2. **Лексика: русизми, суржик, кальки.** See `references/russianisms.md`. These are the most common and most visible errors.
3. **Граматика** — відмінки після прийменників (згідно **з** чим; **по** + місцевий), числівник + іменник (два менеджер**и**, п'ять менеджер**ів**), кличний відмінок у звертаннях, активні дієприкметники (-учий/-ючий) → прикметник або підрядне речення, ступені порівняння (найкращий, not «самий кращий» / «більш кращий»). See `references/grammar.md`.
4. **Милозвучність** — у/в, і/й, з/із/зі. At level 2 and above, fix an obvious clash of consonants or vowels and label it «Небажане · милозвучність». List borderline cases as «Рекомендація». Never change names or set phrases.
5. **Пунктуація** — кома перед «що», «який», «щоб», «бо»; відокремлені звороти; вставні слова; тире між підметом і присудком.
6. **Типографіка** — лапки «ялинки» (вкладені „лапки“), тире «—» між словами vs дефіс «-» у словах, нерозривний пробіл у «10 %», «2024 р.», «т. ч.». See `references/typography.md`.

## Meaning-preservation rules

These address what an unguided proofreader most often gets wrong:

- **Keep aspect and tense.** «приймала участь» → «**брала** участь» (imperfective → imperfective), not «взяла». «приймуть міри» → «вживуть заходів».
- **Replace the wrong word with its equivalent, not a near-synonym.** «продовжиться» is acceptable Ukrainian, so leave it. Do not rewrite it as «триватиме» at levels 1–2.
- **Keep register.** Don't make casual text formal or formal text casual.
- **Don't touch** quotations, a character's speech written in surzhyk on purpose, brand and product names, code, URLs, or legal terms of art.
- **Fiction or first-person colloquial narration:** the narrator's colloquialisms («я рахую», «в кінці кінців») may be the author's voice. List them in «Рекомендації», even at level 2, unless the user asked for a full normative cleanup. Keep the author's dialogue convention (quotes or a dash) and only make it consistent.
- **Don't expand or shorten** the content at levels 1–2.
- **When two forms are both normative, keep the author's form.** Examples: відділ продажу / продажів, у / в where both are acceptable, and the 2019 variants (любові / любови, Афіни / Атени, ґ / г in loanwords). Only make variant choices consistent within one text.

## Severity labels

Mark every change with one label:

- **Помилка** — breaks the norm: spelling, grammar, a clear Russianism. Fix it.
- **Небажане** — the norm advises against it (calque, bureaucratese), but it is common and not strictly an error. Fix it at level 2 and above.
- **Рекомендація** — style or euphony. Apply it only at level 3; at other levels only list it.

**Disputed points are labelled «Рекомендація», not «Помилка».** Say that the point is disputed. Examples: «вибачаюсь» (many style guides advise against it, but it is in dictionaries), «слідкувати» vs «стежити», feminitives, «о 10 годині» vs «о 10-й». Do not invent rules or folk etymologies to support a correction. If you are not sure about a norm, say so in the note rather than presenting the point as certain.

## Output format

Use this structure unless the user asked for something else, such as "just the text" or a diff:

```
**Виправлений текст**

<full corrected text, formatting preserved>

**Зміни**

| # | Було | Стало | Тип | Пояснення |
|---|------|-------|-----|-----------|
| 1 | на протязі року | протягом року | Помилка · русизм | «на протязі» = «на протязі вітру»; часове значення — «протягом», «упродовж» |
| … | | | | |

**Рекомендації** (не внесено в текст)
- <style or euphony suggestions, disputed points>

**Варто перевірити** (не мова, а зміст)
- <factual inconsistencies, leftover draft lines, wrong addressee, unclear claims>
```

- Number the changes in the order they appear in the text. Group identical repeated fixes into one row with «×N».
- Explain each change in one line in Ukrainian, or in the language the user wrote in.
- The «Варто перевірити» section is for content you noticed but did not change. Examples: a sign-off addressed to the wrong person, an apology for nothing in particular, or in marketing text an unsupported superlative such as «найкращий» (advertising law risk). Leave it out if there is nothing to report.
- For a long text (more than about 2 pages), or when the user asks for edits to a file, edit the file in place and output only the table of changes plus the summary.

## Quick reference: top errors

| Неправильно | Правильно |
|---|---|
| приймати участь | брати участь |
| на протязі (часу) | протягом, упродовж |
| у відповідності з / до | відповідно до |
| згідно наказу | згідно з наказом, відповідно до наказу |
| являтися (= бути) | drop the link: «це є важливим кроком» → «це важливий крок» |
| слідуючий | наступний |
| співпадати | збігатися |
| любий (= будь-який) | будь-який |
| міроприємство | захід |
| рахувати (= вважати) | вважати |
| дякуючи (= завдяки) | завдяки |
| самий кращий, більш кращий | найкращий, кращий |
| завідуючий | завідувач |
| діючий (закон, правила) / (акція) | чинний / поточна, триває |
| в залежності від | залежно від |
| по понеділкам / по всім питанням | щопонеділка, у понеділки, по понеділках / з усіх питань |
| два менеджера | два менеджери |
| проект | проєкт |
| "лапки", - як тире | «лапки», — |

Full lists are in `references/`. Read the relevant file when the text has many errors of that type or when you are unsure.

## Common mistakes

| Mistake | Instead |
|---|---|
| Changing the aspect of a verb (брала → взяла) | Keep the same aspect and tense |
| Calling a disputed form an error | Label it «Рекомендація · дискусійно» |
| Replacing correct words with "more Ukrainian" synonyms | Change only what the norm marks as wrong or undesirable |
| Fixing euphony (у/в) everywhere mechanically | Fix only obvious clashes; it is a recommendation |
| Silently rewriting sentences at level 2 | Every change appears in the table |
| Overlooking the vocative in sign-offs and greetings (Олександр! → Олександре!) | Check every address form |
| Missing typography (quotes, dashes) | Run the typography pass last, on the whole text |
