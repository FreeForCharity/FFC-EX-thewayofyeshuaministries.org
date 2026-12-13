# The Way of Yeshua Ministries Website

Next.js 16.0.7 single-page website for [The Way of Yeshua Ministries](https://thewayofyeshuaministries.org) Inc., a 501(c)(3) Christian ministry based in Sun City, Arizona.

- **Production**: https://thewayofyeshuaministries.org (apex domain — currently still on customer host)
- **Staging**: https://staging.thewayofyeshuaministries.org (this repo, deployed via GitHub Pages)
- **Hosted free** by [Free For Charity](https://freeforcharity.org), a 501(c)(3) supporting nonprofit organizations.

## Manage this site

The "Manage this site" link in the website footer points here. Anyone on the charity's team who
wants to change the website starts with this section.

### Site owners: the charity's staff and board

You decide what the site says. You do not need to know any code. You describe a change in plain
English to an AI assistant, check the preview, and approve it.

1. **Get access.** Create a free GitHub account with two-factor sign-in turned on, then ask FFC
   to add you to this repository. Then
   [accept the repository invitation](https://ffcadmin.org/site-owner/accept-invitation/).
2. **Set up your AI assistant once.** Follow
   [Edit your charity's website](https://ffcadmin.org/site-owner/). It covers the one-time AI assistant and GitHub
   setup. When it asks which repository to use, give it `FreeForCharity/FFC-EX-thewayofyeshuaministries.org`.
3. **Take the training.** [Site owner training](https://ffcadmin.org/site-owner/training/) covers making a first edit,
   previewing it and publishing it safely.
4. **Look up common changes.** The [common edits cookbook](https://ffcadmin.org/site-owner/common-edits/) shows how to update
   contact details, add an event, or swap a photo.

The optional FFC helper skills give your assistant FFC's rules and steps:

- Claude: <https://github.com/FreeForCharity/FFC-IN-Claude-Plugins>
- Gemini: <https://github.com/FreeForCharity/FFC-IN-Gemini-Gems/releases/download/latest/free-for-charity-helper.zip>

### Site managers: volunteers who make larger changes

You work in this repository directly, with an AI coding assistant or by hand.

- [Web developer training](https://ffcadmin.org/training/web-developer/)
- [Developer environment setup](https://ffcadmin.org/developer-environment-setup/), with separate guides for each AI coding
  tool
- [All FFC guides](https://ffcadmin.org/guides/)

### Getting help

The help section of [Edit your charity's website](https://ffcadmin.org/site-owner/) explains how to reach FFC,
including by text message. Please don't post personal details in GitHub issues; this repository
is public.

## What the site covers

The site documents the ministry's mission and outreach programs:

- **Mission & Teachings** — homepage hero, mission statement, embedded YouTube teaching, gallery, scripture banner
- **Prison Program** — outreach providing communion and Holy Day supplies to incarcerated people
- **Build the Church** — capital campaign for the ministry's church building
- **Sponsor a Tiny Home** — affordable housing project for people in need
- **Automobile Donation Program** — vehicle repair and donation to people who need a car
- **Support This Ministry** — general giving page
- **Contact** — phone, email, mailing address, hours, contact form
- **Ask a question** — a helper on every page that turns a plain-language question into links to the pages that answer it (see [Site helper](#site-helper))

## Tech stack

- **Framework**: Next.js 16 (App Router) with static export (`output: 'export'`)
- **Language**: TypeScript (strict)
- **Styling**: Tailwind CSS
- **Testing**: Jest + Testing Library, Playwright, jest-axe (a11y)
- **Hosting**: GitHub Pages with custom domain (CNAME → `freeforcharity.github.io`)

## Local development

```bash
pnpm install
pnpm run dev
```

Build for production:

```bash
pnpm run build
```

Run the full check suite locally before committing:

```bash
pnpm run format
pnpm run lint
pnpm test
pnpm run build
pnpm run test:e2e
```

## Project structure

```
src/
├── app/
│   ├── layout.tsx              # Root layout, metadata, fonts
│   ├── page.tsx                # Homepage entrypoint
│   ├── home-page/              # Homepage section composition
│   ├── prison-program/         # /prison-program
│   ├── build-the-church/       # /build-the-church
│   ├── sponsor-a-tiny-home/    # /sponsor-a-tiny-home
│   ├── automobile-program/     # /automobile-program
│   ├── support-this-ministry/  # /support-this-ministry
│   ├── privacy-policy/         # /privacy-policy
│   ├── cookie-policy/          # /cookie-policy
│   └── terms-of-service/       # /terms-of-service
├── components/
│   ├── header/                 # Sticky navigation
│   ├── footer/                 # Footer with contact + socials
│   ├── home-page/              # Homepage sections (Hero, Mission, Gallery, ...)
│   ├── cause-page/             # Shared subpage template
│   ├── cookie-consent/         # GDPR cookie banner
│   ├── google-tag-manager/     # Analytics
│   ├── site-helper/            # "Ask a question" helper
│   └── ui/                     # Generic UI primitives
├── data/                       # Content modules (programs, blog posts, site index, ...)
└── lib/                        # Helpers (fonts, basePath, site search)
public/Images/yeshua/           # Ministry images captured from live site
```

## Site helper

Every page carries an **Ask a question** button. A visitor types what they are
looking for — "how do I donate a car", "what is your phone number" — and gets
back links to the pages that answer it. When nothing matches, the helper offers
the ministry's phone number and email rather than guessing.

It runs entirely in the visitor's browser. There is no AI service behind it, no
API key, and no cost: the site is a static export, so the question never leaves
the visitor's device and nothing is logged.

Where the blog has covered a subject, the helper also quotes it — the
ministry's own paragraph, with a link to the full teaching. Nothing is
generated or paraphrased: the words shown are the words that were written.
Questions about faith always get an invitation to contact the ministry
directly, whether or not anything matched.

Four files keep it accurate:

| File                              | What it holds                                          |
| --------------------------------- | ------------------------------------------------------ |
| `src/data/site-index.ts`          | Every page the helper can offer, and its keywords      |
| `src/lib/siteSearch.ts`           | The matching itself — scoring, ranking, and cut-offs   |
| `src/lib/teachings.ts`            | Cutting the blog into quotable paragraphs — build only |
| `src/app/teachings.json/route.ts` | Publishes the result as a static file                  |

**When you add a page, add it to `site-index.ts`** — a route that is not listed
there cannot be found by anyone asking for it. Blog posts are pulled in
automatically, and program descriptions are read from `src/data/programs.ts`.

**Never import the blog posts from a client component.** The teachings reach
the browser as `/teachings.json`, built alongside `robots.txt` and
`sitemap.xml` and fetched only when a visitor opens the panel. That keeps two
promises: unpublished drafts stay out of the browser entirely, and the blog —
the largest thing on the site — is not loaded on pages nobody searched from.
Importing `src/data/blog-posts.ts` into client code breaks both at once.

**When a real question finds the wrong page**, add the words the visitor
actually typed to that entry's `keywords`, then add the question to
`__tests__/lib/siteSearch.test.ts` so it stays answered.

## Hosting & contributors

This site is built and maintained by **Free For Charity** as part of its mission to host websites for verified 501(c)(3) nonprofits at no cost. See [Free For Charity](https://freeforcharity.org) for details on the program.

## License

Apache-2.0 (codebase) — see [LICENSE](./LICENSE).

## Template guides

This repo was created from `FreeForCharity/FFC_Single_Page_Template`. Template-level guides retained for reference:

- [Quick Start Guide](./QUICK_START.md)
- [Template Usage Guide](./TEMPLATE_USAGE.md)
- [Content Replacement Guide](./CONTENT_REPLACEMENT_GUIDE.md)
- [Testing Guide](./TESTING.md)
- [Responsive Design Guide](./RESPONSIVE_DESIGN.md)
- [Naming Conventions](./NAMING_CONVENTIONS.md)
- [Deployment Guide](./DEPLOYMENT.md)
