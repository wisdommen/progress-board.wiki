## Choosing a language

The display language is, in order: the choice in Settings, then Claude Code's `language` setting (a name, endonym or BCP-47 code), then English.

Bundled: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, German, Brazilian Portuguese and Russian. The bundled wording has not been reviewed by native speakers.

Instructions to the model always stay in English, and ask the model to write goals, steps, titles, decisions and questions in your language.

## Other languages

Other languages are machine-translated with Haiku in batches, without starting a separate process. One session translates at a time; others show English until it is done.

- A free-text language name is identified once and cached.
- Keys that are missing or whose English text changed are translated again.
- Unsafe output (control characters, line breaks, or far longer than the English) falls back to English for that key only.
- Failures retry on later refreshes after 60 and 120 seconds, three attempts in total. `/progress lang retranslate` retries immediately and resets the count.
- Your own edits are never overwritten, including edits made during a translation.

## Overriding wording

Put overrides in `~/.claude/progress-board/locales/<code>.json`. Each key you set wins over the bundled or machine wording. Machine catalogs contain a `_meta` section used to detect your edits; keep it.

## Contributing a catalog

1. Copy `locales/en.json` and translate every value without changing keys or placeholders.
2. Placeholders use `{name}` and `{n, plural, one {# item} other {# items}}`.
3. Run the catalog tests: `node --test tests/i18n-source.test.cjs`.
