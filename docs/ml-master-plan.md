# 12-Week Master Plan: Developer → ML Engineer

**Owner:** Maria "Minne" Minerva · GitHub: [@mineenriquez](https://github.com/mineenriquez)
**Target:** ML engineering / research engineering roles focused on agentic models, reinforcement learning and evaluations
**Commitment:** 20+ hours per week for 12 weeks

---

## 1. The Big Picture

This plan closes the gap between a working software developer and the qualifications in the target job listing. It runs on two tracks at the same time:

- **Learning track:** Ivy League courses (Harvard, Columbia) plus targeted free resources.
- **Building track:** three public GitHub projects that prove each qualification with real code and real results.

Courses teach the concepts, but the projects are the evidence employers look at.

### How the plan maps to the job listing

| Job qualification | Type | How this plan covers it |
|---|---|---|
| Software engineering + Python proficiency | Minimum | Current developer experience + clean project code |
| Training, fine-tuning, or evaluating ML models | Minimum | CS50 AI + **Project 1** |
| Strong communication, collaborative style | Minimum | Clear READMEs, write-ups, and results for every project |
| Care about societal impact and safety | Minimum | Safety reading (Section 7) + failure analysis in Project 3 |
| Training models for computer use / agentic capabilities | Preferred | **Project 3** |
| Reinforcement learning, long-horizon / sparse-reward | Preferred | Columbia RL course + **Project 2** |
| Multimodal model training | Preferred | Optional stretch goal (Section 8) |
| Evaluations or benchmarks for agentic systems | Preferred | **Project 3** |
| RL environments, simulation, ML infrastructure | Preferred | **Project 2** |
| Working with product teams to drive model improvements | Preferred | Current work experience + "what would fix it" sections in write-ups |

---

## 2. Weekly Rhythm

| Block | Hours | Focus |
|---|---|---|
| Weekdays (Mon–Fri) | ~2 hrs/day = 10 hrs | Course lectures and course assignments |
| Saturday | ~5 hrs | Portfolio project deep work |
| Sunday | ~5 hrs | Project work (3–4 hrs) + weekly review (1 hr) |
| **Total** | **~20–22 hrs** | |

**Sunday weekly review (1 hour):**
- [ ] Tick off completed items in this plan and in the project READMEs
- [ ] Push all code to GitHub, including unfinished work
- [ ] Write 3–5 sentences in a learning log: what I learned, what was hard, what's next
- [ ] Adjust next week if I'm ahead or behind

---

## 3. Tools & Setup (Week 0 / Week 1)

- [ ] Python 3.10+ and a virtual environment tool (`venv` or `uv`)
- [ ] PyTorch installed and tested
- [ ] Cursor connected to GitHub (done ✅)
- [ ] Three portfolio repos created:
  - [ ] [llm-finetuning-eval](https://github.com/mineenriquez/llm-finetuning-eval)
  - [ ] [sparse-reward-rl-env](https://github.com/mineenriquez/sparse-reward-rl-env)
  - [ ] [agent-eval-benchmark](https://github.com/mineenriquez/agent-eval-benchmark)
- [ ] Google Colab account for free GPU access
- [ ] Hugging Face account
- [ ] Weights & Biases account (optional, for tracking training runs)
- [ ] An LLM API key for Project 3 (needed by Week 10)

---

## 4. Phase 1: Foundations (Weeks 1–4)

**Course:** [Harvard CS50's Introduction to Artificial Intelligence with Python](https://www.harvardonline.harvard.edu/course/cs50s-introduction-artificial-intelligence-python) (edX, free to audit)
**Supporting:** [PyTorch "Learn the Basics"](https://pytorch.org/tutorials/beginner/basics/intro.html)
**Project:** Project 1, LLM Fine-Tuning & Evaluation

### Week 1: Search, Knowledge, Uncertainty
- [ ] Enroll in CS50 AI
- [ ] Lecture 0 (Search) + projects: Degrees, Tic-Tac-Toe
- [ ] Lecture 1 (Knowledge) + projects: Knights, Minesweeper
- [ ] Lecture 2 (Uncertainty) + projects: PageRank, Heredity
- [ ] Set up the Python/PyTorch environment
- [ ] Decide whether to apply to the job now (see Section 6)

### Week 2: Optimization, Learning
- [ ] Lecture 3 (Optimization) + its projects
- [ ] Lecture 4 (Learning) + its projects, including the first reinforcement learning exposure (Nim)
- [ ] PyTorch tutorials: tensors, datasets, building a model, training loop

### Week 3: Neural Networks + Project 1 starts
- [ ] Lecture 5 (Neural Networks) + its projects
- [ ] **Project 1:** choose the task, dataset, and base model
- [ ] **Project 1:** write the evaluation script and record the baseline score

### Week 4: Language + Project 1 finishes
- [ ] Lecture 6 (Language) + its projects
- [ ] **Project 1:** fine-tune the model (LoRA recommended for speed)
- [ ] **Project 1:** run at least one variation and compare on the same test set
- [ ] **Project 1:** error analysis of 10–20 failures, then complete the README results

### ✅ Phase 1 checkpoint
- [ ] CS50 AI complete
- [ ] Project 1 public with a before/after results table and error analysis
- [ ] Learning log has 4 entries

---

## 5. Phase 2: Reinforcement Learning (Weeks 5–8)

**Course:** [Columbia's Decision Making and Reinforcement Learning](https://www.coursera.org/learn/dmrol) (Coursera)
**Supporting:** [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course) (free), [Gymnasium docs](https://gymnasium.farama.org), [Stable-Baselines3 docs](https://stable-baselines3.readthedocs.io)
**Project:** Project 2, Sparse-Reward RL Environment

### Week 5: Utility, bandits, MDPs + environment design
- [ ] Columbia course modules 1–3
- [ ] **Project 2:** write the environment spec (states, actions, reward, episode end)
- [ ] **Project 2:** implement the environment and pass `check_env`
- [ ] **Project 2:** add a random-agent baseline

### Week 6: Dynamic programming, Monte Carlo + first training
- [ ] Columbia course modules 4–6
- [ ] **Project 2:** train PPO on the pure sparse reward
- [ ] **Project 2:** plot success rate and episode length; test different grid sizes

### Week 7: Temporal difference methods + improving learning
- [ ] Columbia course modules 7–8 and the final assignment
- [ ] **Project 2:** reward shaping experiment
- [ ] **Project 2:** curriculum learning experiment
- [ ] **Project 2:** all runs compared on one chart; check for reward hacking

### Week 8: Deep RL bridge + write-up
- [ ] Hugging Face Deep RL Course, units 1–3 (deep Q-learning, policy gradients, PPO)
- [ ] **Project 2:** record a GIF of the trained agent
- [ ] **Project 2:** complete the README results and lessons learned

### ✅ Phase 2 checkpoint
- [ ] Columbia RL course complete
- [ ] Project 2 public with learning curves, comparison chart, and agent GIF
- [ ] Can explain in plain words: MDPs, value functions, policy gradients, PPO, and why sparse rewards are hard

---

## 6. Phase 3: Agents & Evaluations (Weeks 9–12)

**Course (pick one):**
- ColumbiaX Machine Learning (edX) for stronger math foundations, **or**
- [Berkeley CS285 Deep RL](https://rail.eecs.berkeley.edu/deeprlcourse/) lectures (free, not Ivy) for deeper RL

**Project:** Project 3, Agent Evaluation Benchmark

### Week 9: Task design
- [ ] Course: weeks 1–2 of the chosen option
- [ ] **Project 3:** task format spec (instruction, sandbox setup, automatic checker, difficulty)
- [ ] **Project 3:** first 10 tasks written and manually verified

### Week 10: Agent + harness
- [ ] Course: weeks 3–4
- [ ] **Project 3:** agent loop with 3–5 tools
- [ ] **Project 3:** harness that resets the sandbox, runs the agent, runs the checker, and logs everything
- [ ] **Project 3:** expand to 20–30 tasks

### Week 11: Run + analyze
- [ ] Course: weeks 5–6
- [ ] **Project 3:** run each task at least 3 times
- [ ] **Project 3:** success rates overall and by difficulty
- [ ] **Project 3:** label every failure and chart the categories

### Week 12: Polish + apply
- [ ] **Project 3:** write the findings and "what might fix it" section
- [ ] Polish all three READMEs (see the checklist in Section 9)
- [ ] Pin the three repos on the GitHub profile
- [ ] Update résumé and LinkedIn
- [ ] Submit applications

### ✅ Phase 3 checkpoint
- [ ] Three complete, public projects
- [ ] Résumé updated with project bullets
- [ ] Applications submitted

---

## 7. Job Application Track (runs alongside)

### Apply early
Job postings can close, and hiring processes take weeks. Applying in **Week 1–2** with projects "in progress" is reasonable. By the time interviews happen, the portfolio will be much stronger.

### Résumé bullets (fill in the real numbers as they come)
- *Fine-tuned [model] on [task] with LoRA, improving [metric] from [X] to [Y]; built evaluation pipeline and error analysis.*
- *Designed a custom sparse-reward RL environment in Gymnasium; trained PPO agents and showed reward shaping and curriculum learning raised success rate from [X]% to [Y]%.*
- *Built a [N]-task benchmark for evaluating LLM agents with automatic checkers; identified the top failure modes across [N] runs.*

### Safety & impact reading (the "care about safety" qualification)
Read a little each week and be ready to talk about it in interviews:
- [ ] Anthropic's published research and blog posts on alignment, evaluations, and responsible scaling
- [ ] Reward hacking and specification gaming (connects directly to Project 2)
- [ ] How AI labs evaluate agents for dangerous or unreliable behavior (connects directly to Project 3)

### Interview prep (Weeks 10–12 and ongoing)
- [ ] **Coding:** Python practice, including implementing ML pieces from scratch (training loop, attention, a simple RL algorithm)
- [ ] **ML fundamentals:** loss functions, overfitting, evaluation design, RL basics
- [ ] **Project deep-dives:** a 5-minute walkthrough of each project covering the goal, decisions, results, and what I'd do next
- [ ] **Behavioral:** stories about collaboration, disagreement, and working with product teams
- [ ] **"Why this company / why safety":** a genuine, specific answer

---

## 8. Stretch Goals (only if ahead of schedule)

- **Multimodal:** fine-tune a small vision-language model on an image-and-text task (covers the multimodal preferred qualification)
- **Computer use:** add browser or GUI tasks to the Project 3 benchmark
- **Scale:** run Project 2 with more parallel environments and document the training speed-up (ML infrastructure experience)
- **Share:** write a short blog post or LinkedIn post about one project's findings

---

## 9. README Quality Checklist (for every project)

- [ ] One-sentence summary at the top
- [ ] Why it matters (which skill it demonstrates)
- [ ] How to run it in 3 commands or fewer
- [ ] Results table with real numbers
- [ ] At least one chart or image
- [ ] Honest "what didn't work" section
- [ ] "What I'd do next" section
- [ ] No secrets or API keys committed

---

## 10. If I Fall Behind

- **One week behind:** cut the optional supporting tutorials, not the projects.
- **Two or more weeks behind:** extend the plan to 14–16 weeks. A finished project is worth more than an unfinished one done on schedule.
- **Stuck on a bug for 3+ hours:** write down what I tried, ask for help (forums, Discord, Claude), and move to another task.
- **Course too easy:** speed through the videos and spend the saved time on projects.
- **Course too hard:** slow down on that module; the projects matter more than the certificate.

---

## 11. Progress Tracker

| Week | Phase | Course progress | Project progress | Hours | Done |
|---|---|---|---|---|---|
| 1 | Foundations | CS50 AI L0–L2 | Setup | | ☐ |
| 2 | Foundations | CS50 AI L3–L4 | PyTorch basics | | ☐ |
| 3 | Foundations | CS50 AI L5 | P1: baseline | | ☐ |
| 4 | Foundations | CS50 AI L6 | P1: fine-tune + results | | ☐ |
| 5 | RL | Columbia RL M1–3 | P2: environment | | ☐ |
| 6 | RL | Columbia RL M4–6 | P2: first training | | ☐ |
| 7 | RL | Columbia RL M7–8 | P2: experiments | | ☐ |
| 8 | RL | HF Deep RL U1–3 | P2: write-up | | ☐ |
| 9 | Agents & Evals | Course wk 1–2 | P3: task design | | ☐ |
| 10 | Agents & Evals | Course wk 3–4 | P3: agent + harness | | ☐ |
| 11 | Agents & Evals | Course wk 5–6 | P3: run + analyze | | ☐ |
| 12 | Agents & Evals | — | P3: write-up + apply | | ☐ |
