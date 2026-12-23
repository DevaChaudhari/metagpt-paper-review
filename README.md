# MetaGPT paper review

A critical review of *MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework* (Hong et al., ICLR 2024), written up as a 17 slide talk with speaker notes and prepared Q&A.

I build multi agent systems with LangGraph, so I wanted to read one of the papers that shaped how these systems are designed, and check whether its numbers really support its claims.

![Title slide](images/slide_01.png)

## What I learnt / practised

- **Reading a research paper against its own appendix.** The headline result compares MetaGPT (85.9% on HumanEval) with GPT-4 at 67%. The paper's own Table 7 shows GPT-4 reaching 81.2% with better output parsing, which changes the story (slide 12).
- **Separating what each component contributes.** MetaGPT without executable feedback scores 81.7%, so on HumanEval nearly all of the gain over GPT-4 comes from running the code, not from the team of agents (slides 9 and 12).
- **Checking numbers for internal consistency.** Tables 1 and 4 report different scores for what looks like the same 7 tasks, and an average of 3.75 cannot come from 7 whole number scores (slide 12).
- **Judging the strength of an evaluation.** The role ablation uses 2 tasks, the head to head comparison uses 7 of 70, the scores are given by unnamed human raters, and the QA Engineer is never ablated (slides 11 to 13).
- **Multi agent design patterns.** Role specialisation through SOPs, structured documents instead of free chat, a shared message pool with publish and subscribe, and an execute and debug loop (slides 5 to 7).
- **Linking the paper to current practice.** How the same ideas show up in LangGraph shared state, A2A and MCP, and what follow up work (AFlow, Cemri et al.) found (slide 15).
- **Explaining a paper in seven minutes.** Cutting a long paper down to one idea per slide, with the detail moved into speaker notes and backup answers.

## Architecture

This is the MetaGPT workflow as I present it in the talk: five role agents working as an assembly line, passing structured documents through a shared message pool, with the Engineer running its own code.

```mermaid
flowchart LR
    U["One line requirement"] --> PM["Product Manager"]
    PM -->|"PRD"| POOL[("Shared message pool")]
    POOL -->|"PRD"| AR["Architect"]
    AR -->|"System design"| POOL
    POOL -->|"System design"| PJ["Project Manager"]
    PJ -->|"Task list"| POOL
    POOL -->|"Tasks and design"| EN["Engineer"]
    subgraph FB["Executable feedback (up to 3 retries)"]
        EN -->|"Code"| T["Write and run unit tests"]
        T -->|"Real error messages"| EN
    end
    EN -->|"Code"| POOL
    POOL -->|"Code"| QA["QA Engineer"]
    QA --> OUT["Working software"]
```

Each agent publishes a fixed format document to the pool and subscribes only to what its role needs, so an agent starts only when its inputs are ready. The Engineer then writes unit tests, runs them and fixes the code from the real error messages, up to three times, before the QA Engineer tests the result.

## Tools and libraries

- PowerPoint for the slides
- The MetaGPT paper and its appendix (arXiv:2308.00352) as the primary source
- Follow up reading: ReAct, Reflexion, CodeT, CAMEL, ChatDev, AFlow and Cemri et al. (2025). The full list is on slide 17.

## Project structure

```
metagpt-paper-review/
├── slides/
│   ├── metagpt_paper_review.pptx   # the deck, with speaker notes
│   └── metagpt_paper_review.pdf    # same deck as a PDF
├── notes/
│   ├── speaker_notes.md            # what I say on each slide
│   └── likely_questions.md         # 22 questions I prepared answers for
├── images/                         # slide previews used in this README
└── README.md
```

## Data

There is no dataset in this repo. Every number in the slides is taken from the paper, and each results slide names the table or figure it comes from. The paper itself is not included here. You can read it at [arxiv.org/abs/2308.00352](https://arxiv.org/abs/2308.00352).

Slides 5, 6 and 9 reproduce Figures 1, 2 and 4 from the paper, credited on each slide.

## How to run

There is no code to run. Open `slides/metagpt_paper_review.pdf` to read the slides, or the `.pptx` to see them with speaker notes. The notes are also in `notes/speaker_notes.md`.

## Key results or outputs

What the paper reports:

| Measure | Baseline | MetaGPT | Source |
|---|---|---|---|
| HumanEval Pass@1 | 67% (GPT-4) | 85.9% | Figure 4 |
| MBPP Pass@1 | 67.7% (Codex + CodeT) | 87.7% | Figure 4 |
| Executability, 1 to 4 | 2.25 (ChatDev) | 3.75 | Table 1 |
| Human fixes needed | 2.5 (ChatDev) | 0.83 | Table 1 |
| Total tokens used | 19,292 (ChatDev) | 31,255 | Table 1 |

What I found when I checked those numbers:

- GPT-4 reaches 81.2% on HumanEval with better output parsing (Table 7), against 81.7% for MetaGPT without executable feedback. The team structure adds very little on this benchmark. Running the code adds 4.2 points.
- The "100% task completion" claim is never defined, and 9 of the 11 tasks listed in Table 9 still needed human fixes.
- Pass@1 lets MetaGPT debug up to 3 times before it submits, while GPT-4 gets a single call.
- The framework depends on GPT-4. With DeepSeek Coder 33B, executability falls to 1.4 out of 4 (Table 5).
- It uses 62% more tokens than ChatDev in total, even though it is cheaper per line of code.

My conclusion: on full applications, giving agents roles, structured documents and a real execution check does beat free chat. The gains are real, but smaller than the headline numbers suggest.

![Critical analysis slide](images/slide_12.png)

![Strengths and limits slide](images/slide_13.png)

## What I would explore next

- Run MetaGPT myself on a few SoftwareDev style tasks with a current model, and see whether the gap to a single well prompted model has closed.
- Rebuild the same five role pipeline in LangGraph with typed shared state, and compare it with a free chat version on the same tasks.
- Give the tests to a separate agent that never sees the code, to see how much the self testing problem matters in practice.
- Read AFlow in the same depth, since it replaces the hand written SOPs with a searched workflow.

## Reference

Hong, S., Zhuge, M., Chen, J., et al. (2024). MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework. ICLR 2024. [arXiv:2308.00352](https://arxiv.org/abs/2308.00352)
