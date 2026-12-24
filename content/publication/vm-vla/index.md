---
title: "VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning"
authors:
  - "Hoonhee Cho*"
  - "Jae-Young Kang*"
  - "Youngho Kim*"
  - "Taeyeop Lee"
  - "Minjun Kang"
  - "Kuk-Jin Yoon"
author_notes:
  - "Equal contribution"
  - "Equal contribution"
  - "Equal contribution"
  - ""
  - ""
  - "Advisor"
publication: "AAAI Conference on Artificial Intelligence (AAAI) 2027, Oral"
publication_types: ["1"]
date: 2026-12-07
url_pdf: "https://arxiv.org/abs/2612.10381"
url_code: "https://github.com/mickeykang16/VM-VLA"
url_project: "https://vmvla.github.io/"

summary: "A monocular vision-language-action framework that learns from multi-view information during training to stay robust to camera viewpoint changes with a single image at inference."
tags: ["Vision-Language-Action", "Robot Manipulation", "Viewpoint Robustness"]
featured: true
reading_time: false
profile: false
show_date: false
---
VM-VLA makes monocular vision-language-action policies robust to camera viewpoint changes. Multi-view information is used only during training, through novel-view augmentation, cross-view reconstruction, and pose-aware action conditioning, so the policy still needs just a single RGB image at inference.
