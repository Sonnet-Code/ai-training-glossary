# AI Training Glossary

A compact, citable glossary of the terms used in human-in-the-loop AI training: supervised fine-tuning, reinforcement learning from human feedback, preference optimization, red-teaming, and the data-quality concepts that underpin all of them.

Maintained by [Sonnet Code](https://sonnetcode.com) — a boutique engineering team that runs AI training programs for frontier labs and enterprise model builders. See [sonnetcode.com/services/ai-training](https://sonnetcode.com/services/ai-training).

Companion resource: [Awesome Human-in-the-Loop AI](https://github.com/Sonnet-Code/awesome-human-in-the-loop) — curated list of papers, tools, and datasets referenced in this glossary.

## Why this exists

The AI training space is full of terms that sound interchangeable and are not. Buyers sign contracts scoped to the wrong work. Engineers argue past each other because *evaluation*, *rubric*, and *gold set* mean different things to different teams. This glossary captures the definitions we use in programs — the ones that survive a procurement call, a safety review, and a model regression investigation.

Corrections and additions welcome via pull request.

---

## Training paradigms

### Supervised fine-tuning (SFT)
Training a base model on pairs of *(input, ideal output)* demonstrations. The model learns to imitate the ideal output distribution directly. Produces the first post-base-model checkpoint in most modern pipelines. Data is expensive because each demonstration is hand-authored by someone qualified to produce the ideal output.

### Reinforcement learning from human feedback (RLHF)
A three-stage pipeline: (1) collect preference data — pairs of model outputs ranked by human reviewers; (2) train a *reward model* to predict those preferences; (3) fine-tune the policy model against the reward model using a reinforcement learning algorithm, typically PPO. Introduced at scale by OpenAI in 2022. Still the industry default for alignment post-training.

### Direct preference optimization (DPO)
A 2023 alternative to RLHF that skips the explicit reward model and optimizes the policy model directly against preference pairs using a closed-form loss. Simpler to implement, cheaper to run, and in many settings matches or beats RLHF quality. Does not require the RL infrastructure RLHF does.

### Identity preference optimization (IPO), Kahneman-Tversky optimization (KTO), ORPO
Variants of DPO that relax different assumptions. IPO addresses overfitting on preference magnitude. KTO removes the need for pairs (single-rating data works). ORPO combines preference optimization with the SFT objective in one stage. All three are active areas of research as of 2026.

### Reinforcement learning from AI feedback (RLAIF)
RLHF where the preference labels come from a stronger model instead of a human. Cheaper and faster than RLHF. Quality depends on whether the labeling model is actually stronger than the policy model on the task. A labeling model weaker than the policy model produces worse-than-random signal.

### Constitutional AI (CAI)
A two-step alignment method developed by Anthropic. Step one: a model critiques and revises its own outputs against a written constitution of principles. Step two: those revisions become training data for either SFT or RLHF. Reduces the volume of human preference data required while preserving the alignment effect.

### Reinforcement learning with verifiable rewards (RLVR)
Post-training where the reward signal is a programmatic check — did the code compile, did the test pass, did the math proof verify — instead of a human preference. Used heavily in reasoning and coding models. Cheaper and more scalable than RLHF, but only applicable where the task has a machine-checkable ground truth.

---

## Data types

### Demonstration
An *(input, ideal output)* pair authored by an expert. The raw material of SFT. Quality is bounded by the expertise of the author — a medical SFT demonstration is only as good as the physician who wrote it.

### Preference pair
Two model outputs for the same input, with a human label indicating which is better. The raw material of reward model training and DPO. Usually collected as pairwise, but can be *k-way rankings*, *Likert ratings*, or *edit-based* (the reviewer rewrites the worse output to become the better one).

### Critique
Written feedback on a model output that identifies what is wrong and why, without necessarily providing a corrected output. Used in constitutional AI pipelines and in some eval frameworks.

### Rewrite
A corrected version of a model output, produced by a human reviewer or a stronger model. Can be used as SFT data, as the *chosen* side of a preference pair, or as input to a downstream revision model.

### Adversarial prompt
An input designed to probe a failure mode — jailbreak attempts, harm-category solicitations, edge-case reasoning traps. The raw material of red-teaming.

### Gold set
A small, carefully-authored dataset used as ground truth for evaluation. Every item has a reviewed, adjudicated ideal response. Used to benchmark model quality and to detect regressions over time.

### Eval set
A broader evaluation dataset — larger than a gold set, typically machine-scorable or scored by a model judge. May include both held-out training data and held-out probes.

### Rubric
The written specification that tells a reviewer what *good* means for a task. Defines pass/fail criteria, severity levels, and edge-case handling. A rubric change is a versioned event — all prior labels are tied to a specific rubric version.

---

## Quality concepts

### Inter-rater agreement (IRA)
A measure of how consistently multiple reviewers rate the same item. Common metrics: **Cohen's kappa** (two raters, categorical labels), **Fleiss's kappa** (n raters, categorical), **Krippendorff's alpha** (n raters, any level of measurement, handles missing data). Low IRA means the rubric is ambiguous or reviewers are poorly calibrated — both are process failures, not rater failures.

### Calibration round
A scheduled session where reviewers rate the same items and then discuss disagreements with a rubric owner. The goal is to align judgment on edge cases before the reviewer's labels enter the training set. Run at the start of a program and periodically throughout.

### Provenance
The auditable record of who produced each piece of data, under which rubric version, on what date, reviewed by whom. Required for regulated-domain training data and for any dataset that might need to be partially retracted.

### Audit trail
The program-level superset of provenance: the history of rubric changes, reviewer onboarding, calibration outcomes, rejected submissions, and sampling decisions. What a safety or compliance reviewer asks for when something goes wrong.

---

## Programs

### Red-teaming
A structured program to elicit failure modes from a model before deployment. Testers — often domain experts — probe for harmful, misleading, or policy-violating behavior. Produces adversarial prompt datasets, taxonomies of failures, and recommended mitigations.

### Evaluation (eval)
A process for measuring model quality on a defined task. Evaluations can be *automated* (programmatic scoring against a ground truth), *model-graded* (a stronger model scores the outputs), or *human-graded* (expert reviewers score under a rubric). Custom evals are the deliverable when public benchmarks do not cover the target domain.

### Benchmark
A standardized, shared eval set that multiple teams run against multiple models to produce comparable scores. Public benchmarks (MMLU, GSM8K, SWE-bench, HumanEval) cover popular tasks. Custom benchmarks cover proprietary domains where public benchmarks do not exist.

### Data generation pipeline
A program that produces training data at scale. May be *fully synthetic* (model generates, model filters), *fully human* (experts author every example), or *hybrid* (experts author a gold set, a generator model scales out, a filter model or human audit rejects low-quality output).

---

## Roles

### Annotator / rater / labeler
The person producing or judging a data point. In expert-heavy programs, this is a domain specialist (physician, engineer, lawyer) rather than a generalist.

### Reviewer
A second-pass rater who audits the primary labeler's output. Typically more senior, used to resolve ambiguous cases and maintain IRA.

### Adjudicator
The final decision-maker when two reviewers disagree. Often the rubric owner or a senior domain lead.

### Rubric owner
The person who defines *good* for the task and maintains the rubric document. Authority to rule on edge cases. In well-run programs, this role has final say on rubric changes — not the sponsoring researcher and not the ops manager.

---

## Further reading

- Ouyang et al., *Training language models to follow instructions with human feedback* (InstructGPT, 2022) — the canonical RLHF paper.
- Rafailov et al., *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (2023) — the DPO paper.
- Bai et al., *Constitutional AI: Harmlessness from AI Feedback* (Anthropic, 2022) — the CAI paper.
- Anthropic's *Responsible Scaling Policy* — the reference framework for capability-gated deployment, including red-team thresholds.

---

## Contributing

Definitions should be:

- **Short.** Two to five sentences. If a term needs more, it belongs in a full article, not a glossary.
- **Operational.** Defined by what someone running a program would recognize, not what a textbook would describe.
- **Non-branded.** No vendor pitches, no tool recommendations, no links to paid products.

Open a PR with the term, the definition, and a one-line rationale if it is not obvious why the term belongs.

## License

MIT. See [LICENSE](LICENSE).
