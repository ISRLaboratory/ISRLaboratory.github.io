---
layout: paper
paper: true
title: "HumanoidVLM"
subtitle: "Vision–Language–Guided Impedance Control for Contact-Rich Humanoid Manipulation."
year: 2026
venue: "ACM/IEEE International Conference on Human-Robot Interaction (HRI)"
authors:
  - "Yara Mahmoud"
  - "Yasheerah Yaqoot"
  - "Miguel Altamirano Cabrera"
  - "Dzmitry Tsetserukou"
affiliations:
  - "Skolkovo Institute of Science and Technology"
pdf: ""
arxiv: "https://arxiv.org/abs/2601.14874"
code: ""
video_url: ""
video_embed: "https://www.youtube.com/embed/t--pn51P6qg?si=spflVRYmgMMQ7y8r"
video_caption: "HumanoidVLM contact-rich manipulation demonstration."
summary: >
  HumanoidVLM integrates vision-language understanding with impedance control
  retrieval to help a humanoid execute contact-rich manipulation from egocentric
  RGB observations. The system uses a vision-language model to infer semantic
  task intent from first-person camera images, then retrieves Cartesian
  impedance and gripper parameters from a FAISS-based memory for execution on a
  Unitree G1 humanoid. Across 14 visual scenarios, the approach reports 93%
  retrieval accuracy and stable interaction behavior, with typical z-axis
  tracking errors in the 1-3.5 cm range.
highlights:
  - "VLM-based semantic task inference from egocentric RGB input."
  - "FAISS-based retrieval of Cartesian impedance and gripper parameters."
  - "Validated on a Unitree G1 across 14 visual scenarios."
  - "Reported retrieval accuracy of 93% with typical z-axis errors of 1-3.5 cm."
method_title: "Method"
method_text: >
  HumanoidVLM predicts task semantics from the robot's egocentric camera stream,
  maps the inferred intent to a retrieval index, and fetches impedance-control
  and gripper settings from a FAISS memory. The retrieved parameters are used to
  execute contact-aware whole-body manipulation policies on the humanoid.
method_image: method.png
method_caption: "HumanoidVLM pipeline: semantic inference, FAISS retrieval, and impedance-guided execution."
bibtex: |
  @inproceedings{mahmoud2026humanoidvlm,
    author={Mahmoud, Yara and Yaqoot, Yasheerah and Altamirano Cabrera, Miguel and Tsetserukou, Dzmitry},
    title={HumanoidVLM: Vision--Language--Guided Impedance Control for Contact-Rich Humanoid Manipulation},
    booktitle={Proceedings of the ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
    address={Edinburgh, Scotland, UK},
    month={mar},
    pages={918--922},
    note={March 16--19, 2026. Core A*, Scopus and WoS, H(SJR)=82},
    year={2026}
  }
permalink: /2026/example-paper/
---
