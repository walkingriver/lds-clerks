# Ward and Stake Clerk Training

Training handouts for **ward clerks** and the **stake clerks** who train them.

**Live site:** <https://walkingriver.github.io/lds-clerks/>

**Español:** [Capacitación para secretarios de barrio y de estaca](es/) (<https://walkingriver.github.io/lds-clerks/es/>)

## Guides

- [Readiness Guide](readiness-guide.md): give when a clerk is newly called
- [Training Follow-Up](training-follow-up.md): give a few weeks into service
- [Official Resources, Classified](official-resources.md): current official handbook chapters and Help Center articles for ward and stake clerks, in eight categories, checked December 17, 2026

## Authority

Not an official publication of The Church of Jesus Christ of Latter-day Saints. Follow the [General Handbook](https://www.churchofjesuschrist.org/study/manual/general-handbook) first. Where the handbook is silent, or stake, area, or Church leaders say otherwise, follow that.

Some sections describe what **Citrus Ridge Florida Stake** does as one example. Your stake may do things differently. Ask your stake clerk.

Note: TechWiki and the Tech Forum were announced for decommissioning December 15, 2026, TechWiki content moved to the Help Center; no migration path was announced for Tech Forum discussions, so do not expect old forum threads there. The main tech.churchofjesuschrist.org wiki and forum links now redirect to a training page, but the techa.churchofjesuschrist.org mirror still served the wiki and forum when checked December 17, 2026. The guides link the Help Center first and the techa mirror second, labeled unofficial, because it may disappear at any time.

## Local development

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open [http://localhost:4000/lds-clerks/](http://localhost:4000/lds-clerks/).

## Deploy

Push to GitHub:

```bash
git push -u origin main
```

Then in the repo: **Settings, Pages, Deploy from branch, `main` / `/ (root)`**.

The site will be live at <https://walkingriver.github.io/lds-clerks/> in a minute or two.
