# TwoWorlds trajectories

Browsable example investigations from the agents evaluated in the TwoWorlds paper.

**Site:** https://sage-ai-group.github.io/TwoWorlds-trajectories/

## Purpose

TwoWorlds is a benchmark for AI agents doing scientific investigation under
simulator mismatch. In every scenario the agent holds a free, editable,
low-fidelity simulator and reaches a hidden high-fidelity reference world only
through priced, noisy measurements.

This repository hosts the pages that let a reader follow what an agent did in a
scenario: [its steps, the measurements it bought, what it submitted, and the
hidden truth].

> These pages reveal the hidden truth of each scenario. They are for analysis
> and must not be given to agents being evaluated without permission.

## What is here

| Task | The agent's question |
|---|---|
| Discovery | Is an ore body buried under the survey line, and where? |
| Diagnosis | What is wrong with this transistor: which defects, where and how large? |
| Calibration | Is the thermal model wrong, is a sensor wrong, both, or neither? |
| Monitoring | Is this battery cell aging abnormally, by which mechanism, since when? |

| Agent | Model |
|---|---|
| GPT Sol | gpt-6.1-sol |
| Claude Opus | Opus 5.5 |
| GLM | GLM-5.3 |
| DeepSeek | DeepSeek-V4.1-Flash |

Pages are organised by task: `Calibration/`, `Diagnosis/`, `Discovery/` and
`Monitoring/`. Start from the site's home page to browse them.

## Links

- Site: https://sage-ai-group.github.io/TwoWorlds-trajectories/
- Benchmark code: https://github.com/sage-ai-group/TwoWorlds

## Contact

- **Lead Researcher:** Vikrant Bhati (vikrant@vt.edu, bhati.vikrant@outlook.com)
- **Lead Advisor:** Dr. Ming Jin (jinming@vt.edu)
- **Collaborator:** Kevin Talty (ktalty@vt.edu)

## License

AGPL-3.0; see [LICENSE](LICENSE).
