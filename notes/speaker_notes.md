# Speaker notes

What I say on each slide of `slides/metagpt_paper_review.pptx`. The talk runs for about seven minutes.

## Slide 1: MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework (about 13 sec)

Hi everyone, I'm Devendra. I'm presenting MetaGPT from ICLR 2024. In one line, the authors built a software company where every employee is an AI agent.

## Slide 2: Outline (about 7 sec)

I'll cover the problem, how MetaGPT works, the results, then my own critique and ethics.

## Slide 3: The problem: AI agents that just chat (about 25 sec)

LLM agents can now plan, use tools and write code, so the next step is a team of them. The problem is how they talk: free text, like this example from the paper. When one agent makes a small mistake, the next one builds on it. The authors call this cascading hallucination.

## Slide 4: Background: how we got here (about 24 sec)

For context, Chain of Thought got one model to reason step by step, ReAct added tools, and Reflexion let an agent learn from failed tests. CAMEL and ChatDev put several agents together, but they coordinate by chatting. MetaGPT keeps ReAct style agents and changes how the team is organised.

## Slide 5: Idea 1: give every agent a job (SOPs) (about 23 sec)

MetaGPT has three ideas. First, SOPs, standard operating procedures, the way a real software company runs. Five agents get fixed jobs: the Product Manager writes requirements, the Architect designs, the Project Manager splits tasks, the Engineer codes and QA writes tests. Their motto: code equals SOP of team.

## Slide 6: Idea 2: documents, not chit chat (about 24 sec)

Second, instead of chatting, each agent fills in a fixed template, like a requirements doc or an API spec. Everything goes into a shared message pool. Agents publish their work and subscribe only to what they need, a bit like Kafka. So information doesn't get twisted as it passes along.

## Slide 7: Idea 3: actually run the code (about 37 sec)

Third, the Engineer actually runs its code. It writes unit tests, runs them, reads the real errors and fixes them, up to three retries. A model can talk itself into broken code, but not past an error message. It's like a validation step when training a model, with one catch: the model writes its own tests, which is closer to testing on training data. Running tests isn't new on its own, Reflexion did it too. What's new is building it into the team.

## Slide 8: Experiments: how they tested it (about 19 sec)

They tested on HumanEval and MBPP, scored by Pass at 1, the share of problems where the first submitted answer is correct. They also built SoftwareDev, 70 app tasks, with 7 used for the comparison and scored by humans.

## Slide 9: Results 1: coding benchmarks (about 22 sec)

MetaGPT scores 85.9 percent on HumanEval and 87.7 on MBPP, the best they tested. GPT-4 alone shows 67. The two bars before are MetaGPT without running its code, so that step adds about 4 to 5 points. Remember that 67, I'll come back to it.

## Slide 10: Results 2: building full apps vs ChatDev (about 20 sec)

Against ChatDev on full apps, MetaGPT scores 3.75 out of 4, close to flawless, while ChatDev's 2.25 means it runs but is buggy. It needs three times fewer human fixes. But look at the orange row: in total it uses more tokens.

## Slide 11: Results 3: do the extra roles help? (about 25 sec)

Do the roles actually matter? With only an Engineer, the code doesn't work at all. Each added role cuts human fixes, though adding the Project Manager without the Architect leaves executability at 2. The full team scores 4, for about 50 percent more cost. But this used only two tasks, and the QA Engineer was never tested.

## Slide 12: Critical analysis 1: are the numbers fair? (about 43 sec)

Now my own analysis. Remember that 67 percent? Their own Table 7 shows GPT-4 reaching 81 with better output parsing, and MetaGPT without running its code scores 81.7. So on HumanEval, nearly all the gain comes from running the code, not the team. To be fair, they tuned their own prompts too. Next, the 100 percent task completion claim is never defined, and 9 of 11 listed tasks needed human fixes. Tables 1 and 4 score the same seven tasks and disagree. And the ablation used only two tasks.

## Slide 13: Critical analysis 2: strengths and limits (about 28 sec)

To be balanced: the idea is simple, the code is open source, and running code is a smart check. But it depends on GPT-4: with DeepSeek Coder it drops to 1.4 out of 4. The Engineer also grades its own work with its own tests. And Pass at 1 lets MetaGPT retry, while GPT-4 gets one call.

## Slide 14: Ethical and practical issues (about 31 sec)

On ethics, the authors say programming gets easier and the user stays responsible. Their own paper undercuts that. It claims full human control, but admits the agents are hard to interrupt. The Engineer runs code it wrote itself, so it needs a sandbox. For privacy, they offer open source models, but those scored 1.4 out of 4. And it automates the tasks juniors learn on.

## Slide 15: Future work, and where this idea is now (about 29 sec)

The authors suggest agents that improve their own prompts, and agent economies. Since then, the same team's AFlow searches for the workflow automatically, which answers the rigidity problem. A 2025 study found seven multi agent systems, MetaGPT included, failing 41 to 87 percent of the time. And in my own LangGraph projects, structured state works far better than free chat.

## Slide 16: Conclusion (about 20 sec)

To wrap up: on full apps, a human process beats free chat. Running code beats reading it, though the AI still writes its own tests. And the gains are real, but smaller than the headline. Thanks for listening, happy to take questions.
