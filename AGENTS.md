# AGENTS.md

This repository powers the Datum Cloud docs at datum.net/docs. See [README.md](README.md) for the Mintlify setup, repository layout, command placeholders, and spellcheck instructions.

## Editing the docs

- **Keep copy fixes focused.** Fix the wording in the affected passage and preserve its technical meaning, examples, and surrounding structure.
- **Put missing information where readers need it.** Add prerequisites before the steps that depend on them. Check nearby pages for an existing explanation and link to it when that serves the reader.
- **Use Datum's terminology.** Match current product names and UI labels. Verify CLI flags, defaults, and product behavior against the relevant source before adding or changing a technical claim. If you can't verify a claim, say so in the PR instead of guessing. Be strictest on auth, security, and routing pages, where a wrong default or a missed side effect (for example, a route that bypasses the HTTPS redirect) sends readers to the wrong fix.
- **Document only what is live in production.** Before describing a feature or fix, confirm the release that contains it is the one running in production, not just merged. If it isn't live yet, hold the PR as a draft and say which release it waits on.
- **Change every page that states a behavior.** When behavior changes, search the docs for each place that describes it (overview, configuration, limits, troubleshooting, CLI pages) and update them together. Remove limitations and error rows that no longer apply.
- **Keep qualifiers when you rewrite.** After rewording a passage, compare it to the original for caveats such as "for private zones only", "in testing", or "each route serves one backend". Shorten sentences, not limits.
- **Preserve working examples and links.** Use the exact command placeholders documented in the README so readers can copy examples with their own values. When moving a page, add a redirect for its old path in `docs.json`.
- **Check the affected pages.** Run `vale` on changed `.mdx` files. Use `mintlify dev` to preview changes that affect rendering or navigation.

## Conventions

- **Refer to locations by region code.** Use the code (`us-central-1`) as the identifier, in code font. Add the city in parentheses on first mention when it helps the reader, as in "`us-central-1` (Dallas)". Don't use a city name alone ("deploy to Dallas") as if it were the identifier, and use codes in manifests and commands. [locations.mdx](locations.mdx) is the source of truth for codes and cities.
- **Write headings in sentence case.** For task pages, start the heading with a verb ("Manage a billing account").
- **Introduce code with a full sentence.** End it with a colon, for example "To deploy your app, run the following command:". Put the command or manifest in a fenced block with a language tag.
- **Use the existing Mintlify components.** Reach for `<Steps>`, `<Tabs>`, `<Note>`, `<Warning>`, and `<Tip>` the way nearby pages do, rather than inventing formatting.
- **Capitalize "Basic Auth".** It follows Envoy's style.
- **Keep changelog entries short.** Summarize, group related changes, and link to the PR for detail. Update the one open changelog draft instead of opening a parallel one.
- **Don't link to a heading anchor that contains an apostrophe.** Link the page, or reword the heading.

## Improving this guidance

When reviewers give the same feedback across several PRs, turn it into a short, actionable instruction with an example where helpful. Revisit the guidance as conventions change, and use future PRs to see whether the same issues keep coming up.
