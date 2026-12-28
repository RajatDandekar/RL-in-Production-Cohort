# Lecture 4 · From preferences to agents: DPO and agentic RL

Slides: [web](https://rl-production-lecture-4.vercel.app) · [PDF](Lecture-4-slides.pdf) · [Board notes](Lecture-4-Board-Notes.pdf)

The web version has the films of the real runs. The PDF shows the last picture of each film.

**Run it yourself · Teach a small AI to use a computer.** A model with 2B parameters looks at the screen of a real Linux desktop and writes one action at a time. GRPO on a free T4 teaches it which action fits the job. Choose the T4 and press Run all. It takes about 28 minutes, and there is nothing to fill in. In our three runs, on names it never trained on, it went from 3–5 to 24 of 24 opened folders, and from 2–3 to 21–24 of 24 deleted files. These are small jobs in one program. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-04/Computer_Use_GRPO.ipynb)

**The full study.** The large version of the notebook, with films and results: [teaching-ai-to-use-a-computer.vercel.app](https://teaching-ai-to-use-a-computer.vercel.app).

## The agents in the lecture

| Agent | Paper | Code |
|---|---|---|
| DeepEyes, zooms into a picture | [2505.14362](https://arxiv.org/abs/2505.14362) | [GitHub](https://github.com/Visual-Agent/DeepEyes) |
| Search-R1, searches while it thinks | [2503.09516](https://arxiv.org/abs/2503.09516) | [GitHub](https://github.com/PeterGriffinJin/Search-R1) |
| ReTool, runs Python while it thinks | [2504.11536](https://arxiv.org/abs/2504.11536) | [GitHub](https://github.com/ReTool-RL/ReTool) |
| SWE-Gym, real software tasks with tests | [2412.21139](https://arxiv.org/abs/2412.21139) | [GitHub](https://github.com/SWE-Gym/SWE-Gym) |

To choose an environment framework, start with [the ultimate guide to RL environments](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide) from Hugging Face.
