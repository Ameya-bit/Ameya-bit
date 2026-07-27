# Ameya Panchal

Undergrad at Penn State — CS, Physics, AI, Schreyer Honors '28.  
Working on **mechanistic interpretability**: reverse-engineering what
language models compute, and why.

Writeups live at [ameya-bit.github.io](https://ameya-bit.github.io/).

<br><br>

### Currently

<br>

Building **Anthropic's Jacobian lens from scratch** — the method from
*Verbalizable Representations Form a Global Workspace in Language Models*
(Gurnee et al., 2026) — in raw PyTorch + HuggingFace, validated against finite
differences and the logit-lens identity before any reference code is diffed.
Reference implementations exist; the point is owning the mechanism, because the
code becomes the probe for what comes next.

<sub>[jacobian-lens-from-scratch](https://github.com/Ameya-bit/jacobian-lens-from-scratch) · in progress, built in the open</sub>

<br><br><br>

### Interpretability

<br>

**[Every Method Has a Blind Spot: Reading GPT-2's IOI Circuit Three Ways](https://ameya-bit.github.io/posts/ioi-circuit/index.html)**  
<sub>Jul 2026</sub>

Direct logit attribution finds the name-mover heads, activation patching finds
what feeds them, path patching finds the wire between — and each method is blind
to exactly what the next one reveals. A replication of Wang et al. framed as a
comparison of what the three techniques can and can't see, with DLA, activation
patching, and path patching hand-implemented before reaching for library helpers.

<sub>[Code](https://github.com/Ameya-bit/IOI)</sub>

<br><br>

**[An Induction Head in Disguise: Chasing Grammar in a Character-Level Transformer](https://ameya-bit.github.io/posts/induction-head/index.html)**  
<sub>Jul 2026</sub>

Trained a 6-block character-level transformer, isolated a copying head (B5H0)
via OV-circuit eigenvalues and copying scores, and killed two of my own
hypotheses — quotation and parenthesis grammar — with targeted QK
attention-pattern controls. The result: the OV circuit encodes bracket
completion while the QK circuit stays blind to bracket structure. A half-built
mechanism the model never learned to route.

<sub>[Code](https://github.com/Ameya-bit/QuotesByNiche)</sub>

<br><br><br>

### Physics research

<br>

**Monte Carlo Radiative Transfer — Neutron-Star Pulse Profiles**  
<sub>Penn State Multi-Campus REU · advised by Prof. Asif ud-Doula · Oct 2025 – present</sub>

A two-stage pipeline — a Monte Carlo scattering atmosphere feeding a
general-relativistic pulse-profile model with Schwarzschild light-bending and
Doppler effects — built to quantify the systematic error introduced by the
isotropic-emission assumption in neutron-star mass–radius measurements.
Validated against Chandrasekhar's exact H-function (reduced χ² = 0.70) and
published reference waveforms (0.11% peak error). First-author paper in
preparation.

<sub>[Code](https://github.com/Ameya-bit/mc-radiative-transfer) · [Project writeup](https://sites.psu.edu/mcreu/2026/07/21/where-the-error-hides-how-a-common-assumption-biases-pulse-fraction-for-neutron-stars/)</sub>

<br><br><br>

### Also

<br>

**[CanvAI](https://github.com/OBress/CanvAI)** — semantic retrieval over Canvas
LMS content; HuggingFace embeddings indexed in FAISS. PSU Hackathon, 2025.

<br>

**[Web vulnerabilities study](https://github.com/Ameya-bit/vulnerabilties_study)** — seven common
vulnerability classes, with defensive implementations across Rust, Python,
PowerShell, and PL/pgSQL.

<br>

**Application Specialist** (part-time) — Penn State Office of the Physical
Plant, with the Nittany AI Advance.

<br><br><br>

### Stack

<br>

Python · PyTorch · HuggingFace Transformers · TransformerLens · NumPy ·
scikit-learn · Git

<sub>Secondary: Java · JavaScript / React · SQL · Flask</sub>

<br><br><br>

<sub>[Website](https://ameya-bit.github.io/) · [LinkedIn](https://www.linkedin.com/in/ameya-bit/) · [X](https://x.com/YOUR_HANDLE) · [Email](mailto:ameyapanchal011@gmail.com)</sub>
