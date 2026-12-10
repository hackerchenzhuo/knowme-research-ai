# Website updates

## 2026-12-11 (Paper Radar 1.4.10 submitted for review)

- Custom keywords automatically recognize common singular and plural forms to reduce missed papers.

## 2026-12-11 (Paper Radar 1.4.9 submitted for review)

- Fixes singular keyword matching for plural titles and restores missing subscription papers.

## 2026-12-10 (Paper Radar 1.4.8 submitted for review)

- Recognizes verified industrial researchers and their historical affiliations.
- Fixes cooldown notices and clearly labels incomplete search results.

## 2026-12-10 (Paper Radar 1.4.7 submitted for review)

- Improved looped-model and efficiency recognition for ranking.
- Improved author affiliations and background checks in search results.

## 2026-12-08 (Paper Radar 1.4.6 submitted for review)

- Improved related-submission detection and first-submission aging.
- Added institute icons and corrected small or mismatched marks.

## 2026-12-08 (Paper Radar 1.4.5 submitted for review)

- The institution list shows a default score when topic evidence is limited.
- Added more research institutions and improved name matching.

## 2026-12-03 (Paper Radar 1.4.3)

- Describe Paper Radar 1.4.3: closely related first-author papers within 30 days count as one reading choice (the credit lift and the score are shared by their number, up to three papers), only the earliest of them counts as collaboration-credit evidence, and topic exclusions accept the reader’s own keywords. Refresh the interface gallery, the workbench image and the README preview with the current build.

## 2026-12-02

- Describe Paper Radar 1.4.2 as the latest version. A catalogue researcher on a paper that lists only other institutions is identified when two coauthors of their earlier verified papers are on the byline (a move, or an affiliation string the matcher cannot read); affiliation checks read numbered affiliation lines after the abstract and grouped addresses, and cover every paper on the current page; cards gain an arXiv abstract-page button and drop the Tier label from institution tags. The paper does not include the two-coauthor rule.

## 2026-12-01

- Describe Paper Radar 1.4.1 as the latest version; the Chrome Web Store publishes new versions after review, and installed copies update automatically.
- Version 4 of the KnowMe Paper Radar paper, which replaced the pending 28 November submission on arXiv, describes the score as one system and includes the technical-report rule; the score cards on the Radar pages cite its Figure 17 again.

## 2026-11-29

- Describe Paper Radar 1.4.1, submitted to the Chrome Web Store on 29 November 2026 and published automatically after review; 1.4.0 is the public store version as of this date. On a technical report with a collective byline such as “Kimi Team”, authors whom the catalogue places at the byline’s institution count as identity-bound and at least at a senior author’s weight; namesakes placed elsewhere stay unscored.
- Redraw the three score cards on the Radar pages on the 27 November 2026 snapshot with this rule: RRSI ranks 12th of 21,783 papers, GenMem 432nd–445th and Kimi K3, an institutional report with three members bound through its byline, 145th–150th. The cards no longer cite a figure number of the arXiv paper, whose versions do not include the rule.

## 2026-11-28

- Describe Paper Radar 1.4.0, submitted to the Chrome Web Store on 28 November 2026 and published automatically after review; the public store version is 1.3.2 as of this date. Author credit adds the 2026 AMiner AI 2000 lists and, at the lowest level, high-output AI faculty of the sixty leading CSRankings departments (the CSRankings table is downloaded on the reader’s device and is not shipped); topic matching separates a paper’s own contribution from passing mentions; collaboration credit, shared by byline position over up to two rounds, enters the score only as a small capped share; credited authors are shaded in the byline.
- Record version 4 of the KnowMe Paper Radar paper, submitted to arXiv on 28 November 2026 to replace version 3; the paper links on this website show it once arXiv announces it. It describes release 1.4 and a pre-declared check on the already-opened September–October months, in which collaboration credit did no better than activity-matched random seeds. Figures 1, 2, 5, 16 and 17 cited on this website keep their numbers; the Figure 2 caption on the Radar pages now matches version 4.
- Add the CSRankings table download through jsDelivr and the AMiner and CSRankings credits to the Paper Radar privacy page.

## 2026-11-26

- Record version 3 of the KnowMe Paper Radar paper, submitted to arXiv on 25 November 2026 to replace version 2; the paper links on this website show it once arXiv announces it. It describes the data scale as a design point set by each reader’s scope, checks whether the early-citation result merely tracks the prominence of authors, explains where every scoring constant comes from (only three were fitted to outcomes, and all 151 of the 224 tuning forms that met both declared constraints beat relevance alone on the fitting months), and cites 25 more research papers while dropping its citations of four research-tool websites, a GitHub repository and a blog post. In the appendix, the word cloud of the 100 leading expressions becomes a term map (Figure 29) that places them by the reading directions that use them.
- Drop the paper version from the README’s sealed-test summary and from the Chinese Radar page; Figures 1, 2, 5, 16 and 17 cited on this website keep their numbers in version 3.

## 2026-11-25

- Keep the earlier drawing of README Figure 1 and remove its two error bars; the fitted growth rates stay printed on the bars.
- Add the held-out evidence figure (Figure 5 of the paper) to the Chinese and English Radar pages: identity states and credit levels against early-citation hits, the gain of each month’s top tenth over relevance alone, and the trade-off between credit and newcomer winners. The figure prints estimates only; grey cells mark gains whose 95% interval includes zero.

## 2026-11-24

- Add four figures from the KnowMe Paper Radar paper without repeating any of them across the README and the website: arXiv growth (Figure 1) and the research-loop boundary (Figure 16) in the READMEs; the method overview (Figure 2) and the score cards (Figure 17) on the Radar pages, where the overview replaces the earlier system diagram.
- Describe the Radar ranking on the website as topical relevance weighted by identity-bound author credit, technical reports and recency, with institution and collaboration evidence shown beside the score.
- Summarize the sealed early-citation test from version 2 of the paper, now public on arXiv: papers with an identity-bound author reached the top tenth about twice as often as matched papers without one.

## 2026-11-23

- Describe Paper Radar 1.3.1, which reaches the Chrome Web Store as an update after review: topical relevance weighted by the credit of the strongest identity-bound author, a bonus and slower decay for institutional technical reports, and collaboration credit and per-direction institution profiles shown beside the score rather than inside it. The public store version is 1.2.9 as of this date.
- Update the README score description, summarize the forthcoming paper revision's sealed early-citation test, and point the Chinese README to the CLI 1.2.9 toolkit.
- Replace the README reading preview with a new English recording of Paper Radar 1.3.1: scrolling plays at 25 frames per second, and the score evidence shows how author credit weights topical relevance.
- Mark Paper Radar 1.3.1 as published in the homepage, Radar pages and READMEs: the Chrome Web Store lists 1.3.1 as the public version as of this date.

## 2026-11-21

- Publish the offline CLI 1.2.9 toolkit with its checksum and update the CLI guide and examples.
- Add arXiv paper links to the Chinese and English navigation and explain the reading problem in the Radar overview.

## 2026-11-15

- Simplify the Chinese and English READMEs with a small logo, product descriptions, installation links and usage guides.
- Use the `knowme-research-ai` website, guide and feedback links consistently.
- Clarify cache reuse, paper and version deduplication, source evidence and personal reading priorities.
- Submit Paper Radar 1.2.6 for Chrome Web Store review. It withholds author–institution mappings that need review when an external record repeats one institution list across multiple authors, and refreshes affected calculation caches while preserving papers, saved items and settings. The public store version is 1.2.5 as of this date.

## 2026-10-23

- Provide crisp 2× interface captures, separate Chinese and English previews, and moving multi-paper walkthroughs.
- Rename the display repository to `knowme-research-ai`; preserve the prior website and privacy routes.
- Refine the research terminology and preview version 1.0.5: cache retention, recent author fit, optional Scholar reference, and compact Ling-based translation.
- Install extensions through the Chrome Web Store.

## 2026-10-22

- Rotate the primary tour across three public papers and use a cross-paper Markdown reading brief throughout both product entry pages.
- Refresh the atlas display sample and recorded walkthroughs.

- Explore a broader precomputed graph with viewport culling and compact data; indexed scope and displayed nodes are separate.
- Compare three sourced papers under preset research perspectives, including institution weights, keywords and evidence.
- Explain cache reuse and bounded automatic query cleanup in the next-version preview.
- Clarify that public author and institution names do not imply endorsement or partnership.

## 2026-10-21

- Preview personal author weights and paper scores with two research perspectives on the same RRSI paper.
- Keep the public demo lightweight with precomputed outputs.
- Explain local evolution and the distinction between base evidence and personal reading priorities in both languages.
- Load the graph and motion near the viewport; pause off-screen playback.

## 2026-10-20

- Unify Paper Radar and AI Translate into one product website.
- Add complete Chinese and English pages with a discreet header switch.
- Use the Chrome Web Store RRSI example throughout the research workflow.
- Add real scrolling, evidence expansion and terminology changes, with pause, replay and manual steps.
- Refine typography, spacing, borders, controls and mobile layouts.
- Merge the existing user guide and privacy pages while preserving their URLs.
- Show contact details only on hover or keyboard focus in the footer.
- Route all extension installation and updates through Chrome Web Store.
