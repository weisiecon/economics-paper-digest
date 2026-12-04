# AI & Economics of Science Papers — 2026-12-05

## 1. Large Language Models for Computational Social Science [AI for Science]

**Authors:** Fengli Xu, Chenyang Shao, Lin Chen, Qingbin Zeng, Zhilong Chen, Nicholas Sukiennik, Jingyi Wang, Chen Gao, Huandong Wang, Jianxun Lian, Qingguo Meng, Xing Xie, Yong Li, James Evans
**Date:** December 3, 2026
**Source:** https://arxiv.org/abs/2612.05848
**Summary:** This review maps four roles large language models now play in social-science research: standing in as simulated human subjects, assisting with analysis, collaborating on hypothesis generation, and evaluating research quality, with examples drawn from sociology, political science, psychology, anthropology, and economics. The authors highlight a recursive bind: the same models reshaping society are also becoming the tools used to study that reshaping, which speeds up discovery but sharpens open problems around causal inference, privacy, and misinformation. They lay out a research agenda for exploiting these capabilities while treating LLMs' ability to faithfully reproduce social complexity as still unproven.

## 2. ExAtlas: Supporting Collective Sensemaking Across Fragmented Social Science Experiments [AI for Science]

**Authors:** Honglin Bao, Jiawei Zhang, Pengda Wang, Alex Yan, Xiao Liu, James A. Evans
**Date:** Originally posted May 26, 2026; revised (v3) December 3, 2026
**Source:** https://arxiv.org/abs/2605.27153
**Summary:** ExAtlas turns an archive of social-science experiments into a connected map by testing whether a new study's effect can be predicted from compositions of prior treatment-outcome evidence, and when it cannot, proposing moderating theories or concrete "bridge" experiments to close the gap. On held-out studies where composition is locally supported, it recovers the correct direction of the reported effect in 96% of cases, and human raters judged its proposed explanations and bridge experiments more useful than naive alternatives. The work suggests fragmented experimental literatures contain exploitable latent structure that AI tools can surface to help fields decide what to study next.

## 3. ReviewGuard: Aligning LLM-Assisted Peer Review with Long-Term Scientific Impact [Peer Review & Publication]

**Authors:** Abdur Rasool, Xiaohui Huang, Yanqing Hu, Linyi Yang
**Date:** Originally posted May 29, 2026; revised (v2) December 2, 2026
**Source:** https://arxiv.org/abs/2606.24892
**Summary:** Starting from the observation that peer review systematically undervalues papers that go on to accumulate heavy citations, the authors build a two-stage LLM framework trained to predict a paper's eventual citation impact rather than imitate what a human reviewer would say. On more than 19,000 AI/ML submissions from OpenReview, its impact scores correlate far more strongly with later citations than either human reviewer ratings or an LLM trained to mimic reviewers, particularly among rejected papers that were later published and went on to high citation counts. The authors frame the tool as an optional editorial flag for likely high-impact work being screened out, not a replacement for human judgment, and caution that citation counts remain a noisy, gameable proxy for scientific value.

## 4. Large Language Models for Post-Publication Peer Review: Evidence from Expert Recommendations and Citation Indicators [Peer Review & Publication]

**Authors:** Mengjia Wu, Yi Zhang, Robin Haunschild, Lutz Bornmann
**Date:** Originally posted March 27, 2026; revised (v2) December 2, 2026
**Source:** https://arxiv.org/abs/2604.16387
**Summary:** Using the H1 Connect post-publication review platform as ground truth, the authors benchmark BERT variants alongside general-purpose and reasoning-oriented LLMs (including GPT-5, Llama, Qwen, Gemini, and DeepSeek) on recommending which published articles merit highlighting and on producing finer-grained ratings and expert-style commentary. Fine-tuned models exceed 80% accuracy on the coarse recommendation task and correlate moderately with citation-based impact indicators, but performance drops sharply on the harder task of fine-grained rating and commentary. The results suggest current LLMs can help triage large volumes of published work for further review but are not yet reliable substitutes for expert post-publication assessment.

## 5. SciKGDash: The Human-in-the-Loop Curation Dashboard for the Open Research Knowledge Graph [AI for Science]

**Authors:** Lena John, Sören Auer, Oliver Karras
**Date:** November 30, 2026
**Source:** https://arxiv.org/abs/2611.41782
**Summary:** The authors present SciKGDash, a production dashboard built to help the team curating the Open Research Knowledge Graph manage quality problems, such as duplicate or inconsistent entries, that arise naturally from open, crowdsourced scientific knowledge entry. The system layers macro-level monitoring, usage analytics, and human-in-the-loop workflows so curators can detect and resolve structural anomalies at scale instead of by manual inspection, developed iteratively with the curation team through ongoing action research. The project illustrates the operational infrastructure needed to keep machine-actionable scientific knowledge bases reliable as more research output is captured in structured, AI-readable form.
