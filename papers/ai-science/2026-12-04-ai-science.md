# AI & Economics of Science Papers — 2026-12-04

## 1. Scarce Inputs and the Growth of Innovative Firms [Econ of Science]

**Authors:** Zhu Kei Choo
**Date:** November 29, 2026
**Source:** https://arxiv.org/abs/2611.39222
**Summary:** Choo develops a conceptual framework for why firms often fail to convert acquired inputs, such as specialists, technology, or infrastructure, into innovative output, arguing that the same observed gap between input and output can stem from missing complements, poor matches, or a deliberate decision to wait. The paper draws on research covering organizational capabilities, skilled labor markets, digital hiring, and resource-constrained infrastructure to distinguish these explanations, noting that holding a resource can protect a future option, reflect managerial friction, or be used to limit a rival. It offers guidance for how empirical studies of R&D projects, outside expertise, and infrastructure investment might separate these mechanisms.

## 2. How Many Researchers Has Your Data Enabled? An S-index for the Spread of Shared Data [Econ of Science]

**Authors:** Taom Sakal, Luke Sakal
**Date:** December 1, 2026
**Source:** https://arxiv.org/abs/2612.00788
**Summary:** The authors propose the S-index, a scientist-level metric counting the number of unique people who authored a scientific output citing a given researcher's shared datasets, to measure and reward FAIR data sharing alongside traditional publication metrics. Piloting the measure on 13,627 OpenAlex researcher profiles, they find it is not redundant with citation count or h-index, rises with investment in data sharing, and identifies "hidden stewards" whose data is heavily reused but who go unrecognized by conventional bibliometrics. The result points to a concrete way funders and institutions could credit data-sharing behavior that current career incentives largely ignore.

## 3. Suzuri: A Local-First, AI-Native Research Development Environment [AI for Science]

**Authors:** Harry Jiannan Wang
**Date:** November 28, 2026
**Source:** https://arxiv.org/abs/2611.39125
**Summary:** Wang argues that while AI agents already search literature, draft text, and run analysis code, the research workflow itself remains fragmented across reference managers, notes apps, writing tools, and code editors, forcing constant context-switching and preventing any agent from seeing a whole project. The paper names this gap the "Research Development Environment" (RDE) and introduces Suzuri, an open-source RDE forked from the Zed code editor that unifies agent chat, tool calls, scientific writing, and code/data analysis in one local folder, demonstrated with a behavior-analytics skill that reconstructs the research process from agent logs. The work frames tooling design itself as a lever on how AI changes the economics and practice of doing research, not just what AI can produce within existing tools.

## 4. Measuring Citations to Predatory Journals at Scale: Lessons from arXiv's 2025 BibTeX Files [Peer Review & Publication]

**Authors:** Andreas Florath
**Date:** November 28, 2026
**Source:** https://arxiv.org/abs/2611.38953
**Summary:** Florath runs an open-source predatory-citation detector over the BibTeX files of 167,727 arXiv submissions from 2025, finding that of 8.7 million cited entries, roughly 0.05-0.07% match predatory-journal lists and 1.15% of submissions with citations include at least one such reference. The paper shows existing predatory-journal lists disagree sharply with each other and that name-only venue matching misattributes evidence in about a fifth of flagged cases, cautioning that raw citation counts also overstate real reference lists because some authors bundle whole databases. The results offer one of the first large-scale, methodologically self-critical estimates of how far predatory-journal citations have penetrated a major preprint repository.

## 5. How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation [Peer Review & Publication]

**Authors:** Qinyue Liu, Yongxin Zhou, François Portet, Cyril Labbé
**Date:** November 28, 2026
**Source:** https://arxiv.org/abs/2611.38957
**Summary:** The authors introduce VeriCite, a nine-category taxonomy of incorrect citations plus a manually annotated dataset of 1,453 citations with researcher-written explanations, built to support fine-grained, explainable detection of citation misrepresentation and fabrication. Benchmarking eight LLMs across open-weight and closed-source families, parameter scales, and reasoning modes, they find frontier open and closed models perform comparably, that explicit "thinking" helps substantially on the full ten-way classification but barely at all when collapsed to a binary correct/incorrect call, and that errors requiring semantic understanding remain hardest for every model. The released taxonomy and benchmark give the research-integrity and publishing community a shared standard for evaluating automated citation-checking tools.
