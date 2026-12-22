# Ming-Siang Cheng (鄭名翔)

Third-year CS student at **National Yang Ming Chiao Tung University** ([Arete Honors Program](https://aretehp.nycu.edu.tw/)), working on **3D reconstruction, generative models and reinforcement learning**.

- **Now:** senior thesis in Prof. Yu-Lun Liu's Computer Vision & Generative Models Lab, on correcting inconsistent world-model-generated keyframes for 3D Gaussian Splatting reconstruction; part-time research assistant at the AUO–NYCU Joint R&D Center (LLM agents and their evaluation).
- **Looking for:** a research or engineering internship in 3D vision, generative models or robot learning for summer 2027; applying to graduate programmes in late 2027.
- **Contact:** aericheng@gmail.com · [LinkedIn](https://www.linkedin.com/in/aericheng/)

## Selected work

| | What it is | What to look at |
|---|---|---|
| **[aegis-cup-ai-pilot-2026](https://github.com/aericheng/aegis-cup-ai-pilot-2026)** | 1-v-1 F-16 air combat: a local arena matched to the organiser's host, a rule-based controller, and self-play PPO on a GPU-batched port of the JSBSim flight model | 300 M samples in about 28 min on one RTX 5070 Ti; pre-registered experiments with negative results kept. Round of 16 at the 2026 神盾盃 AI 飛行員擂台賽 (the finals agent was a public third-party model behind my integration layer; the README says exactly what is mine) |
| **[SLAT-Studio](https://github.com/aericheng/SLAT-Studio)** | Team project: text-guided editing of 3D assets in TRELLIS's structured latent space | My part: a robustness study of TRELLIS image-to-3D under 16 input perturbations |
| **[atcc-sysblade](https://github.com/aericheng/atcc-sysblade)** | Battery digital-twin SaaS for a hybrid LFP+LIC backup unit | National runner-up, ATCC 23rd ([live demo](https://sysblade-atcc.vercel.app)) |
| **[voicemotion](https://github.com/aericheng/voicemotion)** | Fully offline voice-controlled dexterous hand: on-MCU keyword spotting (TFLM, int8) driving a tendon-driven hand | 1st prize, MakeNTU 2026 Panjit corporate award |
| **[Pocket Petfolio](https://github.com/aericheng/PocketPetfolio)** | Turns a brokerage screenshot into a plain-language portfolio check-up (Next.js + Amazon Bedrock) | AWS Summit Taipei 2026 hackathon ([live demo](https://petfolio.robothanzo.dev/) · [video](https://youtu.be/vmh9G6_JT6w)) |

## Research

- **Senior thesis (Prof. Yu-Lun Liu):** custom 3DGS trainer on gsplat; reproduced the published baseline (PSNR 25.15 vs. 25.19 on Tanks and Temples truck) and ran a 54-run sweep on how injected keyframe inconsistency degrades reconstruction. Code is not public yet.
- **Earlier undergraduate research (Prof. Yi-Ting Chen):** robot path planning and tracking (A*, RRT*, Pure Pursuit, Stanley, LQR).
- Also in Prof. Liu's lab: trained a DDPM from scratch (64x64 anime faces) and built autoencoder-based one-class anomaly detection.
- TA, *Robot Navigation and Exploration* (NTHU graduate course, Spring 2026): ROS2 autonomous-vehicle labs.

## Coursework

Assignments and reports, kept public as a reference for junior students: [Machine Learning](https://github.com/aericheng/NYCU-2026Spring-Machine-Learning) · [Computer Vision](https://github.com/aericheng/NYCU-2026Spring-Computer-Vision) · [Computer Animation](https://github.com/aericheng/NYCU-2026Spring-Computer-Animation) · [Intro to AI](https://github.com/aericheng/NYCU-2026Spring-Intro-to-AI) · [Image Processing](https://github.com/aericheng/NYCU-2026Spring-Image-Processing) · [UAV autonomous flight & CV](https://github.com/aericheng/NYCU-2025Fall-UAV-and-Computer-Vision) · [Robot Navigation & Exploration (NTHU)](https://github.com/aericheng/NTHU-2025Spring-Robot-Navigation-and-Exploration) · [Digital Circuit Design](https://github.com/aericheng/NYCU-2026Spring-Digital-Circuit-Design) · [Deep Learning for Big Visual Data](https://github.com/aericheng/NYCU-2026Summer-Deep-Learning-for-Big-Visual-Data) · [ML lab exercises](https://github.com/aericheng/ml-lab-training) · [Database Systems](https://github.com/aericheng/NYCU-2025Fall-Database-Systems)

## Tools I built for myself

[youtube-generator](https://github.com/aericheng/youtube-generator) (automated paper-explainer video pipeline) · [plane-discord-bot](https://github.com/aericheng/plane-discord-bot) · [claude-status-bot](https://github.com/aericheng/claude-status-bot) · [nihongo-app](https://github.com/aericheng/nihongo-app) · [remove-blur](https://github.com/aericheng/remove-blur) (HI-Diff motion deblurring with 8-way TTA)

## Tech

Python · C/C++ · CUDA · PyTorch · gsplat · Gymnasium / Stable-Baselines3 · JSBSim · TensorFlow Lite Micro · ROS2 · OpenCV · Docker · Linux · TypeScript / Next.js
