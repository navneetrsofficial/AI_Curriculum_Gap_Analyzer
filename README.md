## License & Copyright

![Copyright © 2026 Navneet Sharma - All Rights Reserved](./assets/license-banner.svg)

This project (**AI Curriculum Gap Analyzer**) and all original source code, designs, visual assets, and documentation contained in this repository are **proprietary** and protected under applicable copyright laws.

- **Copyright © 2026 Navneet Sharma. All Rights Reserved.**
- **Public Viewing Only:** This repository is publicly visible on GitHub solely for portfolio inspection, technical evaluation, and educational reference. Public visibility does **not** make this project open-source and does **not** grant permission to copy, modify, redistribute, republish, or commercially use any original materials without explicit written authorization from the copyright owner.
- **Full Terms:** See [`LICENSE.md`](./LICENSE.md) for the complete proprietary license, restrictions, and contact details.
- **Third-Party Components:** Third-party frameworks, libraries, and dependencies used in this repository remain the property of their respective owners and are governed by their respective licenses.

---

## Project Overview

# AI Curriculum Gap Analyzer
### Career-Aligned Skill Gap Analysis & Personalized Learning Roadmap using Explainable AI

**Live Application:** [https://ai-curriculum-frontend.onrender.com/](https://ai-curriculum-frontend.onrender.com/)

Academic curricula define course outcomes, units, and cognitive learning levels, but rarely map explicitly to practical industry skill expectations. **AI Curriculum Gap Analyzer** is a full-stack platform that bridges university syllabi and target career roles using explainable NLP and deterministic planning:

- **Dynamic Syllabus Ingestion:** Supports institutional curricula across programmes and semesters via structured CSV upload or custom builder, with provisional Bloom's Taxonomy depth classification.
- **Dual-Engine NLP Skill Mapping:** Maps course outcomes to canonical industry skills using a transparent lexical baseline (TF-IDF + Jaccard + alias matching) alongside dense semantic embeddings, with human-in-the-loop mapping review.
- **Empirical Evaluation Lab:** Benchmarks lexical and semantic models side-by-side over labelled test partitions on Precision, Recall, F1-Score, Top-k Accuracy, and Inference Latency.
- **Explainable Gap Analysis:** Separates **Curriculum Coverage** (scaled by Bloom's depth), **Self-Assessed Competence**, and **Industry Role Demand** to compute Role Alignment scores and prioritized skill gaps.
- **Deterministic Prerequisite Roadmap:** Uses a skill-prerequisite DAG and user study-time budgets (`weeks × hours/week`) to generate structured, non-hallucinated weekly learning roadmaps backed by verified resources.

**Core Stack:** React 19, TypeScript, Vite, Tailwind CSS, Recharts • Python, FastAPI, SQLAlchemy 2.0, Scikit-Learn, NumPy • PostgreSQL (Neon), Render
