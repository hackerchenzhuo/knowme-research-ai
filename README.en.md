<p align="right"><sub>English · <a href="./README.zh-CN.md">简体中文</a></sub></p>

<p align="center"><img src="./assets/radar.png" width="72" height="72" alt="Paper Radar logo"></p>

<h1 align="center">KnowMe Paper Radar</h1>

<p align="center">A reading list for your research, with a trail back to the papers behind it.</p>

<p align="center">
  <a href="https://arxiv.org/pdf/2611.23702"><img src="https://img.shields.io/badge/Paper-PDF-b31b1b.svg" alt="Read the paper (PDF)"></a>
  <a href="https://hackerchenzhuo.github.io/knowme-research-ai/en/radar/"><img src="https://img.shields.io/badge/Website-KnowMe-287DB1.svg" alt="Project website"></a>
  <a href="https://github.com/hackerchenzhuo/knowme-research-ai/stargazers"><img src="https://img.shields.io/github/stars/hackerchenzhuo/knowme-research-ai?style=social" alt="GitHub stars"></a>
  <a href="https://hackerchenzhuo.github.io/knowme-research-ai/en/#research-atlas"><img src="https://img.shields.io/badge/Atlas-Explore-267F70.svg" alt="Explore the research atlas"></a>
  <a href="https://chromewebstore.google.com/detail/aneomkhamcijmfmeeegocbknklflilof?hl=en"><img src="https://img.shields.io/badge/Chrome-Install-3976A5.svg" alt="Install for Chrome"></a>
  <a href="./CLI.md"><img src="https://img.shields.io/badge/CLI-Guide-6C757D.svg" alt="Read the CLI guide"></a>
</p>

<a href="https://hackerchenzhuo.github.io/knowme-research-ai/en/radar/"><img src="./assets/radar-reading-english-1.4.3.gif" width="100%" alt="English reading preview of Paper Radar 1.4.3: scroll cached public papers, open the score evidence to see how author credit weights topical relevance, and follow the public atlas to an original arXiv source."></a>

An English-interface preview of Paper Radar 1.4.3, recorded from the local build with four public cached papers: scroll the subscription list, open the score evidence to see how author credit weights topical relevance, then follow *When Agents Slow Down* through the separate public atlas to its arXiv abstract. [Try the atlas](https://hackerchenzhuo.github.io/knowme-research-ai/en/#research-atlas)

## <img src="./assets/radar-mark-method.svg" alt="" height="19"> How paper selection works

A search for *agent memory* can turn up papers that mention memory in passing and papers that introduce a memory mechanism. Paper Radar starts with the topics you choose, their priorities, a date window and any terms you want to exclude. It ranks matching papers using their titles and abstracts, publication age, and available evidence about the authors’ earlier work and institutional affiliations.

The extension weights topical relevance by author credit:

$$
s = R \cdot M_a \cdot M_r \cdot F \cdot \Pi .
$$

- $R$ is topical relevance: matched topics, model phrases and your personal author fit. A topic term counts fully in the title, the opening sentence or a stated contribution, three quarters as a single passing mention and not at all when negated.
- $M_a = 1 + 1.25\,(1 - e^{-C/8})$ uses the credit $C$ of the strongest author whose name is bound to a person: by the paper’s own source record, by the author’s affiliation on the paper, by the catalogue placing the person at the institution a collective byline names, or by a shared coauthor with an earlier verified paper (two shared coauthors when the paper lists only other institutions, as after a move). Name-only matches are shown but earn no credit. A top author in a lead role gives $\times 1.99$, and the factor stays below $\times 2.25$. Catalogue credit comes from AMiner rankings, including the 2026 AI 2000 lists, and, at the lowest level, from high-output AI faculty of the sixty leading CSRankings departments; the CSRankings table is downloaded on your device and is not shipped with the extension. Collaboration credit counts only as a small capped share: on its own it gives at most $\times 1.21$.
- $M_r = 1.25$ for institutional technical reports, a collective byline such as “Kimi Team” or a company-led team of at least thirty authors; these reports also fade more slowly. A collective byline lists the institution’s roster, so its bound members count at least at a senior author’s weight.
- $F$ is freshness, and $\Pi$ holds the single-author and venue penalties and the share of a first-author burst: when a first author posts closely related papers within 30 days, those papers count as one reading choice, so the score keeps $1/k$ (up to three papers) and only the earliest of them counts as collaboration-credit evidence.

Collaboration credit passes from identity-bound researchers to their coauthors for up to two rounds and is shared among a joint paper’s other authors by byline position (1 for the first author, halving with each later position, ½ for the last author), so it can bring researchers outside the catalogue into view; the byline shades credited authors, deeper for more credit. In the paper’s pre-declared check on already-opened September–October 2026 papers, collaboration credit did no better than credit seeded from activity-matched random researchers, so it stays a capped design choice rather than a validated signal. Institution profiles for each research direction are shown beside the score rather than inside it. Versions up to 1.2.9, including the current CLI toolkit, instead add author fit, institution context and technical evidence to a base score.

Papers are ordered by the final raw score. The reading index shows a tie-aware percentile within the **complete eligible result pool**, before pagination or an output limit. It is a relative position under that profile, not a probability of paper quality; a one-paper or all-tied pool has no percentile.

Expand the score to inspect its supporting sources. Switching profiles reuses the same local library. Daily ranking needs no model API key.

## <img src="./assets/radar-mark-guide.svg" alt="" height="19"> Try the browser extension

1. [Install Paper Radar](https://chromewebstore.google.com/detail/aneomkhamcijmfmeeegocbknklflilof?hl=en) and select a few topics or enter your own search terms.
2. Choose a date window and refresh from arXiv. Open a result’s score breakdown to inspect the matching evidence.
3. Save a paper or switch profiles and search the cache again. Duplicate versions are grouped under the same paper identifier.

### Recent update · 1.4.8

- Recognizes verified industrial researchers and their historical affiliations.
- Fixes cooldown notices and clearly labels incomplete search results.

Version 1.4.8 was submitted for review on December 10. See the Chrome Web Store for the version available to install.

<details>
<summary>View an example paper card</summary>

<p><img src="./assets/radar-rrsi-en.png" width="88%" alt="Example Paper Radar card for RRSI showing the paper version, topic matches, and an expandable scoring section."></p>

This interface capture shows the paper’s first submission date, version, and evidence controls. [Browser guide](https://hackerchenzhuo.github.io/knowme-research-ai/en/radar/#guide)

</details>

## Local CLI

Research agents can use the command-line interface to rank a local collection and read the results as JSON Lines. Each paper record carries an arXiv identifier and version, its scores, and the source evidence. The first line describes the ranking run.

<p><img src="./assets/radar-paper-research-loop.png" width="100%" alt="Figure 16 of the paper. Left: what KnowMe supplies, namely the reading profile and date window, titles, abstracts and identifiers, author paths with their sources, and institution context. Centre: these records pass as JSONL to an agent or researcher who retrieves, plans, runs and revises. Right: outcomes are judged by reference value, reproducibility, and time and cost. A dashed arrow marks a future step from evaluated outcomes back to author context."></p>

*Where KnowMe sits in a research loop (Figure 16 of the paper). It supplies scoped evidence with source links; the agent or researcher decides what to plan, run and revise. The dashed path back from evaluated outcomes is future work.*

Download the [CLI 1.2.9 toolkit](https://hackerchenzhuo.github.io/knowme-research-ai/assets/downloads/knowme-cli-1.2.9.zip). With Node.js 22.13 or newer, run the included three-public-paper example from the extracted directory. No npm installation or model key is needed; installing the Chrome extension does not install these terminal commands.

```sh
node scripts/rank-research-papers.mjs \
  --input examples/public-papers.json --profile examples/common-profile.json \
  --from 2026-07-01 --to 2026-09-30 \
  --limit 3 --format jsonl > ranked.jsonl
```

The output separates raw-score components, technical evidence, age relief and the reading index. This example ranks only its three supplied papers; the saved 21,833-paper reference is a separate result.

The [full CLI guide](./CLI.md) covers installation, input formats, profile settings, and reading the output in another research tool.

## <img src="./assets/radar-mark-results.svg" alt="" height="19"> Research

<p><img src="./assets/radar-paper-arxiv-growth.png" width="100%" alt="Figure 1 of the paper. (a) Monthly all-arXiv and primary computer-science submissions from 2010 to October 2026, with a fitted model continuation to 2030 and its three-model range. (b) Fitted annualized growth of 9.53% for 2020–22 and 25.16% for 2023–25, an observed 36.5% rise in January–October 2026, and monthly June–October CS counts for 2025 and 2026."></p>

*Primary computer-science submissions to arXiv rose 36.5% in January–October 2026 over the same months of 2025 (Figure 1 of the paper). The dashed segment is a model continuation, not an observation.*

The study follows 174,640 acquired records. Across 58,094 papers matched to sixteen language-model research directions, 64.5% matched through the abstract alone. On fifty expert-judged retrieval tasks, supplying abstracts to the same frozen reranker raised normalized discounted cumulative gain at rank 10 from 0.412 to 0.598. These experiments explain why the tool caches abstracts alongside titles. In the paper’s sealed test on 10,386 new papers, those with an identity-bound author reached the top tenth of early citations about twice as often as matched papers without one (risk ratio 1.97). [Evaluation and system figures](https://hackerchenzhuo.github.io/knowme-research-ai/en/radar/#research-evidence)

[**KnowMe Paper Radar: Lightweight Discovery of Promising Papers in the Age of Autoresearch**](https://arxiv.org/abs/2611.23702)  
Zhuo Chen, Jian Wang, Jinjie Gu, and Lijun Wu. 2026.

<details>
<summary>Cite the paper</summary>

```bibtex
@misc{chen2026knowme,
  title         = {{KnowMe Paper Radar}: Lightweight Discovery of Promising Papers in the Age of Autoresearch},
  author        = {Zhuo Chen and Jian Wang and Jinjie Gu and Lijun Wu},
  year          = {2026},
  eprint        = {2611.23702},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2611.23702}
}
```

</details>

[Report an issue](https://github.com/hackerchenzhuo/knowme-research-ai/issues)

---

## Related tool

**KnowMe AI Translate** translates selected text and preserves Markdown and preferred terminology. [Chrome Web Store](https://chromewebstore.google.com/detail/ggbnigoglmfkdfmjggiifmfoinncblgm?hl=en)
