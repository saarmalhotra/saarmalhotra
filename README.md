<div align="center">

<img src="./hero.svg" width="100%" alt="Saar Malhotra: robotics, computer vision and full-stack developer" />

[`LinkedIn`](https://linkedin.com/in/YOUR_LINKEDIN) · [`LeetCode`](https://leetcode.com/u/YOUR_LEETCODE) · [`Email`](mailto:saarmalhotra@gmail.com)

**B.Tech CSE @ KIET (2025 – present) · CGPA 8.4**

</div>

## 🧠 `system.architecture`

> Drag or zoom the diagram.

```mermaid
flowchart LR
  subgraph Sense
    CAM[Camera]
    IMU[IMU]
    GNSS[GNSS]
  end
  subgraph Think
    DET[YOLOv8 segmentation]
    VIO[Visual Inertial Odometry]
    EKF[EKF + map matching]
  end
  subgraph Act
    WEB[Web analysis]
    NAV[Autonomous navigation]
    APP[Offline tracking app]
  end
  CAM --> DET --> WEB
  CAM --> VIO --> NAV
  IMU --> VIO
  IMU --> EKF --> APP
  GNSS --> EKF
```

## 🛰️ `ls ./missions` <sub>click to expand</sub>

<details>
<summary><b>🕷️ wall-climbing-inspector</b> · SIH ’26 national rounds</summary>
<br>

A Mecanum-drive, quad-ducted-fan suction robot that climbs dams, monuments and bridges for structural inspection.

- Real-time crack segmentation with **YOLOv8 on Raspberry Pi 5**, plus a web analysis interface
- Kinematics and control simulated in **MATLAB / Simulink**
- Won at institute level and advanced to the national rounds
</details>

<details>
<summary><b>📡 gnss-blackout-navigator</b> · EKF sensor fusion</summary>
<br>

Offline Flutter app that tracks location from the phone's accelerometer, gyroscope and magnetometer.

- **Extended Kalman Filter** with map matching and kinematic constraints
- Drift held **under 10%** during total GNSS blackout (IO-VNBD dataset)
</details>

<details>
<summary><b>🚁 martian-drone-nav</b> · ISRO Robotics Challenge ’26</summary>
<br>

GPS-denied drone navigation over simulated Martian terrain.

- Feature pipelines using **ORB, BRIEF, AKAZE and FAST**
- **VIO** tuned for stable flight and position estimation in **ROS + Gazebo**
</details>

## 🧰 `cat stack.yml`

```yaml
languages:  [C, "C#", Python, Java, R, Kotlin, JavaScript, SQL]
web:        [.NET, React, Node.js, Express.js, Tailwind CSS, HTML, CSS]
ai_vision:  [YOLOv8, OpenCV, TensorFlow, Scikit-Learn, VIO, n8n, Agentic Systems]
data:       [Pandas, Matplotlib, Data Cleaning, Model Evaluation]
devops:     [AWS, Git, GitHub Actions, Docker, MySQL, MongoDB]
```

## 🕓 `git log --career`

```diff
+ 2026 Sep-Oct  SDE Intern @ SmartLogics   ERP modules in C# / .NET, legacy refactoring
+ 2023 Jun-Sep  AI Intern @ IBM SkillsBuild   rule-based and ML chatbots
```

<details>
<summary><b>🏆 <code>sudo cat achievements.log</code></b></summary>
<br>

- ⚓ SSB recommended for Indian Naval Academy (Navy Tech Entry), **AIR 15**
- 🛸 Session Lead, drone tech and computer vision, AeroClub KIET
- 🧑‍🏫 Mentored two Class 11 students to a Top 100 rank in a CBSE AI hackathon
- 🎤 50+ MUNs; Best Parliamentarian (’24) and Best Delegate (’26)
- 🎙️ Host of SPIC MACAY ’26, Epoque ’26 and more
</details>

<div align="center">

`while (true) { build(); break_(); debug(); }`

</div>
