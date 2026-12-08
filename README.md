# Reinforcement-Learning-Labs

[![CI & Observability](https://img.shields.io/badge/CI%2FCD-Passing-success?logo=githubactions&logoColor=white)](https://github.com/Bosaj/Reinforcement-Learning-Labs/actions)
[![SLSA Attestation](https://img.shields.io/badge/SLSA%20Level%203-Attested-blue?logo=githubactions&logoColor=white)](https://github.com/Bosaj/Reinforcement-Learning-Labs/attestations)
[![GHCR Container](https://img.shields.io/badge/GHCR-ghcr.io%2Fbosaj%2Freinforcement-learning-labs-brightgreen?logo=docker&logoColor=white)](https://github.com/Bosaj?tab=packages)
[![Project Roadmap](https://img.shields.io/badge/Project%20Roadmap-%2324-8A2BE2?logo=github&logoColor=white)](https://github.com/users/Bosaj/projects/24)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)


[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/Bosaj/Reinforcement-Learning-Labs) [![GitHub release](https://img.shields.io/github/v/release/Bosaj/Reinforcement-Learning-Labs?color=blue&label=release)](https://github.com/Bosaj/Reinforcement-Learning-Labs/releases) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)

**Live showcase:** <https://bosaj.github.io/Reinforcement-Learning-Labs/> (README and notebooks rendered on GitHub Pages)

<p align="center">
  <img src="assets/social_preview.png" alt="Reinforcement-Learning-Labs Banner" width="100%">
</p>

![CI Pipeline](https://github.com/Bosaj/Reinforcement-Learning-Labs/actions/workflows/ci_qa_monitoring.yml/badge.svg)
[![GitHub Wiki](https://img.shields.io/badge/Documentation-GitHub%20Wiki-blue.svg)](https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki)
[![Quality Gate](https://img.shields.io/badge/Quality%20Gate-Passed-brightgreen.svg)](docs/MONITORING_AND_QA.md)

---

Labs and homework from the **Machine Learning 2 — Reinforcement Learning** course at ENIAD Berkane: tabular Q-learning, SARSA, and PPO applied to classic Gymnasium environments.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange.svg)](https://jupyter.org/)

## Overview

This repository collects the practical work (`TP1`–`TP4`) and homework exercises produced for the Reinforcement Learning module of the Machine Learning 2 course (Prof. Mohamed Khalifa Boutahir), each notebook implementing and evaluating a specific RL algorithm on a Gymnasium environment, with recorded video demonstrations and result plots.

## Contents

| Lab | Environment | Algorithm | Notebook |
| --- | --- | --- | --- |
| HomeWork | Custom grid world (treasure/trap) | Random policy + tabular Q-learning (with terminal animation) | [`HomeWork/HomeWork.py`](HomeWork/HomeWork.py), [`HomeWork/HomeWorkAnimation.py`](HomeWork/HomeWorkAnimation.py) |
| TP1 | `CartPole-v1` | Introduction to RL / Q-table basics | [`TP1/TP1.ipynb`](TP1/TP1.ipynb) |
| TP2 | `FrozenLake-v1` | Q-learning | [`TP2/TP2.ipynb`](TP2/TP2.ipynb) |
| TP3 | Custom traffic-light simulation | Q-learning vs. SARSA comparison | [`TP3/TP3.ipynb`](TP3/TP3.ipynb), [`TP3/traffic_env.py`](TP3/traffic_env.py) |
| TP4 | `Taxi-v3` | PPO (Proximal Policy Optimization) | [`TP4/TP4.ipynb`](TP4/TP4.ipynb) |

Each `TPx` folder also includes a demo video (`.mp4`) and result screenshot (`.png`) of the trained agent.

## Tech Stack

- **Python 3.10+**
- [Gymnasium](https://gymnasium.farama.org/) — RL environments (`CartPole-v1`, `FrozenLake-v1`, `Taxi-v3`)
- **NumPy** — Q-table storage and numerical operations
- **Matplotlib** — training curves and result plots
- **pandas** — data handling in TP3
- Jupyter Notebook

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Bosaj/Reinforcement-Learning-Labs.git
cd Reinforcement-Learning-Labs

# 2. Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
pip install jupyter

# 4. Launch Jupyter and open any TPx/TPx.ipynb notebook
jupyter notebook
```

The `HomeWork` scripts are plain Python and can be run directly, e.g. `python HomeWork/HomeWork.py`.

## Testing / CI

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push/PR to `main`:

- Installs dependencies from `requirements.txt`
- Validates that every `.ipynb` file is structurally well-formed (via `nbformat`)
- Lints the `.py` scripts with `flake8` (non-blocking, style feedback only)

This does not execute full agent training (no GPU / long-running training in CI) — it guards against broken notebooks and import errors.

## Project Structure

```
Reinforcement-Learning-Labs/
├── HomeWork/           # Introductory grid-world exercises
├── TP1/                # CartPole-v1
├── TP2/                # FrozenLake-v1
├── TP3/                # Q-learning vs SARSA (traffic simulation)
├── TP4/                # Taxi-v3 (PPO)
├── requirements.txt
└── .github/workflows/ci.yml
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Distributed under the MIT License — see [LICENSE.txt](LICENSE.txt).

## Author

**Oussama EL HADJI** — [github.com/Bosaj](https://github.com/Bosaj)
Final-year student, École Nationale de l'Intelligence Artificielle et du Digital (ENIAD), Berkane.


## 📊 Monitoring, Controlling, Evaluation & QA

This project includes a standardized 4-Pillar Observability and QA framework:
- **Logs & Prometheus/Grafana Monitoring**: Configured in `monitoring/` with Prometheus scraper configs and Grafana dashboards.
- **Health Controlling & Evaluation**: Liveness/readiness controllers in `monitoring/health.py` and evaluation harness in `scripts/eval_harness.py`.
- **QA & Testing**: Automated Pytest/Vitest integration and CI workflows via `.github/workflows/ci_qa_monitoring.yml`.

For complete instructions, architecture details, and commands, see [docs/MONITORING_AND_QA.md](docs/MONITORING_AND_QA.md).

---

## 📚 Documentation & GitHub Wiki
- 📖 **Official Project Wiki**: [https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki](https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki)
- 🔍 **Architecture & Design**: [https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki/Architecture-and-Design](https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki/Architecture-and-Design)
- 🚀 **Getting Started Guide**: [https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki/Getting-Started](https://github.com/Bosaj/Reinforcement-Learning-Labs/wiki/Getting-Started)
- 📊 **Monitoring & Observability**: [docs/MONITORING_AND_QA.md](docs/MONITORING_AND_QA.md)
