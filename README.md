# Computational cognitive science in Python

A free course in 21 lessons on what cognitive science knows about the mind today, from neurons to consciousness,
tested in code. Each lesson takes one finding, puts a model written from scratch next to real data from people or
brains, and says what the result means for AI.

The course is written for four kinds of readers at once: AI engineers, neuroscientists, psychologists and
philosophers. Every lesson is a notebook that runs on a free GPU on Kaggle or Colab, and a post on
[blog.korolevalab.com](https://blog.korolevalab.com/teaching/computational-cognitive-science/) with all of its
outputs and figures. You need to read Python and know what a regression is; the neuroscience and psychology are
introduced as they come.

## Lessons

### Part 1. Brain and model

| | Lesson | Notebook |
|---|---|---|
| 1 | [fMRI encoding models predict brain activity from GPT-2](https://blog.korolevalab.com/blog/2026/cognitive-science-01-fmri-encoding/)<br>Sixteen hours of one person's fMRI while listening to stories, and GPT-2's activations for every word. Ridge regression from scratch for 81,126 voxels, a noise ceiling from ten listenings, layers, model sizes and hours of data, and which twenty seconds of a story someone heard, read from their brain. | [Kaggle](https://www.kaggle.com/code/qmarva/cognitive-science-01-fmri-encoding-models) · [Colab](https://colab.research.google.com/github/mlsamurai/computational-cognitive-science/blob/main/notebooks/colab/c01_fmri_encoding.ipynb) |
| 2 | Dendrites, spikes and learning without backpropagation | coming |
| 3 | Perception as Bayesian inference, from visual illusions to hallucinations | coming |

### Part 2. Seeing and attending

| | Lesson | Notebook |
|---|---|---|
| 4 | Vision models and the ventral stream, from tuning curves to shape bias | coming |
| 5 | Attention, working memory and the binding problem in people and VLMs | coming |
| 6 | Intuitive physics and core knowledge in infants and V-JEPA | coming |

### Part 3. Memory and knowledge

| | Lesson | Notebook |
|---|---|---|
| 7 | False memories, replay and memory as reconstruction | coming |
| 8 | Place cells, grid cells and cognitive maps of abstract spaces | coming |
| 9 | How people organize concepts, from millions of odd-one-out choices | coming |
| 10 | Compositional generalization, from Fodor and Pylyshyn to meta-learning | coming |

### Part 4. Learning, choosing, acting

| | Lesson | Notebook |
|---|---|---|
| 11 | Dopamine, TD learning, habits and plans | coming |
| 12 | Prospect theory, cognitive biases and resource-rational decisions | coming |
| 13 | Causal learning in children and AI agents with the blicket detector | coming |
| 14 | Motor control, forward models and why you cannot tickle yourself | coming |

### Part 5. Language and intelligence

| | Lesson | Notebook |
|---|---|---|
| 15 | Language and thought, from reading times to Russian blues | coming |
| 16 | Learning language from a child's data with BabyLM | coming |
| 17 | Fluid intelligence, analogy and the ARC benchmark | coming |

### Part 6. Other minds and inner life

| | Lesson | Notebook |
|---|---|---|
| 18 | Theory of mind, false-belief tests and cultural learning in LLMs | coming |
| 19 | Emotions, interoception and homeostatic reinforcement learning | coming |
| 20 | Consciousness, metacognition and global workspace ignition | coming |
| 21 | Cognitive architectures for AI agents, from ACT-R to CoALA | coming |

## What is here

`notebooks/` holds every lesson twice, for Colab and for Kaggle, and `assets/` the figures and covers they show. The
notebooks install their small helper package, `tfs`, from
[the first course's repository](https://github.com/mlsamurai/transformers-from-scratch/tree/main/src/tfs). The data
each lesson uses is downloaded by the notebook from its original source, under that source's licence; the fMRI of
lesson 1 is the CC0 dataset of [LeBel et al. (2023)](https://doi.org/10.1038/s41597-023-02437-z) on OpenNeuro.

## Citing

[CITATION.cff](CITATION.cff) has the reference; GitHub shows it under "Cite this repository".

## License

Code under the [MIT License](LICENSE).
