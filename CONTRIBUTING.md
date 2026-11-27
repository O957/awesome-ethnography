# Contribution Guidelines

*This document contains some guidelines for external contributions in this
repository. At present, I would (on average) rather have you contribute than
not, and if following these guidelines would effectuate you not making a
contribution, I would rather you ignore them and contribute.*

Primarily, aim to follow GitHub's community guidelines:

[GitHub Community
Guidelines](https://github.com/github/docs/blob/main/content/site-policy/github-terms/github-community-guidelines.md):

> The primary purpose of the GitHub community is to collaborate on software
> projects. We are committed to maintaining a community where users are free to
> express themselves and challenge one another's ideas, both technical and
> otherwise. At the same time, it's important that users remain respectful and
> allow space for others to contribute openly. In order to foster both a safe
> and productive environment, we encourage our community members to look to
> these guidelines to inform how they interact on our platform. Below, you'll
> find some suggestions for how to have successful interactions as a valued
> member of the GitHub community.
>
> - **Be welcoming and open-minded** - New users join our community each day.
>   Some are well-established developers, while others are just beginning. Be
>   open to other ideas and experience levels. Make room for opinions other
>   than your own and be welcoming to new collaborators and those just getting
>   started.
> - **Be respectful** - Working in a collaborative environment means
>   disagreements may happen. But remember to criticize ideas, not people.
>   Share thoughtful, constructive criticism and be courteous to those you
>   interact with. If you're unable to engage respectfully, consider taking a
>   step back or using some of our moderation tools to deescalate a tense
>   situation.
> - **Be empathetic** - GitHub is a global community with people from a wide
>   variety of backgrounds and perspectives, many of which may not be your own.
>   Try to put yourself in others' shoes and understand their feelings before
>   you address them. Do your best to help make GitHub a community where others
>   feel safe to make contributions, participate in discussions, and share
>   different ideas.

Secondarily, aim to follow these guidelines[^guidelines], as outlined by the
author:

- **Use Evidence**: Please attempt to back suggestions, contributions, code
  changes, and feature requests with evidence, such as relevant documentation,
  benchmarks, research papers, or conversations, among other things.
- **Transparency**: Please attempt to maintain transparency in discussions by
  clearly stating your motivations and assumptions, along with any limitations
  in your contributions or suggestions. Be explicit about areas where you are
  uncertain or where you lack evidence, specifying the degree of uncertainty
  where possible.
- **Adherence To Standards**: Please attempt to follow existing standards or
  best practices relevant to the project, tools, or procedures to ensure
  consistency and readability.
- **Prioritize Impact**: Please attempt to consider how your contributions
  affect the project's broader goals, integration with other tools or
  workflows, and long-term implications. Focus on improving the project's
  quality, usability, and performance. Reflect on its role within the context
  of civilization and strive to minimize harm or wasted effort.
- **Maintain Integrity**: Do not intentionally misrepresent data, results, or
  contributions. Please always strive for epistemic rigor, accuracy, and
  honesty.

## Editing the list

This list's `README.md` is **generated** — it is built from `awesome.json` by
the shared [awehelper](https://github.com/O957/awehelper) generator and
rebuilt by a GitHub Actions workflow. **Do not edit `README.md` directly; your
change will be overwritten on the next rebuild.** Make every change in
`awesome.json`.

### The file you edit

`awesome.json` describes the whole list. The part you will usually touch is
`sections`; each section has a `name`, optional `subsections`, and a list of
`items`. An item looks like this:

```json
{
  "name": "Taguette",
  "url": "https://www.taguette.org",
  "desc": "Free highlight-and-tag coding tool for documents.",
  "tags": [],
  "footnote": "Exports in non-proprietary formats, so coded work survives a lapsed subscription."
}
```

- `name` and `url` are required; the generator renders them as a markdown link.
- `desc` is the one-line description (keep it to a sentence).
- `tags` is optional (see markers below).
- `footnote` is optional (see below).
- `md` is an optional escape hatch: a raw markdown link string used verbatim
  instead of `name` + `url` (for entries that need two links or custom text).

### Adding an item

Add an object to the appropriate section's (or subsection's) `items` array.
Before adding, check the curation rules in
[STANDARDS.md](https://github.com/O957/awehelper/blob/main/STANDARDS.md):
each leaf list holds only the **top ~15 entries** by a quality metric (e.g.
authority and adoption for a database, citation count for a paper), so an
addition may mean displacing a weaker entry rather than lengthening the list.

### Adding a footnote to an entry

To attach nuance to a specific entry — a caveat, a justification for why it is
included or ranked where it is, provenance, a link to a related dispute — add a
`"footnote"` field to that item. The generator assigns a stable id, places the
`[^id]` marker after the link, and collects the note at the bottom of the
README automatically. Keep it to 1–3 sentences. Use a footnote, not a longer
`desc`, for per-entry discussion.

### Markers

- A link marker is prefixed **automatically** based on the entry's link — you
  do not add anything. These come from awehelper's shared
  [`link_logos.json`](https://github.com/O957/awehelper/blob/main/src/link_logos.json)
  rules: e.g. a `github.com` repository gets the `:octocat:` marker, and a
  listed organization gets its own logo. To add a logo for a new link pattern,
  propose a rule there.
- Other markers come from the repo's `legend` (in `awesome.json`) applied via
  an item's `tags`. Use these for attributes that cannot be read from the URL.
  If the marker you want does not exist yet, propose a `legend` entry in the
  same pull request.

### Before you open the pull request

- Keep `awesome.json` valid JSON (the repo's pre-commit hooks will
  auto-format it; malformed JSON will fail the build).
- Verify your link resolves.
- Do not commit changes to `README.md` — leave regeneration to the workflow.

[^guidelines]: The author welcomes, as is the case with most (all?) of the
    author's work, comments from the audience on these guidelines. The author
    is open to revising these contribution guidelines with suggestions
    engendered via reasonable criticism and discussion.
