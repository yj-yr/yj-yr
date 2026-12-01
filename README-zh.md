# 你好，我是杨静 👋

河北科技大学 **机械工程（专硕）** 在读，研究方向：**室内动态场景下多机器人协同路径规划**。

- 🤖 **机器人软件与算法**：ROS 2 多机通信、Nav2 导航、SLAM、协同避障策略设计，熟悉域桥接、TF 变换与 UDP 通信。
- ⚙️ **机械结构与制造**：熟练使用 SolidWorks/CATIA/UG/AutoCAD 完成二维/三维建模与出图；具备传动系统设计、齿轮/轴承/传动轴校核及二级减速器设计经验；熟悉公差配合与形位公差标注；掌握 ANSYS 力学仿真分析。
- 🏭 **工业控制与加工**：具备 PLC 基础，熟悉 TIA 博图软件编程与工业组态；掌握 UG 数控加工编程与后处理技术；了解 STM32 硬件开发与 PCB 设计。
- 📫 联系方式：2590135656@qq.com

---

## 🧰 技能栈

**🤖 机器人及软件**
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat&logo=mathworks&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**⚙️ 机械设计与仿真**
![SolidWorks](https://img.shields.io/badge/SolidWorks-005386?style=flat&logo=dassaultsystemes&logoColor=white)
![AutoCAD](https://img.shields.io/badge/AutoCAD-E51937?style=flat&logo=autodesk&logoColor=white)
![CATIA](https://img.shields.io/badge/CATIA-005386?style=flat&logo=dassaultsystemes&logoColor=white)
![UG/NX](https://img.shields.io/badge/UG_NX-005386?style=flat&logo=siemens&logoColor=white)
![ANSYS](https://img.shields.io/badge/ANSYS-FFB71B?style=flat&logo=ansys&logoColor=black)

**🏭 工业控制与加工**
![PLC](https://img.shields.io/badge/PLC-FF6F00?style=flat&logo=siemens&logoColor=white)
![TIA Portal](https://img.shields.io/badge/TIA%20Portal-009999?style=flat&logo=siemens&logoColor=white)
![CNC](https://img.shields.io/badge/CNC%20Programming-005386?style=flat&logo=siemens&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)

---

## 🚀 项目经历

### 基于 ROS 2 的跨域多机器人协同巡逻与异常报警系统
*队长 / 技术负责人 · 2026.07 – 2026.11 · 中国研究生机器人创新设计大赛 国家三等奖*
- 构建“巡检—异常检测—响应—二次复核—预警报警”闭环，打通巡检、识别与响应端到端链路。
- **巡检机器人**：自主多点巡航、拍照、基于 OpenCV 的异常特征提取、通过 UDP 跨域下发目标。
- **响应机器人**：UDP 监听解析坐标，基于 Nav2 导航至异常点并触发蜂鸣报警。
- 搭建 **ROS 2 Humble** 多机实验平台，完成静态 IP 配置、SSH 远程控制与局域网组网。
- 设计**跨域通信**方案：为每台机器人分配独立 `ROS_DOMAIN_ID`，通过 `domain_bridge` 转发 `/tf`、`/odom` 等话题，将双机位姿聚合至共享 `/map` 坐标系。

*技术栈：ROS 2、Nav2、OpenCV、Python、UDP、TF2、domain_bridge*

### 数字-物理模型驱动的智能建筑机器人及建造管控系统
*核心学生成员 · 国自然联合基金集成项目（1000 万） · 2025.01 – 至今*
- 负责河北科技大学课题五“多机器人协同控制”，完成多机平台搭建、局域网组网、异构机器人分布式通信。
- 设计“中央调度 + 本地避障”相结合的协同避障策略，在 3 台异构机器人上完成避障实验验证。
- 开展通信延迟测试，评估不同网络配置下的端到端延迟与丢包情况。
- 成果：第一作者 SCI 二区论文 1 篇（在审）；第二作者（导师第一）多机通信方向软著 1 项（在审）。

*技术栈：ROS 2、Nav2、AMCL、TEB、Gazebo、RViz*

### 煎饼自动拾取机器人系统（两轴并联机械手视觉抓取平台）
*核心参与者 · 2024.01 – 2025.03*
- 负责机械手整体结构 **SolidWorks** 建模设计，完成负载分析与伺服电机选型。
- 参与 STM32 控制板原理图与 PCB 绘制，配合嘉立创打板及电控调试。
- 完成运动学建模与 S 曲线轨迹规划，配合 OpenMV 视觉模块实现目标识别、坐标标定与自动抓取。

*技术栈：SolidWorks、STM32、PCB 设计、OpenMV、运动学*

### 稻谷翻晒机整体传动装置设计（本科毕业设计）
*独立完成*
- 设计电机驱动、太阳能供电、遥控控制的稻谷翻晒机，完成整机总体方案与传动系统设计。
- 完成传动路线规划、部件选型与参数计算，完成翻转装置、传动装置、机架与转向机构设计。
- 完成齿轮、轴承、传动轴等关键件校核，使用 **AutoCAD、CATIA** 输出装配图、二维零件图与三维建模。

*技术栈：AutoCAD、CATIA、机械设计、传动系统*

### 机械制造与设计类课程设计（二级减速器 / 模具设计 / 数控加工）
*本科阶段*
- **二级减速器设计**：完成齿轮传动参数计算、轴系结构设计与强度校核，绘制减速器装配图与零件图，正确标注公差配合与形位公差。
- **模具设计课设**：完成冲压/注塑模具结构设计，包括型腔布局、分型面选择、浇注系统与推出机构设计，输出模具装配图。
- **数控加工编程与 UG 后处理**：基于 UG/NX 完成零件三维建模与数控加工刀具路径规划，编写数控加工程序，利用 UG Post Builder 配置专用机床后处理，输出可执行的 G 代码。

*技能栈：AutoCAD、UG/NX、公差配合、数控编程、模具设计、二级减速器*

---

## 🎓 教育背景

- **河北科技大学** — 机械工程（专业硕士），2024.09 – 至今
  - 研究方向：室内动态场景下多机器人协同路径规划
  - **主修课程**：机器人感知技术、智能传感与控制技术、机器人技术与应用、工业组态与PLC控制、Matlab 软件及工程应用、数值分析、先进制造技术、矩阵论等。
- **安徽工业大学** — 机械设计制造及其自动化（本科）
  - **主修课程**：机械原理、机械设计、三维软件（CATIA/CAD/UG）、机械制造装备设计、数控编程与加工、模具设计、3D 打印、液压与气压传动等。
  - 毕业设计：稻谷翻晒机整体传动装置设计

---

## 📄 论文与专利

- **SCI 二区论文**（第一作者）— 在审
- **软件著作权**：多机通信方向（第二作者，导师第一）— 在审
- **SCI 三区论文**（共同作者）— 已发表
- **实用新型专利**（共同申请人）— 已受理

---

## 💼 实习经历

- **河北建工集团有限责任公司** — 机器人实习工程师（2025.07 – 2025.12）
  - 从零搭建 Linux/ROS 2 环境，基于 Gazebo 搭建单机器人仿真环境并迁移至实物。
  - 集成 slam_toolbox 建图、A* 全局规划、DWA 局部规划与 AMCL 定位，实现室内动态场景自主移动。
- **上海热拓电子科技有限公司** — 来料质检员（2024.07 – 2024.09）
  - 使用游标卡尺、三坐标测量仪、高度仪完成来料尺寸公差与形位公差检测。

---

## 📊 GitHub 统计

![Jing's GitHub stats](https://github-readme-stats.vercel.app/api?username=yj-yr&show_icons=true&theme=default)

---

## 📫 联系方式

- 邮箱：2590135656@qq.com
- GitHub：[github.com/yj-yr](https://github.com/yj-yr)

---

*部分仓库因比赛规则暂设为私有，欢迎面试时交流。*
