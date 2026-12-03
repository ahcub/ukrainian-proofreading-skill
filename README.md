# Ukrainian Proofreading — Claude skill

Вичитка українських текстів для Claude (Claude Code, Claude.ai, Agent SDK).

The skill checks Ukrainian text against **Український правопис 2019** and current literary usage. It focuses on errors that machine checkers usually miss: Russianisms, surzhyk, calques, verb aspect, the vocative case, and typography. It keeps the author's voice and does not overcorrect.

## What it does

- **Three levels:** коректура (spelling and punctuation), вичитка (default; adds vocabulary and surzhyk), редагування (adds style).
- **Severity labels for every change:** Помилка / Небажане / Рекомендація. Disputed norms such as «вибачаюсь», «слідкувати» and feminitives are labelled as disputed, never as hard errors.
- **Keeps meaning:** keeps the aspect and tense of verbs, leaves intentional surzhyk in quoted speech alone, and doesn't touch brand names, code or legal terms.
- **Structured output:** the corrected text, a table of changes with explanations, recommendations that were not applied, and a "Варто перевірити" section for content issues (wrong addressee, leftover draft lines).
- **Reference lists** in [`references/`](skills/ukrainian-proofreading/references):
  - Russianisms and calques
  - 2019 orthography changes and variants
  - grammar: numerals, the vocative, prepositions, participles
  - typography and punctuation

## Install

### Claude Code (plugin)

Inside a Claude Code session:

```
/plugin marketplace add ahcub/ukrainian-proofreading-skill
/plugin install ukrainian-proofreading@ukrainian-proofreading
```

Or from your shell:

```bash
claude plugin marketplace add ahcub/ukrainian-proofreading-skill
claude plugin install ukrainian-proofreading@ukrainian-proofreading
```

### Claude Code (personal skill)

```bash
git clone https://github.com/ahcub/ukrainian-proofreading-skill.git
cp -r ukrainian-proofreading-skill/skills/ukrainian-proofreading ~/.claude/skills/
```

### Claude.ai

Zip the `skills/ukrainian-proofreading` folder and upload it in **Settings → Capabilities → Skills**.

## Usage

Ask in any language:

> Вичитай цей лист перед розсилкою: …
> Перевір лише орфографію, стиль не чіпай: …
> Відредагуй текст, щоб звучав природніше: …
> Proofread this Ukrainian landing page copy: …

## Inspiration

Ideas taken from existing proofreading skills:

- [professional-proofreader](https://github.com/sickn33/antigravity-awesome-skills/tree/main/skills/professional-proofreader): output as the corrected text plus a list of changes, the "keep the author's voice and don't expand content" rule, and separate inline and file modes.
- [kntnt/proofread](https://www.skills.sh/kntnt/skills/proofread): a strict "change nothing else" scope for mechanical fixes.
- [nickcrew/proofreader](https://www.skills.sh/nickcrew/claude-cortex/proofreader): proofreading kept separate from copy editing, and consistency checks across a document.

What this skill adds for Ukrainian: severity labels, explicit handling of disputed norms, and rules for keeping meaning that came out of baseline testing. See [`tests/`](tests).

## Contributing

PRs with new Russianisms, corrections to the norms, and new test cases are welcome. Please cite a source (the 2019 orthography, СУМ-11, Антоненко-Давидович «Як ми говоримо», Пономарів «Культура слова», r2u.org.ua) for normative claims.

## License

MIT
