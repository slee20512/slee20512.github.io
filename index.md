---
layout: about
permalink: /
profile:
  align: right
  image: profile_photo.jpg
published: true
---

{% capture md %}
Hi, I’m **Seojin Lee**, a Ph.D. student in the **Department of Psychology at Stanford University**, jointly advised by [Prof. Dan Yamins](https://stanford.edu/~yamins/) and [Prof. Kalanit Grill-Spector](https://psychology.stanford.edu/people/kalanit-grill-spector).

I’m interested in the **developmental origins of visual representations**, which tries to answer questions about what a system needs to acquire the organization and abilities of human vision. I build artificial neural networks that learn under biological constraints, such as cortical topography, to test which components are sufficient.

Currently, I study the organizing principles of the developing visual system, focusing on how the brain begins to structure itself even before visual experience. I model retinal waves as a potential driving force for optimizing neural wiring and feature learning. To do this, I use [topographic deep artificial neural networks (TDANNs)](https://github.com/neuroailab/TDANN) that simulate cortical organization across layers, aiming to understand how early retinal activity may support both efficient wiring and useful visual representations. 

Before Stanford, I earned my B.S. in Computer Science and B.A. in Cognitive Science from Johns Hopkins University, and worked as a research assistant in [Dr. Elias Issa](https://zuckermaninstitute.columbia.edu/elias-b-issa-phd)’s lab at Columbia University’s Zuckerman Institute. There, I investigated how geometry-based processing emerges in human vision. We showed that standard face recognition models exhibit strong texture bias and limited sensitivity to facial geometry, reducing their ability to generalize to new faces. We found that training with emotion-driven, within-identity variation can improve generalization. This work is now published in [Nature Machine Intelligence](https://doi.org/10.1038/s42256-026-01363-0).

I’ve also had the privilege of working with [Dr. Solange Brown](https://neuroscience.jhu.edu/research/faculty/11) (Johns Hopkins School of Medicine) and [Dr. Taylor T. Johnson](https://www.taylortjohnson.com/) (Vanderbilt University, EECS), whose mentorship deeply shaped my interdisciplinary approach to studying vision and computation.

## News

- **Dec 2026:** Our paper on face geometry is out in [Nature Machine Intelligence](https://doi.org/10.1038/s42256-026-01363-0), with a [story from Columbia’s Zuckerman Institute](https://zuckermaninstitute.columbia.edu/how-emotions-can-help-ai-learn-recognize-3-d-shapes-faces).
- **2026:** Presented a [poster at CCN](https://openreview.net/pdf?id=dmrIkpHNDz) on how the visual system gets organized before visual experience.
- **2026:** Joined Stanford’s Mind, Brain, Computation and Technology (MBCT) student program.

[**→ Learn more about my research**](/research/)  
[**→ Why vision? Why research?**](/curiosity/)  
[**→ View my CV**](/assets/files/Seojin_Lee_Resume.pdf){:target="_blank"}
{% endcapture %}
{{ md | markdownify }}