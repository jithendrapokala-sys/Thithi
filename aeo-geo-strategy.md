# AEO / GEO strategy for thithi.in

Prepared 2026-12-19 using the `seo-aeo-geo` skill.

## Data gaps (read first)

- **AI visibility was not tested.** I did not query ChatGPT, Perplexity, Gemini or Claude with the priority queries. Section 1 therefore has no citation data. Run the test in section 6 yourself.
- **Live `robots.txt`, `llms.txt` and `sitemap.xml` could not be fetched** from this environment. The repo has none of them (no `public/` folder existed), so they are very likely absent live. Verify after deploy.
- The page was reviewed from the repo's `index.html` and a rendered-text fetch of the live homepage. No rendered-HTML or Rich Results Test was run.
- The founder's name appears as "Jiithndr" on the page. The schema I added uses "Jiithendra Pokala". **Confirm the spelling you want AI to learn.**

## 1. Current AI visibility audit

Not measured (see gaps). Working assumption: low, because the site is a single page with no meta description, no schema, no llms.txt and no sitemap.

## 2. Five-layer scorecard (before changes, from the code)

| Layer | Before | After this branch | Notes |
|---|---|---|---|
| 1. Extractable content | Weak | Unchanged | Headings are slogans, not questions. No FAQ. Single page. |
| 2. Citation worthiness | Weak | Unchanged | Testimonials are anonymous. No methodology page. No dates. |
| 3. Structured data | None | Basic | Organization, Person, WebSite JSON-LD added. |
| 4. AI-readable access | None | Basic | llms.txt, robots.txt (AI bots allowed), sitemap.xml, meta description, canonical, OG tags added. |
| 5. Entity signals | Partial | Slightly better | Social links now in `sameAs`. No Wikidata. NAP not consistent across profiles (unchecked). |

## 3. Priority queries (what AI should cite thithi.in for)

1. What is Business Timing Intelligence?
2. What is pre-commitment decision intelligence?
3. How do I choose an auspicious date for a business launch or signing?
4. What is Krishnamurti Paddhati (KP) astrology used for in business?
5. KP astrology vs Vedic astrology for business timing
6. How is numerology used to assess business partner compatibility?
7. Who offers business muhurta / timing consulting in Hyderabad?
8. Astrology consultant for CEOs and founders in India
9. What is the Placidus house system and why does KP use it?
10. Who was K. S. Krishnamurti?
11. Who was Placidus de Titis?
12. How to evaluate an executive hire using numerology
13. Is business astrology a substitute for due diligence? (answer: no, see disclaimer)
14. What is Thithi.in?
15. Who founded Thithi.in?

## 4. Remediation plan

### Done on this branch
- `public/llms.txt`, `public/robots.txt`, `public/sitemap.xml` (Vite copies `public/` into the build)
- Meta description, canonical, robots meta, Open Graph and Twitter card tags
- JSON-LD: Organization, Person (founder), WebSite

### Next (needs your content, so not done)
1. **Add a visible FAQ section** answering priorities 1, 2, 13 and 14 in 1 to 3 sentences each, then add FAQPage schema. Only mark up real questions with real answers.
2. **Rewrite section headings as questions**, e.g. "What is Business Timing Intelligence?" with a one-sentence definition first.
3. **Add a methodology page** explaining what inputs each module uses and what the output looks like. This is the biggest citation-worthiness gap.
4. **Add an og:image** (1200x630). Not added because no suitable asset exists in the repo.
5. **Attribute testimonials** where clients permit, or describe them as anonymized. Named, verifiable proof beats anonymous quotes.
6. **Founder page** with credentials, linked profiles, and consistent name spelling everywhere.
7. **Consider separate URLs** for each module. One anchored page limits what AI can cite per topic.
8. **Rendering:** content is in static HTML, which is good. Keep it that way if you move fully to React.
9. **Entity:** keep name, address and phone identical across LinkedIn, YouTube, Instagram, Facebook and Google Business Profile. Create a Google Business Profile if eligible.

### Claims caution
The site makes decision-influencing claims based on astrology and numerology. Keep the existing disclaimer visible and avoid outcome guarantees. Specific numbers (success rates, client counts) should only be published if you can back them.

## 5. Roadmap

| When | Task |
|---|---|
| Week 1 | Merge branch, confirm `/llms.txt`, `/robots.txt`, `/sitemap.xml` load; submit sitemap in Google Search Console and Bing Webmaster Tools; validate JSON-LD |
| Weeks 2 to 3 | FAQ section + FAQPage schema; question-style headings; og:image |
| Weeks 4 to 6 | Methodology page; founder page; split modules into own URLs and add them to sitemap and llms.txt |
| Ongoing | Publish 1 to 2 explainers per month on the priority queries, with author and date |

## 6. Re-test schedule

Quarterly (next: March 2027). For each priority query, ask ChatGPT, Perplexity, Gemini and Claude with search on. Record whether thithi.in is cited, which competitors are, and the date. Save results in this file.
