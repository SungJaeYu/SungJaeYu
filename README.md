# Hi, I’m Sungjae Yu

**Avionics & Embedded Software Engineer**  
C/C++ · RTOS · Real-Time Systems · Hardware/Software Integration

[Portfolio & Engineering Blog](https://sungjae-blog.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/sungjae-yu-582b95203/)

I develop and test aircraft software in the Republic of Korea Air Force. I work across the integration cycle, from writing C on VxWorks to investigating how software behaves on target hardware.

## Selected Projects

### [Radar Tracking Bench](https://github.com/SungJaeYu/radar-tracking-bench)

I wrote the STM32/Zephyr firmware and designed a hardware-in-the-loop bench that replays synthetic radar measurements. Optimizing fixed-size matrix operations cut mean CV-EKF prediction and correction time from **701 to 370 µs**. UART responses matched byte for byte across 755 replayed inputs.

[Architecture](https://github.com/SungJaeYu/radar-tracking-bench/blob/main/EXPLAINER.en.md) · [Board results](https://github.com/SungJaeYu/radar-tracking-bench#board-results) · [Scope](https://github.com/SungJaeYu/radar-tracking-bench/blob/main/docs/roadmap.md)

### [QNX ShadowDeploy](https://github.com/SungJaeYu/qnx-shadow-deploy)

I kept two versions of an estimator running on the same inputs so the original could supply an output if the update failed. In a Raspberry Pi 4B test, the candidate disconnected at sample 41. The receiver got the original version’s result **0.196 ms after sample acquisition**. [Replay the test](https://sungjaeyu.github.io/qnx-shadow-deploy/)

### [Linfa · e-means](https://github.com/rust-ml/linfa/pull/493)

I submitted a Rust implementation of e-means that returns Linfa’s existing KMeans model. Callers can try a different training algorithm while keeping their prediction code.

### [Wingman Review](https://wingman-review.vercel.app/)

I designed a flight debriefing workflow that separates rule-based scoring, AI explanations and instructor approval. The prototype uses synthetic flight records and training material. Our team received an Encouragement Award at the 2026 ROKAF Hackathon.

### Flight simulation and estimation benchmarks

I tested where language models succeed and where they fall short on sequential tasks. Each study reports its own baselines, timing assumptions and limits.

- [Flight control](https://github.com/SungJaeYu/astra-flight-control-bench) compares takeoff and landing with a PID autopilot.
- [State estimation](https://github.com/SungJaeYu/state-estimation-bench) compares 17 estimators one radar scan at a time.
- [Flight dynamics inference](https://github.com/SungJaeYu/flight-dynamics-inference-bench) tests which aircraft properties can be inferred from a trajectory.

## Professional Background

**Republic of Korea Air Force · June 2020–Present**

- **Aircraft software development:** training-mode logic, cockpit display functions, defect fixes, and unit-level verification in C on VxWorks.
- **Engineering tools:** C++/MFC PC test tools and Python utilities for data checks and repetitive engineering tasks.
- **Integration and evaluation:** avionics interfaces, defect investigation, resource-usage analysis, and operational evaluation with pilots and maintenance personnel.
- **Technical training:** internal courses in Python, AI, C++, and software engineering.

More detailed experience and project write-ups are available on my [portfolio](https://sungjae-blog.vercel.app/).

## Technologies

| Area | Experience |
|---|---|
| Languages & tools | C, C++, Rust, Python, MFC |
| Embedded systems | VxWorks, Zephyr, QNX, STM32, UART |
| Avionics & integration | MIL-STD-1553, hardware/software interfaces, resource analysis |
| AI projects | LlamaIndex, Korean BM25/RAG, image instance segmentation, reinforcement learning experiments |

I’m extending this foundation toward AI deployment on physical systems, with a focus on latency, resource constraints, and reliable execution.

## Engineering Tools

[Korean BM25 Retriever](https://github.com/SungJaeYu/llamaindex_korbm25) — I built the Okt-based retrieval component for our 2024 ROKAF Hackathon RAG project. The team received an Encouragement Award in AI Programming.

[do-178c-skill](https://github.com/SungJaeYu/do-178c-skill) — An agent skill for drafting and reviewing requirements, traceability, and verification artifacts. This is a workflow tool, not evidence of certification experience.
