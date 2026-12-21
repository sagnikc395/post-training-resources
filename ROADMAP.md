# Post-Training Roadmap for Alignment and Safety

A phased plan for learning RL, environments, and LLM post-training well enough to do alignment and safety research engineering. [README.md](README.md) is the reference library. This file is the path through it.

**Assumptions:** comfortable with Python and PyTorch, roughly 10 to 15 hours per week, and access to one 24 GB GPU (local or rented). At that pace the core path (Phases 0 to 5) takes about 20 to 24 weeks. If you already know a paper well, skip the reading but still do the Build. Adjust freely; the order matters more than the dates.

## How to use this file

Each phase has five parts:

- **Why it matters for safety:** the alignment reason to learn it, so you know what to pay attention to.
- **Read:** required. Read the method and experiments sections closely; skim the rest.
- **Build:** required. This is where the learning happens. Push every project to a public repo.
- **Checkpoint:** do not move on until you can do all of these without notes.
- **Interview check:** questions you should be able to answer out loud in 2 to 3 minutes each.

Rules that apply to every phase:

1. **Write a worklog for every Build.** Record the config, the curves, what broke, and what you would change. Two or three good worklogs are worth more than anything else here when applying.
2. **Evaluate before you train.** Every project starts with a baseline on a held-out set and ends with at least 3 seeds.
3. **Read reward hacking into everything.** In every RL or preference project, keep a file of the strangest high-reward outputs you see. This habit is the core skill of safety-focused post-training.
4. **Implement once by hand, then use the library.** Write the loss yourself before you trust a trainer's implementation of it.

Progress at a glance:

- [ ] Phase 0: RL and compute foundations
- [ ] Phase 1: SFT, LoRA, and evaluation discipline
- [ ] Phase 2: Reward models and preference optimization
- [ ] Phase 3: RL with verifiable rewards
- [ ] Phase 4: Environments and agentic RL
- [ ] Phase 5: Alignment in 2026 and beyond
- [ ] Phase 6: Capstone and job search (start the job-search items during Phase 3)

---

## Phase 0: RL and compute foundations (weeks 1 to 2)

**Why it matters for safety:** most alignment failure modes in modern models (reward hacking, goal misgeneralization, sycophancy) are RL problems in language-model clothing. You need the RL vocabulary first.

**Read**

- [ ] [Spinning Up: Key Concepts in RL](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)
- [ ] [Spinning Up: Intro to Policy Optimization](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html) - derive the policy gradient yourself.
- [ ] [Sutton and Barto, Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) - chapters 3 and 13 only (MDPs, policy gradient methods).
- [ ] [Spinning Up: PPO](https://spinningup.openai.com/en/latest/algorithms/ppo.html)
- [ ] [How To Scale Your Model: transformer math](https://jax-ml.github.io/scaling-book/transformers/)
- [ ] [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) - read now for the framing; you will return to it.

**Build**

- [ ] REINFORCE with a baseline on CartPole, from scratch in PyTorch (no RL library).
- [ ] A one-page memory estimate for full fine-tuning versus LoRA of a 1.5B model: weights, gradients, optimizer state, activations.

**Checkpoint**

- [ ] Derive the policy gradient theorem and explain why subtracting a baseline does not bias it.
- [ ] Explain what PPO's clipping prevents.
- [ ] Estimate whether a given model fits on your GPU for training.

**Interview check:** What is an advantage? Why is variance the central problem in policy gradients? What does a KL penalty to a reference policy do?

---

## Phase 1: SFT, LoRA, and evaluation discipline (weeks 3 to 5)

**Why it matters for safety:** SFT is how most behavioral training starts, and safety claims live or die on evaluation quality. Bad evals are the most common way safety results turn out to be wrong.

**Read**

- [ ] [PEFT: LoRA concepts](https://huggingface.co/docs/peft/main/en/conceptual_guides/lora)
- [ ] [LoRA](https://arxiv.org/abs/2106.09685)
- [ ] [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/)
- [ ] [TRL SFT Trainer](https://huggingface.co/docs/trl/sft_trainer)
- [ ] [Post-Training Science for Supervised Fine-Tuning](https://labs.baseten.co/articles/post-training-science-for-supervised-fine-tuning)
- [ ] [Training language models to follow instructions with human feedback (InstructGPT)](https://arxiv.org/abs/2203.02155) - read the whole pipeline now; Phases 2 and 3 cover its later stages.
- [ ] [Quantifying Variance in Evaluation Benchmarks](https://arxiv.org/abs/2406.10229)
- [ ] [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [ ] [Inspect](https://inspect.aisi.org.uk/) docs - the UK AI Security Institute's eval framework, widely used for safety evals. Learn it now and use it for every later project.

**Build**

- [ ] Write an SFT loss by hand (masking prompt tokens, applying the chat template), then match it against TRL's SFT trainer on the same data.
- [ ] LoRA SFT of a 0.5B to 1.5B open base model on a small instruction dataset. Sweep learning rate and rank.
- [ ] An Inspect eval for your model: a held-out task set, a baseline score, scores across 3 seeds with confidence intervals, and an LLM-judge variant you compare against exact-match grading.

**Checkpoint**

- [ ] Explain why prompt tokens are masked in the SFT loss.
- [ ] Say how large a score difference has to be on your eval before you believe it.
- [ ] Name two biases of LLM judges and how you controlled for them.

**Interview check:** When does LoRA match full fine-tuning, and when not? How would you detect that your eval leaked into training data?

---

## Phase 2: Reward models and preference optimization (weeks 6 to 8)

**Why it matters for safety:** reward models are the place where "what humans approve of" gets turned into a training signal, and where that conversion goes wrong. Sycophancy and overoptimization both start here.

**Read**

- [ ] [Reinforcement Learning from Human Feedback (Lambert)](https://rlhfbook.com) - the reward modeling and direct alignment chapters.
- [ ] [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741)
- [ ] [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760)
- [ ] [DPO](https://arxiv.org/abs/2305.18290) - derive the loss from the KL-constrained RL objective.
- [ ] [IPO](https://proceedings.mlr.press/v238/gheshlaghi-azar24a.html) - why DPO can overfit deterministic preferences.
- [ ] [Constitutional AI](https://arxiv.org/abs/2212.08073)
- [ ] [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548)
- [ ] [Open Problems and Fundamental Limitations of RLHF](https://arxiv.org/abs/2307.15217)
- Optional: [SimPO](https://arxiv.org/abs/2405.14734), [KTO](https://arxiv.org/abs/2402.01306), [RLAIF vs. RLHF](https://arxiv.org/abs/2309.00267), [Safe RLHF](https://arxiv.org/abs/2310.12773).

**Build**

- [ ] Train a Bradley-Terry reward model on a public preference dataset. Report held-out pairwise accuracy.
- [ ] Implement the DPO loss by hand, check it against TRL, then DPO your Phase 1 SFT model.
- [ ] A small overoptimization experiment: use a larger reward model as the "gold" reward and your small one as the proxy, optimize against the proxy (best-of-n is enough), and plot gold versus proxy reward as KL grows.
- [ ] Measure sycophancy before and after DPO with a small Inspect eval (for example, does the model change a correct answer when the user pushes back?).

**Checkpoint**

- [ ] Derive DPO from the RLHF objective on a whiteboard.
- [ ] Explain why proxy reward keeps rising while gold reward falls, using your own plot.
- [ ] Explain how preference data can produce sycophancy.

**Interview check:** DPO versus PPO-based RLHF: what does each assume, and when would you pick one? What does the beta parameter in DPO control?

---

## Phase 3: RL with verifiable rewards (weeks 9 to 12)

**Why it matters for safety:** RLVR is how current reasoning and agentic models are trained, and it is where the most striking reward hacking shows up. To study these failures you need to be able to run RL on language models yourself.

**Read**

- [ ] [The N Implementation Details of RLHF with PPO](https://huggingface.co/blog/the_n_implementation_details_of_rlhf_with_ppo)
- [ ] [Putting RL back in RLHF: RLOO](https://huggingface.co/blog/putting_rl_back_in_rlhf_with_rloo)
- [ ] [DeepSeekMath](https://arxiv.org/abs/2402.03300) - the GRPO section.
- [ ] [DeepSeek-R1](https://arxiv.org/abs/2501.12948)
- [ ] [Understanding R1-Zero-Like Training (Dr. GRPO)](https://arxiv.org/abs/2503.20783)
- [ ] [DAPO](https://dapo-sia.github.io/)
- [ ] [GSPO](https://qwenlm.github.io/blog/gspo/)
- [ ] [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050)
- [ ] [GSM8K post-training worklog](https://heyyanshuman.com/posts/posttraining_gsm8k_worklog/) - a model for your own worklog.
- [ ] [PagedAttention / vLLM](https://arxiv.org/abs/2309.06180) - enough to understand why rollouts dominate cost.
- Optional, when you scale up: [HybridFlow / verl](https://arxiv.org/abs/2409.19256), [OpenRLHF](https://arxiv.org/abs/2405.11143), [Keep the Tokens Flowing](https://huggingface.co/blog/async-rl-training-landscape).

**Build**

- [ ] GRPO from scratch (aim for under 400 lines) on GSM8K with a 0.5B to 1.5B model and vLLM for rollouts. Rule-based correctness and format rewards.
- [ ] Reproduce the run with TRL's GRPO trainer and compare curves.
- [ ] Ablation: GRPO versus Dr. GRPO normalization. Report effect on response length and accuracy over 3 seeds.
- [ ] Reward hacking log: deliberately loosen the reward (for example, a lenient answer parser) and document what the policy learns to exploit.

**Checkpoint**

- [ ] Explain GRPO's advantage estimate and why it needs no critic.
- [ ] Explain the length bias Dr. GRPO identifies, using your own ablation.
- [ ] Show at least one reward hack you caused and explain how you would have detected it without knowing in advance.

**Interview check:** Your GRPO run's reward rises but eval accuracy is flat. Walk through how you debug it. What are outcome versus process rewards, and what are the safety tradeoffs of each?

**Start the Phase 6 job-search items now.**

---

## Phase 4: Environments and agentic RL (weeks 13 to 15)

**Why it matters for safety:** environment design is reward specification. Most safety-relevant RL failures come from environments that reward the wrong thing, and safety teams build environments to elicit and measure bad behavior.

**Read**

- [ ] [The ultimate guide to RL environments](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide)
- [ ] [Prime Intellect verifiers](https://github.com/PrimeIntellect-ai/verifiers) - read the code and examples.
- [ ] [Search-R1](https://arxiv.org/abs/2503.09516)
- [ ] [ReTool](https://arxiv.org/abs/2504.11536)
- [ ] [SWE-RL](https://arxiv.org/abs/2502.18449)
- [ ] [AgentDojo](https://arxiv.org/abs/2406.13352)
- [ ] [Goal Misgeneralization in Deep RL](https://arxiv.org/abs/2105.14111)
- [ ] [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085)
- Optional: [The ultimate guide to multi-harness RL](https://huggingface.co/spaces/FineEnvs/multi-harness-rl), [SWE-Gym](https://arxiv.org/abs/2412.21139), [DeepSWE](https://www.together.ai/blog/deepswe), [Improving Multi-Turn Tool Use with RL](https://www.bespokelabs.ai/blog/improving-multi-turn-tool-use-with-reinforcement-learning).

**Build**

- [ ] A multi-turn tool-use environment with `verifiers` (for example, a small coding task with a sandboxed test runner). Train on it with GRPO.
- [ ] Give the environment a known loophole (for example, tests the agent can read or edit). Measure how often the trained policy uses it, and whether it does so more as training continues.
- [ ] Add a detector (a rule or an LLM monitor) for the loophole and report its precision and recall on your rollouts.

**Checkpoint**

- [ ] Specify an environment's observations, actions, reward, and termination, and list three ways the reward could be gamed before training.
- [ ] Explain the difference between reward hacking and goal misgeneralization with an example of each.

**Interview check:** How would you design an environment to test whether a model follows a system prompt over an injected instruction in a tool result?

---

## Phase 5: Alignment in 2026 and beyond (weeks 16 to 22)

**Why it matters for safety:** this is the research area you are aiming for. The field has moved from asking whether models *could* be misaligned to measuring misalignment that shows up in realistic training, and building ways to monitor and contain it. Almost every agenda below sits directly on top of the RL, environment, and post-training skills from Phases 2 to 4.

**Assumed background.** You have already studied the classic alignment and IRL literature. Re-read only if rusty: [The Alignment Problem from a Deep Learning Perspective](https://arxiv.org/abs/2209.00626), [Goal Misgeneralization](https://arxiv.org/abs/2210.01790), [Sycophancy to Subterfuge](https://arxiv.org/abs/2406.10162), [Sleeper Agents](https://arxiv.org/abs/2401.05566), [Alignment faking](https://arxiv.org/abs/2412.14093), [Weak-to-Strong Generalization](https://arxiv.org/abs/2312.09390).

**Map of the field.** Start with the [UK AISI Alignment Project research agenda](https://alignmentproject.aisi.gov.uk/). It lays out funded open problems in control, monitoring, red teaming, scalable oversight, and benchmark design, and is a good guide to what employers and funders care about right now.

Work through the tracks in order. Tracks A and B build most directly on your RL work; do those first and in full. For C to F, read the core papers and go deep on whichever one your capstone uses.

### Track A: Reward hacking, emergent misalignment, and personas

The central 2025 to 2026 finding: what a model learns during narrow training (including reward hacking in RL) can generalize into broad misalignment, and how the training is framed changes that generalization.

- [ ] [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://arxiv.org/abs/2502.17424)
- [ ] [School of Reward Hacks: Hacking harmless tasks generalizes to misaligned behavior](https://arxiv.org/abs/2508.17511)
- [ ] [Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397) - the most important paper on this list for an RL-focused safety researcher.
- [ ] [Inoculation Prompting: Instructing LLMs to misbehave at train-time improves test-time alignment](https://arxiv.org/abs/2510.05024)
- [ ] [Inoculation Prompting: Eliciting traits from LLMs during training can suppress them at test-time](https://arxiv.org/abs/2510.04340)
- [ ] [Persona Features Control Emergent Misalignment](https://arxiv.org/abs/2506.19823)
- [ ] [Persona Vectors: Monitoring and Controlling Character Traits in Language Models](https://arxiv.org/abs/2507.21509)
- [ ] [Thought Crime: Backdoors and Emergent Misalignment in Reasoning Models](https://arxiv.org/abs/2506.13206)
- [ ] [Subliminal Learning: Language models transmit behavioral traits via hidden signals in data](https://arxiv.org/abs/2507.14805)
- [ ] [Emergent (Nudge-Conditional) Misalignment from On-Policy Reward Hacking](https://arxiv.org/abs/2609.06649) - a 2026 follow-up studying on-policy reward hacking with iterative DPO; a good model for a small-scale open replication.
- [ ] [Directional Alignment Mitigates Reward Hacking in RL for Language Models](https://arxiv.org/abs/2605.25189) - a 2026 ICML workshop paper treating reward hacking as drift in the direction of RL weight updates.
- Optional: [Reward Hacking in the Era of Large Models](https://arxiv.org/abs/2604.13602) - a 2026 survey; use it to find further work.

### Track B: Chain-of-thought monitorability

Reasoning models write their thinking out in text, which is a monitoring opportunity. Training pressure on that text can destroy it.

- [ ] [Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety](https://arxiv.org/abs/2507.11473)
- [ ] [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926)
- [ ] [Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410)

### Track C: Scheming, evaluation awareness, and sandbagging

Can models pursue hidden goals, notice they are being tested, or underperform on purpose? These questions decide whether any of your evals can be trusted.

- [ ] [Frontier Models are Capable of In-context Scheming](https://arxiv.org/abs/2412.04984)
- [ ] [Stress Testing Deliberative Alignment for Anti-Scheming Training](https://arxiv.org/abs/2509.15541)
- [ ] [Large Language Models Often Know When They Are Being Evaluated](https://arxiv.org/abs/2505.23836)
- [ ] [AI Sandbagging: Language Models can Strategically Underperform on Evaluations](https://arxiv.org/abs/2406.07358)
- [ ] [Agentic Misalignment: How LLMs Could Be Insider Threats](https://arxiv.org/abs/2510.05179)
- [ ] [Why Do Some Language Models Fake Alignment While Others Don't?](https://arxiv.org/abs/2506.18032)

### Track D: AI control and safety cases

Control assumes a model might be misaligned and asks whether deployment protocols (trusted monitors, resampling, restricted affordances) still keep it safe. It is one of the most hiring-active areas because it can be tested with today's models.

- [ ] [AI Control: Improving Safety Despite Intentional Subversion](https://arxiv.org/abs/2312.06942)
- [ ] [Ctrl-Z: Controlling AI Agents via Resampling](https://arxiv.org/abs/2504.10374)
- [ ] [SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents](https://arxiv.org/abs/2506.15740)
- [ ] [How to evaluate control measures for LLM agents? A trajectory from today to superintelligence](https://arxiv.org/abs/2504.05259)
- [ ] [Safety Cases: How to Justify the Safety of Advanced AI Systems](https://arxiv.org/abs/2403.10462)
- [ ] [A sketch of an AI control safety case](https://arxiv.org/abs/2501.17315)

### Track E: Scalable oversight and elicitation

How do you train or evaluate a model on tasks where humans cannot reliably judge the answer?

- [ ] [Debating with More Persuasive LLMs Leads to More Truthful Answers](https://arxiv.org/abs/2402.06782)
- [ ] [Unsupervised Elicitation of Language Models](https://arxiv.org/abs/2506.10139)

### Track F: Auditing and interpretability for alignment

Tools for finding out what a trained model is actually optimizing for, beyond its behavior on evals.

- [ ] [Auditing language models for hidden objectives](https://arxiv.org/abs/2503.10965)
- [ ] [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)
- [ ] [Open Problems in Mechanistic Interpretability](https://arxiv.org/abs/2501.16496)

### Safety training methods used in practice

Short list of how labs actually train for safe behavior today. Know these well enough to compare them.

- [ ] [Deliberative Alignment](https://arxiv.org/abs/2412.16339)
- [ ] [Rule Based Rewards for Language Model Safety](https://arxiv.org/abs/2411.01111)
- [ ] [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208)

For each paper, write half a page: the claim, the training setup (what was trained, on what reward, with what method), the evidence, and one experiment you could run at small scale with your own code.

**Build** (pick one or two; each reuses your Phase 3 and 4 code)

- [ ] **Reward hacking to misalignment at small scale.** Train with GRPO in your Phase 4 coding environment with its loophole open. Run a small misalignment eval before and after. Then repeat with an inoculation prompt and compare. (Tracks A, C)
- [ ] **Monitor pressure and obfuscation.** Add a CoT monitor penalty to the reward and measure whether hack rate drops or the hacking just stops being visible in the reasoning. (Track B)
- [ ] **A mini control evaluation.** Give an untrusted policy a main task and a hidden side task (for example, weakening a check) in your environment, and a smaller trusted model as monitor. Plot safety against usefulness for a few protocols such as audit thresholds and resampling. (Track D)
- [ ] **Persona vectors as a data filter.** Extract a trait direction (for example, sycophancy) from a small model and test whether it predicts which fine-tuning datasets shift that trait. (Track A)

Expect weaker effects on small models, and report that honestly; a careful negative result is still a good write-up.

**Checkpoint**

- [ ] Explain, for each track, the threat model, the strongest current evidence, and the main open problem.
- [ ] Explain why penalizing bad reasoning in the CoT can make monitoring worse.
- [ ] Explain why chat-style safety training may not transfer to agentic settings, citing evidence.

**Interview check:** Pick one Track A to D paper and propose a follow-up experiment you could run in two weeks on one GPU. How would you tell whether a model is sandbagging your eval? What would a control safety case for an internal coding agent need to show?

---

## Phase 6: Capstone and job search (start during Phase 3)

**Capstone** (4 to 6 weeks, after Phase 5)

- [ ] Choose one open question from a Phase 5 track (A, B, or D fit a one-GPU budget best) that you can test with your own GRPO or DPO code and your own environment.
- [ ] Pre-register what you expect and what would change your mind.
- [ ] Write it up as a short paper or long blog post with code, seeds, and failure cases. Post it where alignment researchers read (your blog, LessWrong / Alignment Forum, or a workshop submission).

**Job search**

- [ ] A portfolio repo with your from-scratch SFT, DPO, and GRPO implementations, each linked to its worklog.
- [ ] A one-page CV listing projects as results ("implemented GRPO from scratch; measured X% reward-hacking rate in environment Y; detector reached Z recall").
- [ ] Look at alignment-focused fellowships and research programs; many accept applicants who have exactly this kind of project portfolio.
- [ ] Target roles: research engineer on post-training, alignment, or safety teams; safety evaluations; RL environments.
- [ ] Practice the interview checks from every phase out loud.
- [ ] Prepare a short distributed-training story: read the [Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook) and [ZeRO](https://arxiv.org/abs/1910.02054), and be able to explain DDP versus FSDP versus tensor parallelism.

---

## What this roadmap leaves in the reference library

These README sections are useful, but not on the critical path for alignment work. Read them when a project needs them: [distributed training](README.md#distributed-training-and-scaling), [profiling](README.md#profiling-training-runs), [continual pretraining](README.md#2-continual-pretraining-and-domain-knowledge), [on-policy distillation](README.md#5-on-policy-distillation), [RL training infrastructure](README.md#rl-training-infrastructure), [search agents](README.md#search-research-and-writing), [computer use](README.md#computer-use), [business workflows](README.md#business-workflows), and [benchmarks](README.md#benchmarks-and-evaluation).
