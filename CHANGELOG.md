## 2025-06-30
### Refactor
- Preserve casing of file paths in search map to be usable by case-sensitive file systems. @lourensv https://spandigital.atlassian.net/browse/PRSDM-8446

## 2025-04-08
### Refactor
- Remove Snippet output format superceded by Embed. @DustinFischer https://spandigital.atlassian.net/browse/PRSDM-7807

## 2025-01-21
### Feature
- Add Snippet output for standalone articles in isolated contexts. @DustinFischer https://spandigital.atlassian.net/browse/PRSDM-7122

## 2025-01-23
### Feature
- github action to auto generate semantic release for main.
- added pr title linting from https://github.com/SPANDigital/presidium-theme-website/commit/e940f801c5d29bcc479c3f6cc17b5b95ac2ef30d
- updated readme
@Quantumplate [PRSDM-7228](https://spandigital.atlassian.net/browse/PRSDM-7228)

## 2025-01-27
### Fix
- Update presidium.js version for local and open source usage. @Zalaras https://spandigital.atlassian.net/browse/PRSDM-7167

## 2025-07-16
### Feature
- Added base styling partial to enable custom styling. The type-class partial is used to isolate class level styling that is shared across repos. This allows for e.g. styling blog articles without affecting non blog articles. @thebulmad [PRSD-8528](https://spandigital.atlassian.net/browse/PRSDM-8528)

## 2025-09-26
### Fix
- Update presidium.js version with left menu navigation fixes. @DustinFischer https://spandigital.atlassian.net/browse/PRSDM-8871

## 2026-05-21
### Fix
- Resolve duplicate URLs in searchmap.json. Additive only - kind: "branch" | "leaf". @christopherbrunsdon https://spandigital.atlassian.net/browse/PRSDM-9079

## 2026-06-03
### Feature
- Replace Bootstrap glyphicon chevron/info/external icons with inline Lucide SVGs. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11023

## 2026-06-17
### Feature
- Increase Presidium app load priority and de-prioritise Mermaid load priority. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11134

## 2026-06-26
### Fix
- Updated menu icon to SVG. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-10689

## 2026-07-28
### Feature
- Apply dark mode class on page load. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11352


## 2026-08-17
### Fix
- Route the heading permalink toast through the enterprise Isambard toaster so it no longer renders behind the navbar. @yandisakat https://spandigital.atlassian.net/browse/PRSDM-11481

## 2026-08-19
### Refactor
- Remove the inline side nav positioning script now that the sticky header offset is handled in CSS. @FabioSol https://spandigital.atlassian.net/browse/PRSDM-10751


## 2026-08-20
### Fix
- Skip the navigation script tag during frontmatter schema generation so `make frontmatter` builds no longer fail. @Zalaras

## 2026-08-27
### Fix
- Remove the divider rendered under a section's title and intro body so sections no longer show a light border above the article bar. @dev-pieter https://spandigital.atlassian.net/browse/PRSDM-11598

## 2026-08-28
### Feature
- Add an opt-in `params.logo_dark` to swap the title bar logo when dark mode is active. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11356

## 2026-09-04
### Feature
- Expose the page's section chain so the WYSIWYG editor can render a breadcrumb. @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11850

## 2026-09-17
### Fix
- Added functionality to prevent article content from being displayed before the editor is loaded @kelvinmanley https://spandigital.atlassian.net/browse/PRSDM-11869

## 2026-10-31
### Feature
- Add a `bundle_file` frontmatter field type for a file stored in the article's own folder, with build-time validation of its path and extension. @FabioSol https://spandigital.atlassian.net/browse/PRSDM-12471

## 2026-12-08
### Feature
- Add `params.articleBar.controls.like` so a module can remove the Like button from the article bar. Unset keeps it enabled. @FabioSol https://spandigital.atlassian.net/browse/PRSDM-11263

## 2026-12-09
### Feature
- Ship the Atom feed template (`/feed.xml`) and its output format from the theme, so a site gets a feed by adding `Atom` to its home outputs instead of copying the template. `params.feed.sections: true` also lists sections that set their own `date`. @luthandombuyane-bit https://spandigital.atlassian.net/browse/PRSDM-12716 https://spandigital.atlassian.net/browse/PRSDM-12788
