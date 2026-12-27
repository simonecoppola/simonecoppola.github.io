---
  layout: profile
  title: "Research"
  permalink: /research/
  author_profile: true
  redirect_from:
    - /resume
---

{% include base_path %}

## High-throughput imaging for bacterial gene function
In the Holden Lab, I develop high-throughput microscopy and image analysis tools to study bacterial gene function. I compare cell size and shape across strains to see how reducing the expression of different genes affects bacterial growth. I’m particularly interested in using these tools to study cell division and cell wall remodelling.

### Relevant papers

- [micromorph: a Python toolkit for measurement of microbial morphology](https://doi.org/10.64898/2025.12.05.692496)

## Single-molecule microscopy
Single-molecule Localization Microscopy (SMLM) refers to a series of techniques which allow us to go beyond the diffraction limit, and reach resolutions of up to 20 nm. Through these techniques, it is possible to study in detail biological structures, as well as the dynamics of molecules of interest through single-particle tracking (SPT). Much of my work in the field revolves around the development of microscopes capable of performing such measurements on large scales, with the aim of understanding how single-molecule motion correlates with biological phenomena. To this end I led the development of a large field-of-view 3D SMLM system in the [Oxford Molecular Motors](https://www.physics.ox.ac.uk/research/group/oxford-molecular-motors) group, as well as a series of image processing and data analysis tools aimed at allowing us to combine information received from multiple cameras to gain a deeper understanding of the motility machinery powering the soil-bacterium *Flavobacterium johnsoniae*.

### Relevant papers

- [Open filament tracks drive Bacteroidota gliding motility](https://doi.org/10.64898/2026.11.02.763665)

## Microbial motility
The world surrounding us is rich in swimming biological microorganisms. From the algae in the sea to the bacteria in the ponds and our body, going through the spermatozoa which allow fertilisation and life, microswimmers play a key role in many aspects of our life.
A marvel of biological evolution for microorganisms has been the development of microbial motility. In fact, the majority of microorganisms share the ability to be able to swim thanks to whip-like appendages known as flagella (or cilia).
Similarly to all other living organisms, microbes have developed ways to sense whether an environment is favourable for them and respond accordingly. For example, bacteria can sense a nutrient gradient if they are in one, and bias their motion to swim toward a food source or away from any toxic environment. The same principle is believed to be one of the main guidance mechanisms which lead the sperm to the egg and allow fertilisation, both in mammalians and not.
Chemical gradients are not the only changes in the environment to which microorganisms can respond. It has been shown that algae can respond to illumination gradients (phototaxis), and both sperm and bacteria can respond to flow gradients (rheotaxis). Similarly, it is possible to observe responses from topographical gradients (topotaxis) and temperature gradients (thermotaxis).
My PhD research focused on understanding how microorganisms respond to these different types of gradients, and how we could take advantage of these responses for bioengineering purposes through microfluidics.

In the Berry Lab, I also studied how bacteria glide over surfaces, a form of motility that does not rely on flagella.

### Relevant papers

- [Open filament tracks drive Bacteroidota gliding motility](https://doi.org/10.64898/2026.11.02.763665)
- [Curved ratchets improve bacteria rectification in microfluidic devices](https://doi.org/10.1103/PhysRevE.104.014602)
- [Green algae scatter off sharp viscosity gradients](https://doi.org/10.1038/s41598-020-79887-7)

## Open-source tools
Much of my work involves writing software to make sense of microscopy images and experimental data. I share these tools so that others can use them in their own research.

[micromorph](https://pypi.org/project/micromorph/) is a Python toolkit I developed with Séamus Holden to measure the size and shape of microbial cells in microscopy images.

After [Kim et al. (2026)](https://doi.org/10.1073/pnas.2619440123) published their chemical-genomics screen, I built the [Phenotypic Landscape Explorer]({{ base_path }}/bsub-screen-explorer.html) to browse their data (Dataset S4). You can look up a gene and see how reducing its activity affects the growth of *Bacillus subtilis* under different conditions.

### Relevant papers

- [micromorph: a Python toolkit for measurement of microbial morphology](https://doi.org/10.64898/2025.12.05.692496)
