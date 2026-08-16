# LDS Clerks

Public training resources for **ward clerks** and the **stake clerks** who orient them. Built as a [GitHub Pages](https://pages.github.com/) site with [Jekyll](https://jekyllrb.com) and the [Just the Docs](https://just-the-docs.github.io/just-the-docs/) theme.

**Live site (after deploy):** https://walkingriver.github.io/lds-clerks/

## Contents

| Page | File | Purpose |
| --- | --- | --- |
| [Home](index.md) | `index.md` | Landing page and navigation |
| [Readiness Guide](readiness-guide.md) | `readiness-guide.md` | Handout for newly called ward clerks |
| [Training Follow-Up](training-follow-up.md) | `training-follow-up.md` | Check-in after a few weeks of service |

## Disclaimer

Not an official publication of The Church of Jesus Christ of Latter-day Saints. Content summarizes and links to official Church instructions. When in doubt, follow [ChurchofJesusChrist.org](https://www.churchofjesuschrist.org) and your stake clerk.

## Local development

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Open [http://localhost:4000/lds-clerks/](http://localhost:4000/lds-clerks/).

## GitHub Pages deployment

1. Push this repo to GitHub (`walkingriver/lds-clerks` or your org).
2. In the repo: **Settings → Pages**.
3. **Build and deployment → Source:** Deploy from a branch.
4. **Branch:** `main` / `/ (root)`.
5. Save. The site builds in a minute or two.

If this is a project site under `walkingriver.github.io`, the URL is `https://walkingriver.github.io/lds-clerks/`. Update `baseurl` in `_config.yml` if you use a custom domain or org Pages layout.

## Contributing

Edits to the markdown guides are the main maintenance surface. Keep official Church links current. Mark local or stake-specific practices clearly (the readiness guide’s service calendar is an example).

## License

Content is offered for use in Church service. No warranty. Official Church materials remain authoritative.
