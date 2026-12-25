# Computational Cognitive Science

A free course on cognitive science where AI models, the human brain and psychology meet. Each lesson takes one finding
about the mind, from neurons to consciousness, and works through it on real data from people or brains, next to the
models that try to explain it.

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
| 2 | [A single biological neuron computes like a deep neural network](https://blog.korolevalab.com/blog/2026/cognitive-science-02-biological-neuron/)<br>A human neuron from the Allen Cell Types Database and a leaky integrate-and-fire model fitted to it, a simulated cortical cell that takes a seven-layer network to copy, a race between one layer and seven, and learning without backpropagation: random feedback, Oja's and Sanger's rules and a sparse code for photographs. | [Kaggle](https://www.kaggle.com/code/qmarva/cognitive-science-02-a-neuron-as-a-deep-network) · [Colab](https://colab.research.google.com/github/mlsamurai/computational-cognitive-science/blob/main/notebooks/colab/c02_biological_neuron.ipynb) |
| 3 | [Perception as Bayesian inference, from optical illusions to hallucinations](https://blog.korolevalab.com/blog/2026/cognitive-science-03-bayesian-brain/)<br>The dress survey, 72,000 dot estimates with a known prior, a slow-speed prior read out of speed judgments, an orientation prior measured in photographs, the same optical illusions for 256 people and a vision language model, 447 people who heard tones that were never played, and a predictive coding network that sees digits in noise. | [Kaggle](https://www.kaggle.com/code/qmarva/cognitive-science-03-the-bayesian-brain) · [Colab](https://colab.research.google.com/github/mlsamurai/computational-cognitive-science/blob/main/notebooks/colab/c03_bayesian_brain.ipynb) |

### Part 2. Seeing and attending

| | Lesson | Notebook |
|---|---|---|
| 4 | [Vision models and the ventral stream, from tuning curves to shape bias](https://blog.korolevalab.com/blog/2026/cognitive-science-04-ventral-stream/)<br>Hubel and Wiesel's gratings on a ResNet-50, face and category channels and what their lesions cost, 168 IT and 88 V4 sites of two monkeys predicted by ridge regression written from scratch, human and monkey IT on 92 images, Geirhos's cue-conflict images for ten people and the network, and twenty models from AlexNet to ViT-H, where better ImageNet accuracy stopped meaning a better model of IT. | [Kaggle](https://www.kaggle.com/code/qmarva/cognitive-science-04-the-ventral-stream) · [Colab](https://colab.research.google.com/github/mlsamurai/computational-cognitive-science/blob/main/notebooks/colab/c04_ventral_stream.ipynb) |
| 5 | [Attention, working memory and the binding problem in people and VLMs](https://blog.korolevalab.com/blog/2026/cognitive-science-05-attention-binding/)<br>Wolfe's visual search data and Guided Search fitted from scratch, people's search against the clock, the same displays for Qwen3-VL with its attention maps, dots counted after flashes of 40 to 640 ms, Treisman's illusory conjunctions in 200 people and in the model, swap errors in working memory with a mixture model fitted by EM, a spotlight added to the model, and six models from Qwen3-VL-2B to Qwen3.5-9B. | [Kaggle](https://www.kaggle.com/code/qmarva/cognitive-science-05-attention-and-binding) · [Colab](https://colab.research.google.com/github/mlsamurai/computational-cognitive-science/blob/main/notebooks/colab/c05_attention_binding.ipynb) |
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
Lesson 2 uses the simulations of [Beniaguev, Segev & London (2021)](https://doi.org/10.1016/j.neuron.2021.07.002)
from their Kaggle datasets (CC BY-SA 4.0), one cell of the [Allen Cell Types Database](https://celltypes.brain-map.org)
(Allen Institute terms of use, for research and other noncommercial purposes), Fashion-MNIST and the Kodak test
photographs. Lesson 3 uses the dress survey of Lafer-Sousa and Conway (MIT), the dot estimates of Xiang et al. from
the Confidence Database (CC0), the orientation data of Bays shared by Taylor and Bays (GPL-3.0), the conditioned
hallucination data of Martin et al. (CC BY 4.0), and, downloaded at run time without being redistributed, the speed
judgments of Stocker and Simoncelli and the illusion game of Makowski et al., whose repositories carry no licence.
Lesson 4 uses the public half of the monkey recordings of Majaj et al. (2015) as Brain-Score distributes them, the
92-image data of Kriegeskorte et al. (2008) from the RSA toolbox (MIT), the cue-conflict images and human responses of
Geirhos et al. (2019) (CC BY 4.0), and model weights from torchvision, from Geirhos et al. and from Salman et al. (2020,
MIT), each under its own terms.
Lesson 5 uses the illusory conjunction data of Gunschera et al. (2023) (CC BY 4.0) and, downloaded at run time without
being redistributed, the visual search data of Wolfe, Palmer and Horowitz (2010) from the Wolfe lab's page, the
numerosity data of Cheyette and Piantadosi (2020) and the working memory data of Bays, Catalao and Husain (2009) from
OSF, which carry no licence; the Qwen3-VL and Qwen3.5 weights are under Apache-2.0.

## Citing

[CITATION.cff](CITATION.cff) has the reference; GitHub shows it under "Cite this repository".

## License

Code under the [MIT License](LICENSE). The figures of lesson 2 drawn from the simulations of Beniaguev et al. (its
hero figure, the neuron of `point-vs-cell` and its cover) are adapted from CC BY-SA 4.0 data and are shared under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) too.
