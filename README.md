# Hi, I'm Ming-Siang Cheng (鄭名翔) 👋

Third-year Computer Science student at **National Yang Ming Chiao Tung University**, [Arete Honors Program](https://aretehp.nycu.edu.tw/) (百川學士學位學程).

I work where machine learning, computer vision and robotics meet. My senior thesis, in Prof. Yu-Lun Liu's Computer Vision & Generative Models Lab, looks at correcting inconsistent world-model-generated keyframes for 3D Gaussian Splatting reconstruction. I'm also a part-time research assistant at the AUO–NYCU Joint R&D Center, distilling domain experts' reasoning into LLM agents and designing benchmarks to evaluate them.

## Projects

- **[aegis-cup-ai-pilot-2026](https://github.com/aericheng/aegis-cup-ai-pilot-2026)** — Top 16 in the AI 飛行員擂台賽 at the 2026 神盾盃國際邀請賽暨國防 AI 競賽 (organised by 國家中山科學研究院), where my finals agent was a publicly released PPO model run through my own integration and safety layer. The repo has a competition-faithful JSBSim F-16 arena, a rule-based dogfight controller, and a self-play PPO pipeline on a GPU-batched port of the flight model (300 M samples in ~28 min on one RTX 5070 Ti), built after the competition ([demo video](https://github.com/aericheng/aegis-cup-ai-pilot-2026#readme)).
- **[voicemotion](https://github.com/aericheng/voicemotion)** — 1st prize, MakeNTU 2026 Panjit corporate award: fully offline voice-controlled dexterous hand — on-MCU keyword spotting (TFLM, int8 quantized) driving a tendon-driven robotic hand
- **[atcc-sysblade](https://github.com/aericheng/atcc-sysblade)** — National runner-up, ATCC 23rd: Sysblade HyperBuffer — hybrid LFP+LIC BBU with a battery digital twin SaaS ([live demo](https://sysblade-atcc.vercel.app))
- **[Pocket Petfolio (口袋寵股)](https://github.com/aericheng/PocketPetfolio)** — Portfolio Doctor: turns a brokerage screenshot into a plain-language portfolio check-up, with a virtual pet that grows with your holdings — AWS Summit Taipei 2026 AI Everywhere Hackathon (Next.js + Amazon Bedrock/Transcribe), later extended for OpenAI Build Week ([live demo](https://petfolio.robothanzo.dev/) · [demo video](https://youtu.be/vmh9G6_JT6w))
- **[youtube-generator](https://github.com/aericheng/youtube-generator)** — fully automated daily YouTube pipeline: research → script → render → scheduled upload, running unattended on Windows Task Scheduler
- **[NYCU-2025Fall-Database-Systems](https://github.com/aericheng/NYCU-2025Fall-Database-Systems)** *(archived)* — NBA stats web app (course final project, Flask + SQLite)

## Tools & side projects

- **[plane-discord-bot](https://github.com/aericheng/plane-discord-bot)** — Discord bot that creates Plane issues from chat and syncs them to Google Calendar (Node.js + discord.js)
- **[claude-status-bot](https://github.com/aericheng/claude-status-bot)** — self-updating Discord dashboard for Claude service status and account usage, with incident and threshold alerts
- **[nihongo-app](https://github.com/aericheng/nihongo-app)** — JLPT vocabulary web app with quizzes and cross-device sync (React + TypeScript + Supabase)
- **[remove-blur](https://github.com/aericheng/remove-blur)** *(archived)* — single-image motion deblurring with HI-Diff and 8-way test-time augmentation
- **[hackmd-pdf](https://github.com/aericheng/hackmd-pdf)** *(archived)* — Chrome extension that exports HackMD notes to PDF with full LaTeX/MathJax rendering
- **[grade-management](https://github.com/aericheng/grade-management)** *(archived)* — Chrome extension that fetches NYCU semester grades into a side panel
- **[slack-paper-bot](https://github.com/aericheng/slack-paper-bot)** *(archived)* — Slack bot that turned paper links shared in a channel into weekly Gemini-generated digests, on GitHub Actions cron

## Research & coursework

- Senior thesis (Prof. Yu-Lun Liu): custom 3DGS trainer on gsplat; reproduced the published baseline (PSNR 25.15 vs. 25.19 on Tanks and Temples truck) and ran a 54-run sweep on how injected keyframe inconsistency degrades reconstruction
- Earlier undergraduate research (Prof. Yi-Ting Chen): robot path planning & tracking (A*, RRT*, Pure Pursuit, Stanley, LQR)
- Also in Prof. Liu's lab: trained a DDPM from scratch (64×64 anime faces) and built autoencoder-based one-class anomaly detection
- Course project: UAV visual control on a DJI Tello (YOLOv7, ArUco pose estimation)
- TA, *Robot Navigation and Exploration* (NTHU graduate course, Spring 2026) — ROS2 autonomous-vehicle labs
- Selected coursework: [Machine Learning](https://github.com/aericheng/NYCU-2026Spring-Machine-Learning) · [Computer Vision](https://github.com/aericheng/NYCU-2026Spring-Computer-Vision) · [Computer Animation](https://github.com/aericheng/NYCU-2026Spring-Computer-Animation) · [Intro to AI](https://github.com/aericheng/NYCU-2026Spring-Intro-to-AI) · [Image Processing](https://github.com/aericheng/NYCU-2026Spring-Image-Processing) · [UAV autonomous flight & CV](https://github.com/aericheng/NYCU-2025Fall-UAV-and-Computer-Vision) · [Robot Navigation & Exploration (NTHU)](https://github.com/aericheng/NTHU-2025Spring-Robot-Navigation-and-Exploration) · [Digital Circuit Design](https://github.com/aericheng/NYCU-2026Spring-Digital-Circuit-Design) · [Deep Learning for Big Visual Data](https://github.com/aericheng/NYCU-2026Summer-Deep-Learning-for-Big-Visual-Data) · [ML lab exercises](https://github.com/aericheng/ml-lab-training)

## Tech

Python · C/C++ · PyTorch · Gymnasium / Stable-Baselines3 · JSBSim · gsplat · TensorFlow / TFLite Micro · ROS2 · OpenCV · MuJoCo · Docker · Linux · Git · TypeScript / Next.js
