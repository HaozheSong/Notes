# Notes Workspace Conventions

This workspace holds personal notes on software and machine learning.

## Writing Style

- Use plain, familiar words. Prefer short phrases and sentence fragments in notes. Use full sentences when needed for clarity.
- Introduce examples with `Example:` instead of `e.g.,`.
- Avoid sentence dashes, including em dashes. Hyphens in compound words, identifiers, and list markers are fine. Use ASCII arrows such as `->`, `<-`, `<->`, `=>`, and `<=`.
- Use the base verb form when the subject is omitted, as in “Create a resource.” Conjugate normally when the subject is present.
- Avoid first and second person in notes, documentation, commit messages, and other published content. Name the actor or use an imperative. Chat replies, instruction files, and names containing these words are exempt.
- Use numbered lists when order matters. Nest related details under the point they explain, and keep sentences that make one point together. Indent each nested or continued block to the start of its parent item's text.
- Use title case for headings and document titles. Capitalize the first and last words, the first word after a colon, nouns, pronouns, verbs, adjectives, adverbs, and words of four or more letters. Lowercase short articles, coordinating conjunctions, and prepositions unless another rule capitalizes them. Preserve the spelling of names, acronyms, identifiers, and titles quoted from a source.
- Reserve bold for short lead-ins followed by a description on the same line. Leave headings and whole list items unbolded. Keep links and inline code plain, and integrate code spans into the sentence. Keep inline code formatting out of link text.

## Naming and Links

- Use short, descriptive names without spaces. Join words in PascalCase, as in `DependencyInjection.md`. Separate distinct parts with `_` and add a part only when it helps tell files apart.
- Keep attachments in `Attachments/`. Use the note name and a short description for files that belong to a note, as in `GradientDescent_LossCurve.png`. Use a descriptive name for files shared by several notes.
- Link to notes and attachments with relative Markdown links. Use link text that describes what opens. Update links when moving or renaming a file, and give embedded images short alt text that says what they show.
- Use GitHub-style anchors for links to headings. For `## Learning Rate`, use `[Learning Rate](#learning-rate)` in the same note or `[Learning Rate](GradientDescent.md#learning-rate)` from a note in the same folder. Use lowercase letters and hyphens for spaces.

## Commit Style

- Use `Sync YYYY-MM-DD HH:MM UTC` for commits containing only notes and their attachments. Use the actual UTC date and time.
- Use `type(scope): imperative summary` for configuration, scripts, agent instructions, and editor settings. Aim for a subject under 72 characters without a trailing period. Keep the subject clear when it needs more room.
- Separate the subject and body with a blank line. Wrap body lines near 80 columns. Use Markdown lists with one idea per item. Explain what changed, then why it changed. Number items when order matters, and put code identifiers in backticks.
- Keep note changes and workspace tooling changes in separate commits. Keep each tooling commit focused.
