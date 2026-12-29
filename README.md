# Jesi Martin Maglana

PhD student in Data Science at the University of the Philippines Diliman. Technical AI safety, mostly mechanistic interpretability. TARA fellow, Sep–Dec 2026.

## Public

**Native neurons vs SAEs for sycophancy** (Dec 2026), with H. Medina and J. A. Soriano. On Gemma-2-2B-IT across 9 MLP layers, live clamping top native neurons did not beat baseline (70.0% vs 66.7% open-ended false-belief sycophancy). Matched-LR (1e-4, 3 seeds) fine-tuning on 3.2% of audited MLP neurons cut false-belief sycophancy from 66.7% to 36.4%, while a random 3.2% mask matched it (34.7%, p = 0.44). False-belief-only training pushed true-belief over-correction from 8.3% to 36.4%; a 50/50 split with true-belief confirmations brought it down to 24.5% (p = 0.0085), with targeted and random masks still tied (NetCal p = 0.94). [TARA-project-native-neurons-sycophancy](https://github.com/jesimartinrm/TARA-project-native-neurons-sycophancy)

**Pretext Week 1: probing and behavioral eval limits** (Dec 2026). Low-compute interpretability suite on Gemma-2-2B-IT (3 seeds, 25/25 planted-truth checks) covering Logit Lens, in-context trigger probing, UD English EWT control tasks, and Elazar INLP. On an in-context trigger proxy (distinct from weight-poisoned sleeper agents), greedy compliance was 3/20 on Coding+2024 and 0/20 on benign controls; an L15 N=2 OOD probe scored 0.960 worst-case AUROC (0.525 no-policy null). On natural UD EWT POS tags, an L13 linear probe hit 0.921 accuracy and +0.472 selectivity (0.886 vs 0.148 strict OOV). Under INLP, L20 all-token erasure dropped agreement accuracy from 1.000 to 0.520 (gold restoration recovered 1.000), while 16-step erasure on the trigger proxy left 0.745 to 0.798 linear AUROC intact and caused 7.393 nats collateral KL on benign HHH+2023 prompts at L14. [PretextWriting/week-01-probing-and-behavioral-limits](https://github.com/jesimartinrm/PretextWriting/tree/main/week-01-probing-and-behavioral-limits)

**Tripartite collusion audit** (Oct 2026). Three checks (transcript, payoff, action shift) on 60 trajectories. Single checks false-alarmed. The combined rule scored 1.00 F1 on held-out N=30. I treat that ceiling as fragile: small N, some semi-synthetic cases, and paired counterfactuals. [tripartite-collusion-audit](https://github.com/jesimartinrm/tripartite-collusion-audit)

## Not public yet

- SAE reconstruction error ("dark matter"). In progress due to scale changes.
- DMD for sycophancy flips. In progress due to scale changes.

Python, git, and the shell. No CTF or AppSec background yet.
