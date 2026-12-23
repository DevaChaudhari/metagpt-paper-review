# Questions I prepared for

Short answers to the questions I expected after the talk. Table, figure and section numbers refer to the MetaGPT paper (Hong et al., ICLR 2024).

**How is this different from ChatDev?**

ChatDev agents chat. MetaGPT agents swap structured documents through a shared pool and run their code. Executability 3.75 vs 2.25.

**Why not just one big GPT-4 prompt?**

In the ablation, an Engineer alone scores 1 out of 4. Splitting the work gives each call a smaller, clearer job. Only two tasks, though.

**Is it cheaper?**

Per line of code, yes, about half. In total, no: about 62 percent more tokens than ChatDev.

**Would it work with open source models?**

Not yet. DeepSeek Coder 33B got 1.4 out of 4 and GPT-3.5 got 2.8 (Table 5).

**Is the 81.7 vs 81.2 comparison fair?**

Not perfectly. Table 7 used gpt-4-0613, and the paper doesn't say which GPT-4 version MetaGPT used. But it is the authors' own best GPT-4 number, and they tuned their own prompts too.

**Is Pass@1 fair?**

MetaGPT can debug up to 3 times before it submits, and it makes many more calls than one GPT-4 call. So it isn't compute matched.

**Why can't 3.75 be an average of seven scores?**

Seven whole number scores can only average to multiples of one seventh, like 3.71 or 3.86. So Table 1 must come from a different, unstated setup, such as several runs or raters.

**Was the QA Engineer tested?**

No. Table 3 only covers four roles, so we don't know what QA adds.

**Were the seven tasks random?**

Section 4.1 says random but never says how they were picked, and Appendix C.1 says they are the first seven listed in Table 8.

**Could HumanEval be in GPT-4's training data?**

Possibly, it has been public since 2021. That would inflate every GPT-4 based number, MetaGPT's included.

**Isn't running tests old?**

Yes. Reflexion and CodeT already did it. MetaGPT's contribution is building it into a team workflow.

**Does this work outside software?**

Untested. Fields with clear procedures, like data analysis or report writing, could try it.

**Is MCP the same as the message pool?**

No. MCP connects an agent to tools and data. A2A is closer, since it handles messages between agents.

**What did the 2025 failure study find about MetaGPT?**

Fewer design and coordination failures than ChatDev, but 1.56 times more verification failures, which fits the self testing problem.

**Why is self testing like testing on training data?**

A validation set is kept apart from the model. Here the same model writes the code and the tests, so if it misreads the task, the tests carry the same mistake and still pass.

**How do you know the ablation used only two tasks?**

Section 4.4 says two tasks, and every average in Table 3 ends in .0 or .5, which is what two tasks give.

**Which model did ChatDev run on?**

The paper doesn't say, for ChatDev or any other baseline. If it wasn't GPT-4, the gap in Table 1 mixes up the framework and the model.

**Why do AutoGPT, LangChain and AgentVerse all score 1?**

They failed all seven tasks in Table 4. So the table can't show how they compare, and the paper doesn't explain why they all failed.

**How long does MetaGPT take?**

541 seconds in Table 1. The paper's text says 503, but that's the number for the version without executable feedback.

**Table 5 says 3.8. Is that another inconsistency?**

Not really. Table 5 used five different tasks, so a different score is expected. The real problem is Tables 1 and 4, which score the same seven tasks and still disagree.

**What is the AgentStore issue?**

Appendix A.2 and Figure 6 show the authors' AgentStore offering agents that act as real people, like Einstein and Marvin Minsky. That needs clear AI labels and consent.

**Did any tasks fail completely?**

Probably. Table 9's average for human fixes only counts tasks scored 2, 3 or 4, which suggests some of the 70 scored 1.

