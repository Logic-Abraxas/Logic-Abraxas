<div align="center">

# Hi, I'm Jiheng Xu (徐基恒) · `Logic-Abraxas` 👋

**M.S. Student in Unmanned Systems Science & Technology @ Beihang University**  
*Embodied Intelligence · Vision-Language-Action (VLA) · Visuo-Tactile Manipulation · Real-World RL*

[![GitHub](https://img.shields.io/badge/GitHub-Logic--Abraxas-181717?style=flat-square&logo=github)](https://github.com/Logic-Abraxas)
[![Beihang](https://img.shields.io/badge/Beihang_University-Institute_of_Unmanned_Systems-005BAC?style=flat-square)](https://www.buaa.edu.cn/)
[![Research](https://img.shields.io/badge/Focus-VLA_%7C_Visuo--Tactile_%7C_Real--World_RL-2EA043?style=flat-square)](#research-directions)
[![Email](https://img.shields.io/badge/Email-1971396793%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:1971396793@qq.com)

</div>

---

## 👋 About Me / 个人简介

I am a Master's student at the **Institute of Unmanned Systems, Beihang University (北京航空航天大学无人系统研究院)**, having received my B.Eng. in Network Engineering from **Nanjing University of Posts and Telecommunications** (GPA **4.09**, Top **2%**) and completed the **Artificial Intelligence Visiting Program** at **Nanyang Technological University (NTU)** with an *Excellent* distinction.

My research centers on **Embodied Intelligence (具身智能)** — bridging **foundation model reasoning, 3D geometry & visuo-tactile perception, Vision-Language-Action (VLA) policies, and real-world reinforcement learning** so robots can reliably handle contact-rich, deformable, and long-horizon manipulation in unstructured environments.

* **Research Focus**: Vision-Language-Action (VLA) · LLM-Guided Manipulation & Harness Orchestration · Visuo-Tactile Sensing & Predictive Coding · Real-World RL (`RECAP` / `RLinf`) · Multi-Model TAMP
* **Real-Robot Experience**: Hands-on full-stack deployment across **AgiBot G1 (智元 G1 双臂人形)** and **UR7e + PGIA-140-80-W + Dual Fingertip Tactile Sensors (他山指尖触觉平台)**

---

## 🏢 Internship Experience & Real-Robot Highlights / 实习经历与真机实拍

### 1. Tashan Tech (他山科技) — Embodied AI & Tactile Manipulation Algorithm Intern *(Current)*

Working at the intersection of **foundation models, tactile perception, multi-model 3D planning, and visuo-tactile VLA** on a real **UR7e + DH-Robotics PGIA-140-80-W + Dual RealSense D435i + Dual Fingertip Tactile** robotic platform:

* **LLM-Direct Low-Level Manipulation & Tactile Ablation**: Built reproducible real-robot benchmarks where a foundation model directly closes the loop with robot motion, dual-view vision, and fingertip tactile feedback. Completed a 25-trial 2×2 (*Demonstration × Tactile*) peg-in-hole ablation confirming that tactile sensing boosts completion to **100%** (15/15) and combining demonstration with tactile feedback raises first-attempt insertion to **80%** while cutting retries by **85%**; further evaluated zero-shot deformable **takeaway-bag retrieval** on crowded racks (including label-only matching).
* **LLM + Small-Model Collaborative TAMP (`SAM 3 + GraspGen + cuRobo`)**: Architected a warm-preloaded, low-VRAM (8 GiB GPU) multi-model perception & planning pipeline combining part-level segmentation (**SAM 3**), 6-DoF grasp synthesis (**GraspGen**), and GPU motion planning (**cuRobo**) with a custom **245-sphere** UR7e + PGIA collision model, live RGB-D voxel obstacle avoidance, and smooth multi-waypoint execution with tactile collision stop.
* **LLM-Integrated Visuo-Tactile VLA (`PriorSteer-Tac`)**: Advancing from LLM-direct / TAMP pipelines toward coupling high-level LLM reasoning & Harness control with contact-rich visuo-tactile VLA and real-world RL post-training (see [Research Direction 3](#3-priorsteer-tac-llm-guided-visuo-tactile-vla--real-robot-rl)).

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/tashan_tactile_gripper.jpg" alt="UR7e PGIA Dual Tactile Gripper" width="100%" /><br />
      <sub><b>Tactile Hardware</b>: PGIA-140-80-W with dual fingertip tactile pads</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/tashan_peg_in_hole.jpg" alt="Peg-in-hole Tactile Manipulation" width="100%" /><br />
      <sub><b>Contact-Rich Insertion</b>: Real-robot peg-in-hole tactile evaluation</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/tashan_takeaway_lift.jpg" alt="Crowded Rack Takeaway Retrieval" width="100%" /><br />
      <sub><b>Deformable Retrieval</b>: Zero-shot crowded-rack takeaway-bag lifting</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/tashan_multimodel_pipeline.png" alt="SAM 3 + GraspGen + cuRobo Multi-Model Real-Robot Grasp Pipeline" width="98%" /><br />
  <sub><b>LLM + Multi-Model TAMP Real-Robot Pipeline</b>: SAM 3 semantic segmentation → GraspGen 6D grasp synthesis → cuRobo collision-free trajectory planning → closed-loop slip recovery & lifting</sub>
</p>

<p align="center">
  <img src="./assets/tashan_collision_spheres.png" alt="UR7e + PGIA 245-Sphere Collision Model" width="92%" /><br />
  <sub><b>Real-Robot Collision Modeling</b>: 245-sphere cuRobo kinematic & end-effector model (UR7e + PGIA + D435i + dual tactile fingers)</sub>
</p>

---

### 2. JD.com Headquarters · JD Explore Academy (京东集团总部 · 探索研究院) — Embodied AI & Real-Robot RL Intern

Focused on **Real-World Reinforcement Learning (`RealRL / RECAP`)** and **Vision-Language-Action ($\pi_{0.5}$ / OpenPI PyTorch)** systems on the **AgiBot G1 (智元 G1)** dual-arm humanoid robot:

* **Dual-Channel Real-Robot RL Infrastructure**: Contributed to the **RLinf**-based Server/Client architecture for real-world rollout execution, asynchronous multi-camera (head + dual wrist) frame logging, and **LeRobot v2.1** dataset curation & verification pipelines.
* **OpenPI PyTorch ($\pi_{0.5}$) & Offline RL (`RECAP`)**: Worked on relative end-effector (`EEF`) action-chunking protocols, multi-version checkpoint inference management, and offline RL components (Value estimation, advantage weighting, and classifier-free guidance training) for complex bimanual kitchen manipulation tasks such as croissant baking.

<table>
  <tr>
    <td align="center" width="44%">
      <img src="./assets/jd_g1_manipulation.jpg" alt="AgiBot G1 Dual-Arm Manipulation" width="100%" /><br />
      <sub><b>AgiBot G1 Real-Robot Task</b>: Bimanual kitchen manipulation (head RGB-D view)</sub>
    </td>
    <td align="center" width="28%">
      <img src="./assets/jd_g1_wrist_camera.jpg" alt="AgiBot G1 Wrist Gripper and Camera" width="100%" /><br />
      <sub><b>Wrist Sensing</b>: OmniPicker gripper & wrist RGB-D setup</sub>
    </td>
    <td align="center" width="28%">
      <img src="./assets/jd_g1_head_camera.jpg" alt="AgiBot G1 Head Camera" width="100%" /><br />
      <sub><b>Head Perception</b>: Multi-camera humanoid vision head</sub>
    </td>
  </tr>
</table>

---

## 🔬 Research Directions / 核心科研主线

<a id="research-directions"></a>

### 1. `GAP-VLA`: Geometry- & Affordance-Grounded Vision-Language-Action (`Paper A`)
> *Connecting where to interact and how the manipulated part moves through one shared 3D physical anchor.*

* Integrates **frozen multi-view 3D geometry (VGGT)** supervised with cross-view fixed-to-wrist surface point correspondences, **3D depth-anchored action-noise shifting** in robot coordinates, **visual foresight distillation**, and a continuous action expert that jointly predicts **action chunks and 3D part displacements**.
* Built full LIBERO high-resolution trajectory tooling, cross-view wrist correspondence annotation pipelines, and interactive frame-level verification interfaces.

### 2. Adaptive Hybrid CoT & Versioned Support-Graph VLA (`Paper C`)
> *Enabling manipulation policies to decide when to ground current 3D geometry, when to imagine future states, and when to revise outdated beliefs.*

* Combines a **shared visual VQ tokenizer** (jointly feeding image reconstruction and geometric depth auxiliary heads), **interleaved textual/visual Hybrid Chain-of-Thought**, a **versioned support graph** for evidence-based belief reuse and post-action revision, and a **continuous action expert**.
* Designed unified multi-step planning, textual progress tracking, environment-state annotation, and binary visual-mode flagging (`grounding` vs. `foresight`) over manipulation trajectories.

### 3. `PriorSteer-Tac`: LLM-Guided Visuo-Tactile VLA & Real-Robot RL (`Paper D`)
> *Fusing foundation-model Visual-CoT reasoning, visuo-tactile predictive surprise, and real-world RL for contact-rich manipulation.*

* Couples a **frozen VLM / Hybrid Visual-CoT** slow reasoning path (with **KV-Cache slot steering** and strategic contract checking) with an **independent visuo-tactile predictive coding branch (`VT-Surprise`)** built on **RLinf OpenPI $\pi_{0.5}$** to detect empty pinches, unintended slip, and contact anomalies in real time.
* Incorporates an **LLM-Harness real-robot RL post-training loop (`Contract-RECAP`)** combining offline MLLM milestone judging, AI-assisted HITL recovery distillation, and trust-region policy refinement for deformable and precision contact-rich tasks.

---

## 🛠️ Selected Open-Source & Engineering Projects

* **[`claude-wsl-guard`](https://github.com/Logic-Abraxas/claude-wsl-guard)** — A fail-closed security guard, cgroup/netns/Bubblewrap/Seccomp sandbox, local DoH resolver, IPv4-only / UDP / WebRTC leak blocker, system & browser region synchronizer, and **12-point real-time compliance gate** for Claude Code CLI on WSL2 Ubuntu.
* **Autonomous Driving Multimodal Fusion & VLN** — Prior undergraduate & early postgraduate work on LiDAR/Radar-Camera 3D object detection (improving SOTA baseline accuracy by **+5%**) and Vision-Language Navigation across UAV/UGV unmanned platforms.

---

## 🎓 Education & Honors

| Period / Institution | Program & Highlights |
| --- | --- |
| **Beihang University (北京航空航天大学)** | M.S. in Unmanned Systems Science & Technology, Institute of Unmanned Systems |
| **Nanyang Technological University (NTU)** | Visiting Program in Artificial Intelligence — *Excellent Distinction* |
| **Nanjing University of Posts and Telecommunications** | B.Eng. in Network Engineering (2022–2026) — **GPA 4.09 / Top 2%** |

* **18th "Challenge Cup" National College Students Competition** — National First Prize & Jiangsu Province Special Prize *(Autonomous Driving)*
* **MCM / ICM Mathematical Modeling Competition** — International First Prize *(Machine Learning)*
* **National Cluster Intelligence Technology Challenge (UAV Swarm Delivery)** — National Excellence Award

---

## 💻 Tech Stack

```text
Frameworks & Models : PyTorch · OpenPI (π0.5) · RLinf · LeRobot · SAM 3 · GraspGen · VGGT
Robotics & Sim      : cuRobo · MuJoCo · LIBERO · ManiSkill3 · UR RTDE · RealSense RGB-D · Tactile Sensing
Systems & Languages : Python · C / C++ · Bash · Linux / WSL2 · Multi-GPU Distributed Training · Docker / Bubblewrap
```

---

## 📫 Contact

* **Email**: `1971396793@qq.com`
* **GitHub**: [github.com/Logic-Abraxas](https://github.com/Logic-Abraxas)

*Always happy to connect and collaborate on **VLA, Visuo-Tactile Manipulation, Real-World RL, and Embodied Foundation Models**!*
