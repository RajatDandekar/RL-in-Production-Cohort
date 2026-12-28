# RL in Production: course material

Slides, notes and notebooks for the live course on [Maven](https://maven.com/rajat-dandekar/rl-production-cohort), taught by Dr. Rajat Dandekar, Vizuara. New lectures are added here after each class. Recordings are on Maven.

| Lecture | Slides | Notebooks |
|---|---|---|
| [1 · Policy gradients, the advantage and PPO](lecture-01/) | [Web](https://rl-production-lecture-1.vercel.app) · [PDF](lecture-01/Lecture-1-slides.pdf) | Build the archer [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-01/Build_the_Archer.ipynb)<br>Teach a robot with PPO [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-01/Teach_a_Robot_PPO.ipynb) |
| [2 · RLHF from scratch](lecture-02/) | [Web](https://rl-production-lecture-2.vercel.app) · [PDF](lecture-02/Lecture-2-slides.pdf) | The Socratic tutor with PPO (Assignment 1) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-02/Socratic_Tutor_PPO.ipynb) |
| [3 · GRPO and its variants](lecture-03/) | [Web](https://rl-production-lecture-3.vercel.app) · [PDF](lecture-03/Lecture-3-slides.pdf) · [Board notes](lecture-03/Lecture-3-Board-Notes.pdf) | Build a reasoning model with GRPO (Assignment 2) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-03/Reasoning_Model_GRPO.ipynb)<br>The Tiny Painter, a snowman with GRPO (Assignment 3) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-03/Tiny_Painter_GRPO.ipynb) |
| [4 · From preferences to agents: DPO and agentic RL](lecture-04/) | [Web](https://rl-production-lecture-4.vercel.app) · [PDF](lecture-04/Lecture-4-slides.pdf) · [Board notes](lecture-04/Lecture-4-Board-Notes.pdf) | Teach a small AI to use a computer [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RajatDandekar/RL-in-Production-Cohort/blob/main/lecture-04/Computer_Use_GRPO.ipynb) |

If a web link does not open, use the PDF. It has the same slides, without the moving parts.

## The painter experiment

In Lecture 3 we taught a 27B model to paint in oils with GRPO. The full code, the logs of all five runs and a step-by-step guide are in [`painter-experiment/`](painter-experiment/). One full training run cost us about $75.

## More material

The recorded self-paced course, with its labs and research projects, is in [RL-in-Production-Bootcamp-Resources](https://github.com/VizuaraAI/RL-in-Production-Bootcamp-Resources).

## Questions

Ask in the community channels on Maven, or open an issue here.
