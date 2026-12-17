# Sami Jaitapkar · Mechanical engineering

[Portfolio](https://mosami10.github.io/) · [Interactive preview](https://mosami10.github.io/v2/) · [CV](cv/Sami-Jaitapkar-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/sami-jaitapkar-5805012b0/)

![Conjugate heat transfer result for the ventilated brake disc](images/opt/nf1-a.jpg)

## Nine case studies

| Project | Engineering question |
| --- | --- |
| [Formula 1 brake cooling](https://github.com/mosami10/f1-website) | Can better airflow distribution lower disc temperature with less air? |
| SPIDR jet drone chassis | Where can material be removed while maintaining strength? |
| Automotive HVAC duct | How can a branched duct balance outlet flow and limit pressure loss? |
| Hybrid drone redesign | How can the leg mechanism be simpler to manufacture and assemble? |
| CFRP leaf spring | How does a composite spring compare with steel in simulation and testing? |
| Wind turbine blade fatigue | How does cyclic loading affect fatigue life? |
| Control modelling | How does a simulated system respond to a changing input? |
| Mechatronic strawberry cutter | How can a mechanism and its controls work together reliably? |
| Steam pipe integrity | How can a team assess the structural integrity of a pipe? |

## Explore or run locally

The main site starts at [index.html](index.html). The [v2 preview](v2/index.html) adds an interactive brake rig and a figure viewer. To compare both, run `python3 -m http.server 8080 --bind 127.0.0.1` in the repository root and open [the main site](http://localhost:8080/) or [the preview](http://localhost:8080/v2/).

The preview's JavaScript source and [build instructions](v2-src/README.md) live in `v2-src/`. Edit the HTML, CSS and models directly in `v2/`. The two versions use separate entry points.
