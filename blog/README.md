# Publishing a blog post

Keep drafts in `blog/`, outside `docs/`. Copy `post-template.html` to start a draft and replace the uppercase placeholders (`ARTICLE_TITLE`, `ARTICLE_SLUG`, `ARTICLE_SUMMARY`, dates, direct answer, table, body, and FAQs).

## SEO & AEO Checklist before publishing
- **Title:** 50–60 chars total including ` | Rush Consulting Ltd` (no colon-split titles).
- **Meta description:** 140–155 chars, active voice, natural primary keyword.
- **Company voice:** Eleni Panagiotopoulou is the article author (Person). Rush Consulting Ltd is the publisher (Organization).
- **AEO structure:** 40–60 word direct answer right under the `<h1>`, at least one structured `<table>`, and an `#faq` section matching the `FAQPage` JSON-LD 1:1.
- **Regulatory fact-check (Gate 1):** Keep the uncommitted draft under blog/ with noindex. Give Elena or Kostas a Markdown review document with sign-off questions and claims first, followed by the full rendered article. Publish after approval.

## Publish steps
1. Copy the approved file to `docs/articles/<slug>/index.html` and remove `<meta name="robots" content="noindex">`.
2. Add the article card to `docs/articles/index.html`.
3. Add `https://rushconsultingltd.com/articles/<slug>/` to `docs/sitemap.xml` and request indexing in Google Search Console.
