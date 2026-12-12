# Learn

Start at `sequeless-home` for work on any Sequeless repo. It holds the guidance that is true across all of them: `../sequeless-home/AGENTS.md`. Then read this file. This repo is a Jekyll site, so it has no GLOSSARY.md of the system. It links to the system glossary instead.

This repo holds the Learn course, a crash course on the ideas behind Sequeless. The specification is `docs/specs/learn-site.md` in `sequeless-home`. Its decisions and rules apply here. The copies below must match the specification. If they differ, the specification wins, and you tell the owner.

## Decisions

- **D5.** Do not copy the stylesheet. The layout loads `https://sequeless.org/assets/css/sequeless.css` with an absolute URL. Use the existing classes, such as `.card`, `.compare`, `.note`, `.table` and `.seq`.
- **D8.** Put the styles that only the course uses in `assets/css/learn.css`. These styles use only the CSS variables of `sequeless.css`, such as `--brand-600` and `--ink-700`. They declare no new colour, font or radius.
- **D10.** Each lesson has these sections, in this order:
  1. "You already know": one web development idea that the reader knows, and how the new idea is the same and different.
  2. "The idea": the general idea, with no Sequeless detail.
  3. "In Sequeless": where Sequeless uses the idea. It names the module, the file, the endpoint or the setting, and links to it.
  4. "Check yourself": the self-check of Rule L7.
- **D13.** Write the lessons in plain English, with the rules of `docs/agents/readme-standard.md` in `sequeless-home`: sentences of 25 words or fewer, the active voice, no contractions and no em dashes.

## Rules

- **L1.** Each lesson teaches at most one new idea. If a lesson needs more, split it.
- **L2.** Each code example is a valid document of its syntax. A Turtle example declares its prefixes, or the lesson says which prefixes it uses.
- **L3.** Each "In Sequeless" fact names a file, a type, an endpoint or a setting that a reader can find. Link to the file on GitHub on `main`, without a commit hash and without a line anchor. The owner chose this, so a link may change when the repository changes. Check each fact on `main` again before you publish.
- **L4.** Use the terms of the system glossary with their meaning, such as Ontology, Schema, Behaviour, Store and Context document. Do not define these terms again. Link to them with the full URL.
- **L5.** Say what Sequeless does not do when a reader can expect it. On `main` of each Sequeless repository, Sequeless has no triple store, no SPARQL endpoint, and no login. Hydra operations are in progress: teach them only when they are built.
- **L6.** Mark each proposal with the `.note` box and the text "Proposed, not built", as `connect-existing-systems.md` does.
- **L7.** Each lesson ends with two or three questions, with the answers in a `<details>` element. The self-check needs no script.
- **L8.** The hands-on lessons (19 and 20) give each command and the expected response. Run each command against the prototype on the branch that the lesson names before the merge.

## Layout

- `_config.yml`: the site settings. The `baseurl` is `/learn`, so every internal link uses `relative_url`.
- `_data/lessons.yml`: one entry for each lesson, in order. The home page and the lesson layout read it. A lesson page's `title` and `slug` must match its entry.
- `_layouts/`: `default.html` (the header and the stylesheets), `lesson.html` (a lesson, with the links to the previous and next lesson) and `page.html`.
- `lessons/`: one Markdown file for each lesson. Each file has the front matter `layout: lesson`, `part`, `slug`, `title` and `permalink`.
- `examples/`: the Turtle files of lesson 19, so that a reader can download them.
- `glossary.md`: the terms that the course teaches and that the system glossary does not define.

## Checks

Run these before a merge:

1. `bundle exec jekyll build` completes without errors.
2. `grep -nE '#[0-9a-fA-F]{3,8}\b|rgb|hsl' assets/css/learn.css` finds no colour value (D8).
3. Each link in the header and in each lesson opens a page, not the 404 page (`https://sequeless.org/learn/` after the merge).
4. Each Turtle example parses with a Turtle parser (L2).
5. Lessons 19 and 20 run against the prototype on the branch that they name (L8).
