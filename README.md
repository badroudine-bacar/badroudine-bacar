# Badroudine Bacar

**AI & Machine Learning Engineering Student (MSc / Bac+5)**  
EILCO Calais (ING3) • Former CPGE TSI • TOEIC 905/990 (C1 Advanced)  
Location: France (Open to Switzerland, Luxembourg, Belgium, Remote)

[3D Portfolio](https://portfolio-mauve-mu-9tkdwyzqpa.vercel.app) • [LinkedIn](https://www.linkedin.com/in/badroudine-bacar/) • [Email](mailto:badroudinebacar@gmail.com) • [ResumeSquad Live](https://resume-squad.vercel.app) • [Guess-What Live](https://guess-what-etj1.vercel.app)

---

## Profile Summary

- **Education:** Final-year Computer Science & AI Engineering student at **EILCO**, following two years of intensive **CPGE TSI** (Mathematics, Physics, Engineering Sciences) at Lycée Antonin Artaud (Marseille).
- **Core Focus:** Multimodal Deep Learning (Audio/Video), Multi-Agent LLM architectures, MLOps (MLflow, DVC, Evidently AI, ONNX Runtime, Docker), NLP embeddings, and production FastAPI services.
- **Availability:** Seeking a 6-month End-of-Studies Internship (PFE) starting **March 2027** as an **AI / Machine Learning Engineer**, **MLOps Engineer**, or **Data Scientist**.

---

## Technical Competencies

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Deep Learning & Computer Vision** | PyTorch, ONNX Runtime (FP32/INT8), WavLM, ResNet, MediaPipe, OpenCV, Grad-CAM (XAI), Scikit-Learn |
| **Generative AI & Multi-Agent Systems** | Multi-Agent Orchestration, Gemini API, RAG, Constrained Decoding (Pydantic v2), Word2Vec (Gensim) |
| **MLOps & Backend Systems** | FastAPI, Python 3.12, MLflow, DVC, Evidently AI, Docker, Docker Compose, GitHub Actions (CI/CD), Pytest |
| **Data & Cloud Infrastructure** | PostgreSQL, Supabase, Firebase Firestore, Cloud Functions, Vercel, Railway |
| **Frontend & 3D / Mobile** | Next.js 15, React 19, TypeScript, Three.js / React Three Fiber, Tailwind CSS, Flutter, Dart |

---

## Featured Projects

### [PhaseGuard](https://github.com/badroudine-bacar/PhaseGuard)
**Multimodal Audio + Video deepfake forensics system under social-media compression stress.**
- Cross-attention fusion of frozen `WavLM-base+` (audio) and `ResNet-18 + BiGRU` (lip ROI) trained with strict speaker-disjoint splits (zero data leakage) on LAV-DF.
- Achieved **6.37% EER / 0.9842 AUC** (clean) and **0.9850 AUC** under H.264 CRF 32 + AAC 64 kbps compression; ONNX INT8 quantization reduced CPU P95 latency by **75%** and model size by **60%**.
- Includes Grad-CAM / Mel-spectrogram XAI overlays, MLflow experiment tracking, Dockerized FastAPI (REST + WebSocket), and a React/Vite dashboard.
- *Stack:* Python, PyTorch, WavLM, ONNX Runtime, MLflow, FastAPI, Docker, React.

### [ResumeSquad AI](https://github.com/badroudine-bacar/ResumeSquad) — [Live App](https://resume-squad.vercel.app)
**Asynchronous multi-agent career copilot for ATS analysis and hallucination-free resume tailoring.**
- Coordinates 4 specialized agents (`JobParser`, `Strategist`, `Tailor`, `Critic`) with an automated *LLM-as-a-Judge* feedback loop and Pydantic v2 constrained decoding.
- Compiles tailored LaTeX/PDF application packages with integrated Supabase CRM tracking and GitHub Actions CI.
- *Stack:* Python 3.12, FastAPI, Gemini 2.5 Flash, Pydantic v2, Next.js 15, Supabase, Docker, LaTeX.

### [MLOps Churn Project](https://github.com/badroudine-bacar/mlops-churn-project)
**End-to-end containerized MLOps pipeline for customer churn prediction.**
- Reproducible data/model versioning with DVC, experiment tracking with MLflow, data drift monitoring with Evidently AI, FastAPI serving, Docker, Pytest, and GitHub Actions CI.
- *Stack:* Python 3.12, Scikit-Learn, DVC, MLflow, Evidently AI, FastAPI, Docker, Pytest.

### [VectorWord / Guess-What](https://github.com/badroudine-bacar/Guess-What) — [Live App](https://guess-what-etj1.vercel.app)
**Interactive semantic vector space search application powered by multilingual word embeddings.**
- High-throughput FastAPI microservice serving real-time cosine similarity computations over Word2Vec embeddings, paired with a Next.js 15 frontend and Supabase PostgreSQL.
- *Stack:* Python, FastAPI, Gensim, NumPy, Docker, Next.js 15, TypeScript, Supabase.

### [MonsterAndAlgorithms](https://github.com/badroudine-bacar/MonsterAndAlgorithms)
**Bio-inspired & evolutionary AI ecosystem paired with a Python RAG & Few-Shot auto-coder pipeline.**
- Combines Swarm Intelligence / Ant Colony simulations (Java 21, Flecs ECS) with automated Python code generation via Retrieval-Augmented Generation and CI test suites.
- *Stack:* Python, Java 21, RAG, Few-Shot Prompting, Gradle, Automated Testing.

---

## GitHub Statistics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=badroudine-bacar&show_icons=true&theme=default&hide_border=true&count_private=true" alt="GitHub Stats" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=badroudine-bacar&layout=compact&theme=default&hide_border=true" alt="Top Languages" height="150" />
</div>

---

## Contact

- 3D Portfolio: [portfolio-mauve-mu-9tkdwyzqpa.vercel.app](https://portfolio-mauve-mu-9tkdwyzqpa.vercel.app)
- LinkedIn: [linkedin.com/in/badroudine-bacar](https://www.linkedin.com/in/badroudine-bacar/)
- GitHub: [github.com/badroudine-bacar](https://github.com/badroudine-bacar)
- Email: [badroudinebacar@gmail.com](mailto:badroudinebacar@gmail.com)
