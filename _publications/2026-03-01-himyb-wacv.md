---
title: "How I Met Your Bias: Investigating Bias Amplification in Diffusion Models"
collection: publications
category: conferences
permalink: /publication/2026-03-01-himyb-wacv
# excerpt: ""
date: 2026-03-01
venue: 'IEEE/CVF Winter Conference on Applications of Computer Vision'
slidesurl: "http://localhost:4000/files/SANE_video_presentation.pdf"
paperurl: "https://openaccess.thecvf.com/content/WACV2026/html/Roos_How_I_Met_Your_Bias_Investigating_Bias_Amplification_in_Diffusion_WACV_2026_paper.html"
bibtexurl: "https://scholar.googleusercontent.com/scholar.bib?q=info:-G9bmXMrYf8J:scholar.google.com/&output=citation&scisdr=Cl_AgJBCEO2b_WtCVkc:AFtJQiwAAAAAaahETke8AsZ-K79_kXGqbfqofDM&scisig=AFtJQiwAAAAAaahETtvfvg2reGMkNPO2wvo6Wg4&scisf=4&ct=citation&cd=-1&hl=en"
codeurl: "https://github.com/How-I-met-your-bias/how_i_met_your_bias"
citation: "N. Roos, E. Iakovleva, A. Gjergji, V. Pastore and E. Tartaglione. &quot;How I Met Your Bias: Investigating Bias Amplification in Diffusion Models.&quot; In <i>WACV</i>&apos;26."
---

![HIMYB](../images/himyb.png)

Diffusion-based generative models demonstrate state-of-the-art performance across various image synthesis tasks, yet their tendency to replicate and amplify dataset biases remains poorly understood. Although previous research has viewed bias amplification as an inherent characteristic of diffusion models, this work provides the first analysis of how sampling algorithms and their hyperparameters influence bias amplification. We empirically demonstrate that samplers for diffusion models - commonly optimized for sample quality and speed - have a significant and measurable effect on bias amplification. Through controlled studies with models trained on Biased MNIST, Multi-Color MNIST and BFFHQ, and with Stable Diffusion, we show that sampling hyperparameters can induce both bias reduction and amplification, even when the trained model is fixed. Source code is available at https://github.com/How-I-met-your-bias/how_i_met_your_bias.

