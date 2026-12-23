# Ming-Siang Cheng (鄭名翔)

Third-year undergraduate in the [Arete Honors Program](https://aretehp.nycu.edu.tw/) at **National Yang Ming Chiao Tung University**, focusing on computer science. I work on **3D reconstruction, generative models and reinforcement learning**.

- **Now:** senior thesis on correcting inconsistent world-model-generated keyframes for 3D Gaussian Splatting reconstruction (Prof. Yu-Lun Liu's lab).
- **Looking for:** a research or engineering internship in 3D vision, generative models or robot learning for summer 2027; applying to graduate programmes in late 2027.
- **Contact:** aericheng@gmail.com · [LinkedIn](https://www.linkedin.com/in/aericheng/)

## Selected work

| Project | What it is | Result |
|---|---|---|
| **[aegis-cup-ai-pilot-2026](https://github.com/aericheng/aegis-cup-ai-pilot-2026)** | Self-play PPO for 1-v-1 F-16 air combat on a GPU-batched port of JSBSim | 300 M samples in ~28 min on one GPU; round of 16, 2026 神盾盃 (finals agent was a third-party model) |
| **[SLAT-Studio](https://github.com/aericheng/SLAT-Studio)** | Team project: text-guided editing of 3D assets in TRELLIS's structured latent space | My part: a robustness study under 16 input perturbations |
| **[atcc-sysblade](https://github.com/aericheng/atcc-sysblade)** | Battery digital-twin SaaS for a hybrid LFP+LIC backup unit | National runner-up, ATCC 23rd ([live demo](https://sysblade-atcc.vercel.app)) |
| **[voicemotion](https://github.com/aericheng/voicemotion)** | Team project: offline voice-controlled dexterous hand with on-MCU keyword spotting | 1st prize, MakeNTU 2026 Panjit corporate award. My part: the keyword-spotting pipeline (data collection and labelling tools, DS-CNN training, INT8 quantisation) |

Also: [Pocket Petfolio](https://github.com/aericheng/PocketPetfolio) (team project; the AWS Summit Taipei 2026 hackathon version ran on Amazon Bedrock, in the [`AWS-Hackathon` branch](https://github.com/aericheng/PocketPetfolio/tree/AWS-Hackathon); the current version uses GPT-5.6 through the Codex CLI, [live demo](https://petfolio.robothanzo.dev/)) · [remove-blur](https://github.com/aericheng/remove-blur) (HI-Diff motion deblurring) · [youtube-generator](https://github.com/aericheng/youtube-generator) (paper-explainer video pipeline)

## Research

- **Senior thesis (Prof. Yu-Lun Liu):** custom 3DGS trainer on gsplat; reproduced the published baseline (PSNR 25.15 vs. 25.19 on Tanks and Temples truck); 54-run sweep on how keyframe inconsistency degrades reconstruction. Code is not public yet.
- **Part-time research, AUO–NYCU Joint R&D Center (October to December 2026):** benchmarks for an LLM agent.
- **Earlier undergraduate research (Prof. Yi-Ting Chen):** robot path planning and tracking.
- **TA**, *Robot Navigation and Exploration* (NTHU graduate course and its NYCU satellite section, Spring 2026).

<details>
<summary>Coursework (assignments and reports, kept public for junior students)</summary>

[Machine Learning](https://github.com/aericheng/NYCU-2026Spring-Machine-Learning) · [Computer Vision](https://github.com/aericheng/NYCU-2026Spring-Computer-Vision) · [Computer Animation](https://github.com/aericheng/NYCU-2026Spring-Computer-Animation) · [Image Processing](https://github.com/aericheng/NYCU-2026Spring-Image-Processing) · [UAV autonomous flight & CV](https://github.com/aericheng/NYCU-2025Fall-UAV-and-Computer-Vision) · [Robot Navigation & Exploration (NTHU)](https://github.com/aericheng/NTHU-2025Spring-Robot-Navigation-and-Exploration) · [Digital Circuit Design](https://github.com/aericheng/NYCU-2026Spring-Digital-Circuit-Design) · [Deep Learning for Big Visual Data](https://github.com/aericheng/NYCU-2026Summer-Deep-Learning-for-Big-Visual-Data) · [Database Systems](https://github.com/aericheng/NYCU-2025Fall-Database-Systems)

</details>

**Tech:** Python · C/C++ · CUDA · PyTorch · gsplat · Stable-Baselines3 · JSBSim · TensorFlow Lite Micro · ROS2 · TypeScript / Next.js
