<!-- Skill Icons: https://github.com/tandpfun/skill-icons -->
<h2 align="center">Building robots from simulation to hardware</h2>
<p align="center"><strong>Gxay</strong> · 2028 届测控技术与仪器本科生 · 机器人软件、具身智能与端侧 AI</p>

### Focus

- **机器人软件** · 用 ROS 2 搭建导航、巡检和相机数据链路，在 Gazebo 仿真与 R550 实车上验证。
- **具身智能** · 用 SO-101 和 LeRobot 做双视角示范采集与 ACT 训练，在 MuJoCo 中做策略闭环评测。
- **端侧部署** · 在香橙派 3B 上接入 RKNN 推理、Modbus RTU 和 MQTT，完成网关业务集成。

### Featured Projects

| 项目 | 实现 | 技术 |
| --- | --- | --- |
| [SO-101 双视角抓放](https://github.com/gxay666/so101_pick_place) | 采集 20 条主从臂遥操作示范，记录 ACT 训练与真机试验。[复现入口](https://github.com/gxay666/so101_pick_place#setup) | SO-101 · LeRobot · ACT |
| [ROS 2 差速巡检机器人](https://github.com/gxay666/patrol_robot) | 两点巡检、到点拍照和低电量返航，提供仿真与实车工作空间。 | ROS 2 · Gazebo · R550 |
| [Smart Gateway](https://github.com/gxay666/gateway) | 融合串口设备数据与视觉检测结果，通过 MQTT 上报告警，支持 OTA。 | C/C++ · RKNN · Modbus RTU |
| [SO-101 抓放仿真](https://github.com/gxay666/robot_arm_sim) | 同一抓放任务下评测 ACT、Diffusion Policy 和 SmolVLA。[ACT 演示](https://github.com/gxay666/robot_arm_sim/blob/main/simulations/so101/results/policies/act/evaluations/act-final.mp4) | MuJoCo · LeRobot |

### Learning Notes

[ROS 2](https://github.com/gxay666/ros2_learning) · [RKNN 实验](https://github.com/gxay666/rknn_learning) · [嵌入式 Linux 与端侧 AI](https://github.com/gxay666/embedded-linux-and-edge-ai) · [Gitee 主页](https://gitee.com/gxay)

### Tech Stack

<p><img width="38" alt="Python" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Python-Dark.svg" /> <img width="38" alt="C" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/C.svg" /> <img width="38" alt="C++" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/CPP.svg" /> <img width="38" alt="Linux" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Linux-Dark.svg" /> <img width="38" alt="ROS 2" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/ROS-Dark.svg" /> <img width="38" alt="PyTorch" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/PyTorch-Dark.svg" /></p>
