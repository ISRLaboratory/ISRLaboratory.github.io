---
layout: paper
paper: true
title: "Adaptive Dense Mapping for Agile Aerial Inspection"
subtitle: "Realtime uncertainty-aware reconstruction in cluttered industrial spaces"
year: 2026
venue: "IEEE International Conference on Robotics and Automation (ICRA)"
authors:
  - "Nina Orlov"
  - "Mateo Fischer"
  - "Isha Raman"
  - "Sergey Volkov"
affiliations:
  - "ISR Laboratory"
  - "Institute for Autonomous Systems"
teaser: teaser.png
summary: "A realtime dense mapping system that improves reconstruction quality during high-speed micro-UAV inspection missions."
abstract: >
  We present a dense visual reconstruction pipeline designed for agile aerial
  inspection in confined industrial environments. The method combines a
  confidence-aware feature tracker, incremental geometry fusion, and trajectory
  refinement to maintain stable map quality during aggressive motion. Across
  multiple inspection sequences, the approach reduces geometric drift and
  improves surface completion while preserving realtime performance onboard.
pdf: "https://example.com/isr-adaptive-dense-mapping.pdf"
arxiv: "https://arxiv.org/abs/2601.01234"
code: "https://github.com/isr-lab/adaptive-dense-mapping"
project_page: ""
poster: "https://example.com/isr-adaptive-dense-mapping-poster.pdf"
slides: "https://example.com/isr-adaptive-dense-mapping-slides.pdf"
video_links:
  - title: "Overview Video"
    url: "https://www.youtube.com/watch?v=aqw9example"
  - title: "Field Trial Demonstration"
    url: "https://drive.google.com/file/d/example/view"
show_highlights: true
show_method: true
show_results: true
show_gallery: true
show_bibtex: true
bibtex: |
  @inproceedings{orlov2026adaptive,
    title={Adaptive Dense Mapping for Agile Aerial Inspection},
    author={Orlov, Nina and Fischer, Mateo and Raman, Isha and Volkov, Sergey},
    booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
    year={2026}
  }
permalink: /2026/example-paper/
---

## Highlights

- Robust uncertainty gating prevents transient texture loss from corrupting the map.
- A fused geometry cache enables consistent surface completion under aggressive turns.
- Lightweight pose refinement improves alignment without sacrificing realtime operation.

## Method

Our pipeline tracks sparse keypoints and predicts confidence scores before fusing observations into a local signed-distance volume. A map-consistency optimizer runs in the background to update recently visited regions and suppress drift accumulation.

![Method diagram](method.png)

## Results

On ISR aerial inspection sequences, the method reduced median surface error by 24% compared with a baseline RGB-D fusion pipeline while maintaining an average processing latency below 40 ms per frame.

## Gallery

Representative reconstructions include overhead pipe racks, narrow utility corridors, and pump-room interiors with repeated metal textures.

## BibTeX

The canonical citation is rendered below from the front matter `bibtex` field.
