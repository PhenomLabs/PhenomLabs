# Hi, I’m Aryan Saraf

I build developer tools at **PhenomLabs**. When an AI agent changes 12 files to fix one bug, I want to know which edits actually mattered.

[![Proof by PhenomLabs. Your AI agent says it’s done. Make it prove it. Watch the prototype demo.](https://raw.githubusercontent.com/PhenomLabs/PhenomLabs/main/docs/proof.gif)](https://phenomlabs.github.io/PhenomLabs/#demo)

**[▶ Watch Proof work · 25s](https://phenomlabs.github.io/PhenomLabs/#demo)**　 · 　[Preview the agent skill · 20s](https://phenomlabs.github.io/PhenomLabs/#vision)　 · 　[LinkedIn ↗](https://www.linkedin.com/in/aryan-saraf110/)

### Building Proof

Proof is a local Python prototype. It takes edits out of a temporary copy of a commit, reruns the tests and shows you what broke.

In my first experiment, I bundled a CSV parser fix with a change to a display label. Removing the fix brought the bug back. Removing the label change left **all six tests green**, even though users would see different text. Proof pulled that edit into a separate patch for review.

**What did your coding agent add that you never asked for?** [Tell me on LinkedIn](https://www.linkedin.com/in/aryan-saraf110/).

### More from the lab

| Project | Try it |
| --- | --- |
| [**QueueLab**](https://github.com/PhenomLabs/queuelab) · JavaScript | [Simulate a traffic spike](https://phenomlabs.github.io/queuelab/) and watch a queue recover after a worker outage. |
| [**latency-diff**](https://github.com/PhenomLabs/latency-diff) · Python | [Compare two traces](https://github.com/PhenomLabs/latency-diff#try-it) where median search time holds steady and p95 jumps by 35 ms. |
