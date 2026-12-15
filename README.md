# presidium-layouts-base

This repo makes up the `layouts` portion of the Presidium System Level Theme, and contains the officially support theme features.
For more info on Hugo Themes see the official Hugo documentation [here](https://gohugo.io/hugo-modules/theme-components/)

# Getting Started

### Method 1 - Just using the Presidium Themes in your Hugo site (Default)

Update the `config.yml`:

```
module:
  imports:
  - path: github.com/spandigital/presidium-styling-base
  - path: github.com/spandigital/presidium-layouts-base
```

### Method 2 - Working on contributing to this repo in local development.

1. Clone the theme
1. Clone the [presidium-test-validation](https://github.com/SPANDigital/presidium-test-validation) repo. We use the `presidium-test-validation` repo as the styling and functionality test bed, where we throw all the officially supported features in with the kitchen sink, so that we can validate every theme change has no unintended effects.
1. Open the `go.mod` file in your `presidium-test-validation` clone.
1. Add the following to the bottom of your `go.mod` file, and update the path after the arrow to the correct path where you cloned the theme layout:

```
replace github.com/spandigital/presidium-layouts-base => /{path-on-your-machine}/presidium-layouts-base
```

4. Run a refresh and then build the docset with Hugo:

```
make refresh
```

If you don't have the Makefile in your docset, then you can copy it from [here](https://github.com/SPANDigital/presidium/blob/develop/templates/default/Makefile)
Then run

```
make serve
```

Your served site should be available on `localhost:1313`.

---

## Conventional Commits

At SPAN we use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) to make our commit messages more useful.

## Semantic Releases

This repository uses [Semantic Release](https://semantic-release.gitbook.io/semantic-release/) tool to automate version management and package publishing.

Upon merging into to the main or develop branch, Semantic Release tool will:

- Calculate the new release version based on the commits
- Create a git commit and a git tag for the release
- Create a Release with release notes from the commit messages
- Create and publish the container images

---

## Branching

This repo uses trunk-based development (TBD).
If you are not familiar with TBD, then please read this [article](https://www.optimizely.com/optimization-glossary/trunk-based-development/).

Other TBD articles:

- [Trunk based development - pros and cons](https://medium.com/@sabri.mutlucag/trunk-based-development-pros-cons-and-why-you-should-consider-adopting-it-81cd7c24626c)
- [Why I love TBD](https://medium.com/@mattia.battiston/why-i-love-trunk-based-development-641fcf0b94a0)
- [A complete guide to TBD](https://medium.com/@SplitSoftware/a-complete-guide-to-trunk-based-development-2b335f57d286)

In summary:

- `main` ⇾ release versions created from main.
- `develop` ⇾ the develop branch should NOT exist in this repo.
- `branch` ⇾ branch directly off main.  
  **Branch prefixes** : prefix your branch with the type of work done in the branch, eg.:
  - `feat/` : feature.
  - `fix/` : fixing a bug.
  - `chore/` : mundane update chore.
  - `refactor/` : restructuring or cleaning-up code but no functional additions.

Make sure to include:

- Any necessary feature flags, and set the default behaviour as DISABLED until the team agrees to change that.
- Code unit tests as far as possible.

---

# Advanced Configuration

## Custom Output Formats

### Embed

The `Embed` output format generates an embeddable version of a section or article that's appropriate for embedding content in an `iframe`.

**Usage**

```yaml
# config.yml
...
outputs:
  page:
    - html      # -> output: index.html
    - embed     # -> output: embed.html
  section:
    - html      # -> output: index.html
    - embed     # -> output: embed.html
```

### Atom

The `Atom` output format publishes an Atom feed of the site's latest dated pages at `/feed.xml`, built from `layouts/home.atom.xml`. [Feed Notify](https://github.com/SPANDigital/feed-notifier) reads it and posts new pages to Slack. It is off until a site adds it to its home outputs.

**Usage**

```yaml
# config.yml
...
outputs:
  home:         # a site's list replaces the theme's, so keep the theme's outputs too
    - html
    - navigation
    - searchmap
    - pdf
    - frontmatterschema
    - atom      # -> output: feed.xml
params:
  feed:
    enabled: true                   # false publishes the feed with no entries
    title: SPAN Digital | Chronicle # default: the site title
    subtitle: The latest news from around SPAN
    limit: 50                       # number of entries, default 50
    # sections: true                # also list sections that set date; default false
    # icon: images/favicon.ico      # default: params.favicon
```

A page is included only if it has a `date`, and its `status` is not Draft or Archived. With `sections: true`, a section (`_index.md`) is also included if its own front matter sets `date`. Each entry has the title, link, author (the name from `data/employees.yml`, matched by `official_email`, else the `author` email), dates, section and tags, `description` and thumbnail. The entry `id` is the page permalink and `updated` is the page `date`, so moving a page or changing its `date` makes it a new entry.

## Frontmatter Validation

Build-time validation of Hugo page frontmatter against a YAML schema. Features include:
- Schema-driven field configuration with type system
- Multi-source config attribution (tracks which module contributed each field)
- Automatic schema generation from Hugo params

**Documentation**:

| Doc | Audience | Purpose |
|-----|----------|---------|
| [FRONTMATTER.md](FRONTMATTER.md) | All | Type system, validators, architecture |
| [FRONTMATTER_CONFIGURATION.md](FRONTMATTER_CONFIGURATION.md) | Content developers | Field configuration guide with examples |
| [FRONTMATTER_COORDINATION.md](FRONTMATTER_COORDINATION.md) | Module developers | Schema regeneration guidance |
