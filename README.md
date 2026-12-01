# Hi, I'm Jing Yang 👋

Master's student in Mechanical Engineering at **Hebei University of Science and Technology**.
Research focus: **Multi-robot Cooperative Path Planning in Indoor Dynamic Environments**.

- 🤖 **Robotics & Software**: ROS 2 developer focusing on distributed communication, multi-robot systems, Nav2, SLAM, and collision avoidance strategy design. Familiar with domain bridging, TF transformations, and UDP communication.
- ⚙️ **Mechanical Design & Manufacturing**: Proficient in 2D/3D modeling and drafting using SolidWorks/CATIA/UG/AutoCAD. Experienced in transmission system design, gear/bearing/shaft calculations, and two-stage reducer design. Familiar with tolerance fits and geometric dimensioning & tolerancing (GD&T). Knowledgeable in ANSYS mechanical simulation.
- 🏭 **Industrial Control & Machining**: Basic knowledge of PLC and TIA Portal programming. Proficient in UG/NX CNC programming and post-processing. Familiar with STM32 hardware development and PCB design.
- 📫 Reach me at: 2590135656@qq.com

---

## 🧰 Tech Stack

**🤖 Robotics & Software**
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat&logo=mathworks&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**⚙️ Mechanical Design & Simulation**
![SolidWorks](https://img.shields.io/badge/SolidWorks-005386?style=flat&logo=dassaultsystemes&logoColor=white)
![AutoCAD](https://img.shields.io/badge/AutoCAD-E51937?style=flat&logo=autodesk&logoColor=white)
![CATIA](https://img.shields.io/badge/CATIA-005386?style=flat&logo=dassaultsystemes&logoColor=white)
![UG/NX](https://img.shields.io/badge/UG_NX-005386?style=flat&logo=siemens&logoColor=white)
![ANSYS](https://img.shields.io/badge/ANSYS-FFB71B?style=flat&logo=ansys&logoColor=black)

**🏭 Industrial Control & Machining**
![PLC](https://img.shields.io/badge/PLC-FF6F00?style=flat&logo=siemens&logoColor=white)
![TIA Portal](https://img.shields.io/badge/TIA%20Portal-009999?style=flat&logo=siemens&logoColor=white)
![CNC](https://img.shields.io/badge/CNC%20Programming-005386?style=flat&logo=siemens&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)

---

## 🚀 Projects

### Cross-Domain Multi-Robot Cooperative Patrol & Alert System (ROS 2)
*Team Leader / Tech Lead · 2026.07 – 2026.11 · National 3rd Prize, China Postgraduate Robot Innovation Design Competition*
- Built a closed-loop pipeline: "patrol – anomaly detection – response – secondary inspection – alert".
- **Patrol Robot**: Autonomous waypoint navigation, photo capture, OpenCV-based anomaly feature extraction, and cross-domain target dispatch via UDP.
- **Response Robot**: UDP listener & coordinate parsing, Nav2 navigation to abnormal points, and buzzer alarm triggering.
- Built a multi-robot experiment platform on **ROS 2 Humble**, including static IP configuration, SSH remote control, and LAN networking.
- Designed a **cross-domain communication** scheme: assigned independent `ROS_DOMAIN_ID` per robot, forwarded `/tf`, `/odom`, etc. via `domain_bridge`, and aggregated dual-robot poses into a shared `/map` frame.

*Stack: ROS 2, Nav2, OpenCV, Python, UDP, TF2, domain_bridge*

### NSFC Joint Fund Project — Intelligent Building Robot System
*Core Student Contributor · 2025.01 – Present*
- Responsible for subtask 5 "Multi-robot Cooperative Control", including multi-robot platform setup, LAN networking, and distributed communication among heterogeneous robots.
- Designed a collision avoidance strategy combining "central scheduling + local obstacle avoidance", verified through experiments on 3 heterogeneous robots.
- Conducted communication delay tests to evaluate end-to-end delay and packet loss under different network configurations.
- Achievements: 1 SCI Q2 paper (first author, under review); 1 software copyright (second author, advisor first, under review).

*Stack: ROS 2, Nav2, AMCL, TEB, Gazebo, RViz*

### Pancake Automatic Picking Robot (Vision-Guided Manipulator)
*Core Contributor · 2024.01 – 2025.03*
- Led the overall structural design of a 2-DOF parallel manipulator using **SolidWorks**, including load analysis and servo motor selection.
- Participated in STM32 mainboard schematic and PCB design (JLC fabrication), and motion control debugging.
- Completed kinematics modeling and S-curve trajectory planning; integrated OpenMV camera for target recognition, coordinate calibration, and stable vision-guided grasping.

*Stack: SolidWorks, STM32, PCB Design, OpenMV, Kinematics*

### Rice Harvester Transmission System Design (Undergraduate Thesis)
*Independent Designer*
- Designed a motor-driven, solar-powered, remote-controlled rice drying machine, completing the overall layout and transmission system design.
- Completed transmission route planning, component selection, parameter calculations, and structural design of the turning device, frame, and steering mechanism.
- Verified gears, bearings, and transmission shafts; output 2D assembly drawings and 3D models using **AutoCAD and CATIA**.

*Stack: AutoCAD, CATIA, Mechanical Design, Transmission Systems*

### Mechanical Design & Manufacturing Course Projects (Two-Stage Reducer / Mold Design / CNC Machining)
*Undergraduate Level*
- **Two-Stage Reducer Design**: Completed gear transmission parameter calculations, shaft structure design, and strength verification; drafted assembly and part drawings with proper tolerance fits and geometric dimensioning & tolerancing (GD&T).
- **Mold Design Project**: Designed stamping/injection mold structures, including cavity layout, parting surface selection, gating system, and ejection mechanism design; output mold assembly drawings.
- **CNC Programming & UG Post-Processing**: Completed 3D modeling and CNC toolpath planning using UG/NX; wrote CNC machining programs and configured custom machine post-processors via UG Post Builder to output executable G-code.

*Stack: AutoCAD, UG/NX, Tolerance Fits, CNC Programming, Mold Design, Two-Stage Reducer*

---

## 🎓 Education

- **Hebei University of Science and Technology** — M.Eng. in Mechanical Engineering, 2024.09 – Present
  - Research: Multi-robot Cooperative Path Planning in Indoor Dynamic Environments
  - **Core Courses**: Robot Perception Technology, Intelligent Sensing & Control Technology, Robotics Technology & Applications, Industrial Configuration & PLC Control, MATLAB Software & Engineering Applications, Numerical Analysis, Advanced Manufacturing Technology, Matrix Theory, etc.
- **Anhui University of Technology** — B.Eng. in Mechanical Design, Manufacturing & Automation
  - **Core Courses**: Mechanical Principles, Mechanical Design, 3D Software (CATIA/CAD/UG), Mechanical Manufacturing Equipment Design, CNC Programming & Machining, Mold Design, 3D Printing, Hydraulics & Pneumatics, etc.
  - Thesis: Overall Transmission System Design of Rice Drying Machine

---

## 📄 Publications & Patents

- **SCI Q2 paper** (first author) — under review
- **Software copyright** on multi-robot communication (second author, advisor first) — under review
- **SCI Q3 paper** (co-author) — published
- **Utility model patent** (co-applicant) — accepted

---

## 💼 Experience

- **Hebei Construction Group Co., Ltd.** — Robot Engineering Intern (2025.07 – 2025.12)
  - Built Linux/ROS 2 environment from scratch; set up single-robot simulation in Gazebo and migrated to a physical platform.
  - Integrated slam_toolbox, A* global planning, DWA local planning, and AMCL localization for autonomous navigation in indoor dynamic environments.
- **Shanghai Retop Electronics Co., Ltd.** — Incoming Quality Inspector (2024.07 – 2024.09)
  - Performed dimensional and geometric tolerance inspections on incoming materials using calipers, CMM, and height gauges.

---

## 📊 GitHub Stats

![Jing's GitHub stats](https://github-readme-stats.vercel.app/api?username=yj-yr&show_icons=true&theme=default)

---

## 📫 Contact

- Email: 2590135656@qq.com
- GitHub: [github.com/yj-yr](https://github.com/yj-yr)

---

*Most of my repositories are private due to competition rules. Happy to walk through them during interviews.*
