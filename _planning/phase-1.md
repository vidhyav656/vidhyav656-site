# Vidhya Venkatesan · Portfolio audit and revamp plan

28 December 2026 · [Live site](https://vidhyav656.tech/) · [Source baseline](https://github.com/vidhyav656/vidhyav656-site/tree/abd32ac471d0c6e3c35c35e7dcbca0c5add6cf03)

**Decision proposed for review** — Keep Jekyll and GitHub Pages. Put technical leadership and developer education on the first screen. Let real work, talks and articles show how Vidhya approaches technical problems. No framework migration, hosting move or paid service is needed for this scope.

## 1. Evidence and priorities

GitHub Pages publishes the root of main. CNAME and the site URL agree. Work stays on revamp/phase-1-audit. This document is the only planned Phase 1 change. No production rollout is included.

| Priority | Observed evidence | Action and completion test |
| --- | --- | --- |
| Before release | HTTPS loaded in Chrome and Pages reported a successful DNS check, but Enforce HTTPS was unavailable. This does not establish the cause or prove an outage. | Check Pages certificate status and the HTTP redirect independently. Record the host, certificate validity and final URL. Resolve any discrepancy separately with the owner before launch. Preserve DNS and CNAME during design. |
| High | At 1280px the sidebar bio, H1 and opening sentence repeat the frontend specialty. At 390px the same bio and Follow control precede the headline. Selected Work remains beside the menu icon. | Remove the home sidebar, use one introduction and keep a clearly labelled mobile menu. Verify that Work and the speaker invitation are easy to find at 320–390px. |
| High | Work gives the 24 international office sites one paragraph. The other example is the portfolio itself. About repeats the project and lists tools. | Expand the first story with a specific design decision, personal contribution and verified result. Keep the portfolio as a technical build note. Add a second reproducible example. |
| High | No dedicated path for event organisers. Contact invites frontend projects. LinkedIn appears on Contact and in the footer, absent from the visible author links. | Add a speaking and community page, a visible LinkedIn link and an invitation path. An organiser should reach contact details from home within two clicks. |
| High | All five footer links for social profiles and RSS appeared unnamed in the accessibility tree. Four labels are empty in _config.yml. The feed icon in _includes/footer.html is hidden from assistive technology. | Supply visible names in config and a feed label in the include. Verify names by keyboard and screen reader with the icon font blocked. |
| Medium | Work → Previous leads to Contact and Next to Writing. _layouts/single.html includes post navigation on ordinary pages. _pages/404.md only apologises. | Limit sequential navigation to posts. Give each page one relevant next step. Add Home, Work and Writing links on 404. |
| Medium | _includes/seo.html supports descriptions, canonical links and social metadata. The default share image and avatar are blank. Site and page descriptions still lead with frontend work. | Update metadata alongside copy, add an approved 1200 × 630 fallback image, and inspect generated tags on home, one case study and one article. |
| Medium | Gemfile leaves Jekyll unversioned, .gitignore excludes Gemfile.lock and README lacks build steps. The theme is in the repo. _includes/head.html loads a third-party icon stylesheet. | Establish a Pages-compatible Ruby and dependency baseline, document tested versions, lock the development build after checking parity, and use text or small local SVGs for essential icons. |

**What worked.** Home, Work, Writing, About, Contact and all three articles rendered with one H1 each. No image missing an alt attribute was detected on those pages. This does not assess alt quality. Keep the skip links, direct contact methods, article archive, Markdown workflow and clear work button. The homepage fit the 390px viewport without horizontal page overflow.

**Scope.** Live Chrome inspection, desktop pages, phone-width home, GitHub Pages settings and targeted source review. No local Ruby build, Lighthouse scores, field metrics, complete accessibility certification or full external-link crawl. The checks below are release targets.

## 2. Homepage and content brief

**Draft opening**

> I’m Vidhya, a technical lead and community organiser in Mumbai.
>
> I work on enterprise web platforms and help developers understand how they work, from the interface to the infrastructure behind it. I also organise meetups and mentor builders.

| Order | Content | Next step |
| --- | --- | --- |
| 1 | Name, short introduction and one approved candid speaking photo | Explore my work · Invite me to speak |
| 2 | A project across 24 international office websites and a small hands-on Liferay example | Read the case study or try the example |
| 3 | One event story with a caption, role, date and public evidence | See talks and community work |
| 4 | Two selected articles, including the Jekyll publishing checklist | Browse all writing |
| 5 | A short invitation, email, LinkedIn, GitHub and RSS | Contact Vidhya |

Use a warm white background, dark ink, one deep teal accent, generous spacing and a system font. Start with a 1,120px content area and 65-character reading measure. Use a split introduction on wide screens and put text and actions before the photo on phones. Keep the menu compact and usable without hover. Use original, permission-cleared photography. Avoid stock illustrations and rotating banners.

## 3. Route and migration checklist

| Existing or proposed route | Treatment |
| --- | --- |
| / | Keep. Replace repeated bio with the introduction above. |
| /work/ | Keep. Lead with scope, role and outcome. Add /work/international-websites/ when the story is approved. |
| /speaking/ | New. Combine speaking, community organising, mentoring and judging. Include a short speaker bio and invitation link to /contact/. |
| /writing/ | Keep archive and year links. Feature practical AI, platform maintenance and developer education as material becomes available. Add a newsletter link only once public and verified. |
| /about/ | Keep. Explain progression from frontend to leading platform work. Include a short personal community story. |
| /contact/ | Keep direct email and LinkedIn. Ask organisers for topic, date, format and audience. No form backend needed. |
| /blog/jekyll-portfolio-publishing-checklist | Retain exact slug. Link from the portfolio build note. |
| /blog/editable-liferay-promo-card | Retain exact slug. Link from Work as an implementation example. |
| /blog/boost-your-web-dev-career-with-your-github-profile | Retain exact slug. Check references and link from mentoring material. |
| /404.html, /feed.xml, /robots.txt, /sitemap.xml | Preserve. Verify output after building and after launch. Keep the error page out of the sitemap. |

Before editing, export the current sitemap and crawl linked internal URLs and fragments. Compare against the candidate build, including legacy links beyond this sample. Keep /blog/:slug and trailing slash behaviour. If a move becomes unavoidable, record old and new URLs, implement a tested Pages-compatible redirect and update internal references.

## 4. Implementation sequence

1. **Baseline and copy · 1–2 days.** Developer records the deployed SHA, screenshots, routes and build environment. Run `bundle install`, `bundle exec jekyll build --trace` and `bundle exec jekyll serve` in a clean checkout. Check generated output against Pages. Vidhya reviews public wording, role boundaries, photos, talk links and project claims. Use only public examples. Omit client internals, unverified metrics and implied endorsements.
2. **Prototype · 1–2 days.** Build mobile and desktop versions of Home and Work on the branch. Update index.html, _layouts/home.html and _data/navigation.yml. Isolate portfolio styles in a small Sass partial imported last in assets/css/main.scss. Keep article layouts stable. Review at 390 and 1280px before extending.
3. **Content and templates · 2–3 days.** Update _pages and add _pages/speaking.md. Use _data/events.yml for date, event, role, topic, URL, image and alt text. Hide missing fields. Use a shared event include. Write each case as problem, responsibility, decision, trade-off, evidence and lesson. Fix pagination, footer, metadata and 404. Keep the existing feed and sitemap plugins. Check that the planning directory is absent from generated output.
4. **QA and review · 1–2 days.** Build in a clean environment. Run link, accessibility and performance checks below. Record before/after screenshots and test results in the review. Present a non-production preview. Stop for release approval.

Estimated effort is 5–9 working days, assuming content and photos are available. Defer search, a separate resources library and custom analytics until usage warrants them.

## 5. Acceptance and release

- Check 320, 390, 768, 1024 and 1440px, 200% zoom, current Chrome, Safari and Firefox. Test menu open, close, Escape, focus return, skip links, headings, code blocks, mail links and footer names. No clipped controls or horizontal page scrolling. Aim for WCAG 2.2 AA, including 4.5:1 body text contrast. Require manual keyboard review and zero serious or critical automated accessibility findings.
- Require all baseline URLs to resolve as intended, zero broken internal links and a useful genuine 404. Inspect unique titles, descriptions, canonical host, social previews, sitemap and feed. Check existing JSON-LD before adding Person or Article fields to avoid duplicates.
- Use sized responsive WebP or AVIF photos with fallbacks. Lazy-load below the fold. Target a hero under 200 KB. Compare the median of three mobile Lighthouse runs per template, aiming for performance ≥90. Where sufficient field data exists, target p75 LCP ≤2.5s, INP ≤200ms and CLS ≤0.1.
- After explicit approval only, refresh the baseline SHA, reconcile changes on main, rerun checks, review the file diff and merge through a PR. Confirm Pages deployment, HTTPS, home, three articles, contact and mobile menu. If critical routes, rendering or contact break, revert the release through a reviewed revert PR and recheck the previous version. Never force-push main.
- At 30 days, compare relevant enquiries, speaking invitations and article discovery with the prior month where available. Analytics is disabled in the current config. Use existing data or a manual tally. Review links and featured work quarterly.
