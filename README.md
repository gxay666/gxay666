<!-- Header: https://github.com/kyechan99/capsule-render | Icons: https://github.com/tandpfun/skill-icons -->
<p align="center">
  <img width="100%" alt="Gxay · Robotics and Edge AI" src="https://capsule-render.vercel.app/api?type=rounded&amp;color=0:0B1220,100:115E59&amp;height=172&amp;text=Gxay&amp;fontSize=54&amp;fontAlignY=38&amp;fontColor=FFFFFF&amp;desc=Robotics%20and%20Edge%20AI&amp;descAlignY=69&amp;descSize=19" />
</p>

我在做 **ROS 2 机器人软件、SO-101 具身智能实验和嵌入式端侧部署**。测控技术与仪器本科在读，2028 届。

[真机与仿真](#projects) · [技术栈与学习记录](#toolkit) · [Gitee 主页](https://gitee.com/gxay)

<a id="projects"></a>

## 代表项目

### [SO-101 双视角抓放](https://github.com/gxay666/so101_pick_place)

**SO-101 · LeRobot · ACT**  
用主从臂遥操作录制顶视和腕部视频，采集 20 条示范，再训练 ACT。仓库包含自测脚本、LeRobot 补丁和真机试验记录。

[安装与自测](https://github.com/gxay666/so101_pick_place#setup) · [设备与录制](https://github.com/gxay666/so101_pick_place#record) · [训练与评估](https://github.com/gxay666/so101_pick_place#train)

### [ROS 2 差速巡检机器人](https://github.com/gxay666/patrol_robot)

**ROS 2 Humble · Gazebo · Wheeltec R550**  
在两个地点间循环巡检，到点停车拍照，低电量时取消当前任务并返航。仿真和实车各有独立的 ROS 2 工作空间。

[Gazebo 仿真](https://github.com/gxay666/patrol_robot/tree/main/simulation) · [实车部署](https://github.com/gxay666/patrol_robot/tree/main/real_robot)

### [Smart Gateway 边缘 AI 网关](https://github.com/gxay666/gateway)

**C/C++ · RK3566 NPU · Modbus RTU · MQTT**  
在香橙派 3B 上融合串口设备数据和摄像头检测结果，经 MQTT 上报判定。项目包含 systemd 部署、进程守护、规则下发和 OTA 升级。

[系统与构建说明](https://github.com/gxay666/gateway#readme) · [部署文件](https://github.com/gxay666/gateway/tree/main/Init)

### [SO-101 抓放仿真](https://github.com/gxay666/robot_arm_sim)

**MuJoCo · LeRobot · 模仿学习**  
用逆运动学专家生成抓放示范，在同一任务中对 ACT、Diffusion Policy 和 SmolVLA 做闭环评测。

[ACT 仿真演示](https://github.com/gxay666/robot_arm_sim/blob/main/simulations/so101/results/policies/act/evaluations/act-final.mp4) · [运行与评测入口](https://github.com/gxay666/robot_arm_sim#readme) · [仿真代码](https://github.com/gxay666/robot_arm_sim/tree/main/simulations)

<a id="toolkit"></a>

## 技术栈与学习记录

<p><img width="38" alt="Python" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Python-Dark.svg" /> <img width="38" alt="C" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/C.svg" /> <img width="38" alt="C++" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/CPP.svg" /> <img width="38" alt="Linux" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Linux-Dark.svg" /> <img width="38" alt="ROS 2" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/ROS-Dark.svg" /> <img width="38" alt="PyTorch" src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/PyTorch-Dark.svg" /></p>

[ROS 2 学习记录](https://github.com/gxay666/ros2_learning) · [RKNN 实验](https://github.com/gxay666/rknn_learning) · [嵌入式 Linux 与端侧 AI](https://github.com/gxay666/embedded-linux-and-edge-ai)
