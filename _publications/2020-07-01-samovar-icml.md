---
title: "Meta-Learning with Shared Amortized Variational Inference"
collection: publications
category: conferences
permalink: /publication/2020-07-01-samovar-icml
# excerpt: "The paper proposes a novel amortized variational inference scheme for an empirical Bayes meta-learning model, where model parameters are treated as latent variables."
date: 2020-07-01
venue: 'International Conference on Machine Learning'
slidesurl: "https://icml.cc/media/icml-2020/Slides/6439.pdf"
paperurl: "https://arxiv.org/pdf/2008.12037"
bibtexurl: "https://scholar.googleusercontent.com/scholar.bib?q=info:CvS9qIIs2UYJ:scholar.google.com/&output=citation&scisdr=Cl8S5YiREO2b_WXh7ok:AFtJQiwAAAAAaabn9olqz5nS9_AtfFN0kKq7UEw&scisig=AFtJQiwAAAAAaabn9k47S5r-aEj4IZoUfykD4lM&scisf=4&ct=citation&cd=-1&hl=en"
citation: "E. Iakovleva, J. Verbeek and K. Alahari. &quot;Meta-Learning with Shared Amortized Variational Inference.&quot; In <i>ICML</i>&apos;20."
---

![SAMOVAR](../images/samovar.png)

We propose a novel amortized variational inference scheme for an empirical Bayes meta-learning model, where model parameters are treated as latent variables. We learn the prior distribution over model parameters conditioned on limited training data using a variational autoencoder approach. Our framework proposes sharing the same amortized inference network between the conditional prior and variational posterior distributions over the model parameters. While the posterior leverages both the labeled support and query data, the conditional prior is based only on the labeled support data. We show that in earlier work, relying on Monte-Carlo approximation, the conditional prior collapses to a Dirac delta function. In contrast, our variational approach prevents this collapse and preserves uncertainty over the model parameters. We evaluate our approach on the miniImageNet and FC100 datasets, and present results demonstrating its advantages over previous work.

