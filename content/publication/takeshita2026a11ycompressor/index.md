---
# Documentation: https://docs.hugoblox.com/managing-content/

title: "A11y-Compressor: A Framework for Enhancing the Efficiency of GUI Agent Observations through Visual Context Reconstruction and Redundancy Reduction"
authors: ["Michito Takeshita", "Takuro Kawada", "Takumi Ohashi", "Shunsuke Kitada", "Hitoshi Iyatomi"]
date: 2026-05-01T00:00:00+09:00
doi: "10.18653/v1/2026.acl-srw.50"

# Schedule page publish date (NOT publication's date).
publishDate: 2026-05-01T00:00:00+09:00

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["paper-conference"]

# Publication name and optional abbreviated publication name.
publication: "Proc. of the 64th Annual Meeting of the Association for Computational Linguistics: Student Research Workshop"
publication_short: "ACL2026 SRW"

abstract: "AI agents that interact with graphical user interfaces (GUIs) require effective observation representations for reliable grounding. The accessibility tree is a commonly used text-based format that encodes UI element attributes, but it suffers from redundancy and lacks structural information such as spatial relationships among elements. We propose A11y-Compressor, a framework that transforms linearized accessibility trees into compact and structured representations. Our implementation, Compressed-a11y, applies a lightweight and structured transformation pipeline with modal detection, redundancy reduction, and semantic structuring. Experiments on the OSWorld benchmark show that Compressed-a11y reduces input tokens to 22% of the original while improving task success rates by 5.1 percentage points on average."

# Summary. An optional shortened abstract.
summary: "Proc. ACL SRW 2026 (**Acceptance rate = 32.41%**)"

tags:
- "Posters"
- "International Publication"
- "Refereed"
- "Natural Language Processing"
- ACL
- ACL2026
- "AI Agent"
- "Computer Use"
- "GUI Agent"
- "Accessibility Tree"
categories:
- "Natural Language Processing"
- "Vision & Language"
- "AI Agent"
featured: false

# Custom links (optional).
#   Uncomment and edit lines below to show custom links.
links:
- name: Preprint
  url: https://arxiv.org/abs/2605.00551
  icon_pack: ai
  icon: arxiv

url_pdf: https://aclanthology.org/2026.acl-srw.50.pdf
url_code:
url_dataset:
url_poster: publication/takeshita2026a11ycompressor/poster.pdf
url_project: https://iyatomilab.github.io/a11y-compressor/
url_slides:
url_source:
url_video:

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: true

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---

{{< blogcard url="https://arxiv.org/abs/2605.00551" >}}
