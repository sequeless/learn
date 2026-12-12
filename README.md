# learn

`learn` is a Jekyll site for the Learn course, a crash course on the ideas behind Sequeless. GitHub Pages serves it at `https://sequeless.org/learn/`. The course is for a full-stack web developer.

## Build and test

Prerequisites: Ruby 3 with Bundler.

```bash
bundle install
bundle exec jekyll build
```

To preview the site, run `bundle exec jekyll serve` and open `http://localhost:4000/learn/`.

## Status

The course has six parts and 20 lessons. The site is built and published from the `main` branch.

## Documentation

- [`glossary.md`](glossary.md): the terms that the course teaches. It links to the system glossary for the Sequeless terms.
- [`AGENTS.md`](AGENTS.md): the decisions and rules for the lessons.

## Related repositories

- `sequeless-home`: the guidance for all Sequeless repositories, and the specification of this course.
- `sequeless.github.io`: the product site. It links to this course.
- `sequeless-prototype`: the prototype that the hands-on lessons run against.
- `sequeless-ontology`: the `reference.ttl` file that the examples use.
