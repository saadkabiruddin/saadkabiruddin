# Hi, I'm Saad Kabir Uddin 👋

**Software Engineer | Embedded and Cyber-Physical Systems Security | Network and Protocol Security**

I’m a software engineer at The Dhaka Mercantile Co-operative Bank Ltd., where I build and support enterprise financial systems. My work includes backend services, secure access controls, data reconciliation, case management, and integrations.

Outside work, I build small, measurable security experiments: attacks and defenses for control loops, embedded devices, network protocols, and LLM agents.

## Research Interests

Embedded and Cyber-Physical Systems Security · Network and Protocol Security · Software and AI Security

## Selected Projects

### [ResiliLoop](https://github.com/saadkabiruddin/resililoop): Dual-Layer Detection and Mitigation of Sensor Spoofing in Networked Controllers

Built an MQTT attack proxy that injects bias, ramp, and forged messages into a simulated control loop, alongside a C# temperature-control simulation and local MQTT broker. Preprint: [arXiv:2612.00413](https://arxiv.org/abs/2612.00413).

- Implemented portable C defenses using HMAC authentication, replay protection, a model observer, and CUSUM.
- Evaluated four defense configurations across seven scenarios.
- Combined defenses detected bias, ramp, and forgery within 0.2 seconds in preliminary host-based trials.
- Replay was detected but not mitigated: the temperature still deviated about 9 °C during an ambient drop.

### [Replay Lock](https://github.com/saadkabiruddin/replay-lock): Replay Protection as a Protocol-State Problem Across Restarts

Compared unprotected, RAM-counter, and persistent-counter receivers under replay, modification, and restart scenarios. A RAM-held replay counter resets on restart, so previously captured messages are accepted again.

- Only persistent counters rejected replay after restart in all 20 host trials.
- Python and ESP32 firmware agreed on all 49 test inputs.
- Hardware validation is pending.

### [NASReplayLab](https://github.com/saadkabiruddin/NASReplayLab): Downlink NAS Replay Protection in the srsRAN 4G UE

Built a software-only LTE testbed with srsRAN 4G and ZeroMQ to study how a UE handles duplicate NAS messages. Preprint: [arXiv:2612.05449](https://arxiv.org/abs/2612.05449).

- Extracted and visualized the normal LTE attach sequence from S1AP captures with Python and TShark.
- A duplicated integrity-protected EMM Information message passed integrity verification twice and its handler ran twice.
- The same message replayed into a new session failed integrity verification and was dropped.
- Observations apply to the tested srsRAN build and configuration.

### [ESP32 FreeRTOS Priority Inversion Experiment](https://github.com/saadkabiruddin/esp32-freertos-realtime)

Built a C and ESP-IDF experiment in Wokwi to study priority inversion under task interference.

- Mutex priority inheritance reduced lock wait from 339.3 ms to 89.7 ms.
- Deadline misses dropped from 95/95 to 0/95 in the simulation.
- Hardware validation is pending.

### [AgentGuard](https://github.com/saadkabiruddin/AgentGuard): LLM Agent Security Gateway

Built an ASP.NET Core gateway for an Ollama banking agent, with role, scope, and provenance checks, deny-by-default policies, and audit logging.

- In a simulated benchmark, blocked 8 of 8 unauthorized calls, compared with 3 of 8 using role-only checks.
- Allowed all 3 legitimate calls.

### [ML Backdoor Security Lab](https://github.com/saadkabiruddin/ml-backdoor-security-lab)

Reproduced BadNets-style poisoning on MNIST and evaluated fine-pruning as a mitigation.

- At 10% poisoning, the model reached 100% attack success with 99.00% clean accuracy.
- Fine-pruning 90% of the final convolutional layer reduced attack success to 50.06%, with 97.90% clean accuracy.
- Fine-pruning only partly worked because the backdoor reused channels that are highly active on clean digits.

### [Roslyn Security Analyzer](https://github.com/saadkabiruddin/RoslynSecurityAnalyzer)

Built a C# Roslyn analyzer for ASP.NET Core Web APIs to detect SQL command text assembled through string concatenation or interpolation.

- Detected 2 of 2 planted SQL injection cases.
- Produced no warnings on three parameterized-query controls in a banking API benchmark.

### Other Software

- [PacketLens](https://github.com/saadkabiruddin/packetlens): Rust packet analyzer for Ethernet/IPv4 PCAP files, with optional live capture and a desktop window.

## Research Experience

### Undergraduate Researcher — Universiti Teknologi Malaysia
**September 2022 – September 2023**

Researched iris recognition in less cooperative environments, including blur, off-angle gaze, uneven lighting, occlusion, and half-open eyes.

- Implemented a 1.9-million-parameter U-Net for iris segmentation using PyTorch.
- Worked with the CASIA-Iris-Degradation database, Albumentations, and OpenCV.
- Evaluated segmentation using IoU, loss, and visual comparisons.

## Publications

- Uddin, Saad Kabir, and Raihan Islam Arnob. “NASReplayLab: An Experimental Analysis of Downlink NAS Replay Protection in the srsRAN 4G UE.” [arXiv:2612.05449](https://arxiv.org/abs/2612.05449) [cs.CR], 2026. Preprint.
- Uddin, Saad Kabir, and Raihan Islam Arnob. “ResiliLoop: Dual-Layer Detection and Mitigation of Sensor Spoofing in Networked Controllers.” [arXiv:2612.00413](https://arxiv.org/abs/2612.00413) [cs.CR], 2026. Preprint.
- Uddin, Saad Kabir, and Sim Hiew Moi. “Improving the Methods of Iris Recognition in Less Cooperative Environments.” *UTM Computing Proceedings: Innovations in Computing Technology and Applications*, vol. 6, 2024, pp. 71–76.
- Yong, Pang Yee, Saad Kabir Uddin, and Sim Hiew Moi. “Enhancing Iris Recognition in Less Cooperative Environments.” In *Frontiers in Image Processing and Computer Vision*, chapter 4, pp. 47–60. UTM Press, 2025.
- Das, Deepro, Saad Kabir Uddin, Mohammad Alauddin, Bornali Sarker, and Thasnim Akhter. “Explainable and CPU-Efficient Brain Tumor Classification from MRI Using Two-Phase EfficientNetB3 Fine-Tuning.” [arXiv:2611.24440](https://arxiv.org/abs/2611.24440) [cs.CV], 2026. Preprint.

## Professional Experience

### Software Engineer (Senior Technical Officer) — The Dhaka Mercantile Co-operative Bank Ltd.
**November 2024 – Present**

- Contributed authentication, authorization, secure access control, and identity workflows to the Auth Gateway.
- Fixed an access-control flaw by enforcing branch-level record access from the authenticated user’s identity rather than a caller-supplied branch code.
- Led the Case Management Application, and built Member Transfer and a reconciliation engine (CQRS, Clean Architecture).
- Migrating legacy Core Banking modules and maintaining internal SMS and email gateways.

### Software Developer Intern — BigLedger Sdn Bhd (Cloud App Software Solutions)
**September 2023 – February 2024**

Developed ERP functionality with Java, Spring Boot, and Angular. Investigated PostgreSQL data issues, supported AWS operations, and troubleshot production problems.

## Technical Skills

**Systems Programming:** C, C++, Rust  
**Programming Languages:** C#, Python, TypeScript, JavaScript  
**Embedded:** ESP-IDF, FreeRTOS, MQTT, Wokwi  
**Networking:** srsRAN 4G, TShark, Wireshark, PCAP  
**Software and Data:** ASP.NET Core, FastAPI, Angular, EF Core, CQRS, JWT, SQL Server, PostgreSQL  
**Machine Learning:** PyTorch, OpenCV, scikit-learn, Albumentations, Matplotlib, Pandas, NumPy  
**Tools and Platforms:** Git, Linux, AWS

## Awards

- Dean’s List, Semester II 2019/2020 and Semester I 2022/2023 — School of Computing, Universiti Teknologi Malaysia.

## Links

- [Portfolio](https://saadkabiruddin.github.io/)
- [LinkedIn](https://www.linkedin.com/in/saadkabiruddin/)
- [Google Scholar](https://scholar.google.com/citations?user=wttp814AAAAJ&hl=en)
- [ORCID](https://orcid.org/0009-0005-3966-5020)
