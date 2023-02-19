# 在Linux上的Ros仿真系统搭建
-----
很可惜，对于目前的ubuntu22.04系统来说，安装出现bug
以下是在Ubuntu上搭建ROS仿真平台的步骤：

## 安装ROS
首先，需要安装ROS，可以根据官方文档进行安装。

## 安装仿真包
在终端中输入以下命令安装仿真包：

`sudo apt-get install ros-melodic-gazebo-ros-pkgs ros-melodic-gazebo-ros-control`

这将安装Gazebo仿真软件和ROS控制器，这些控制器可以将ROS和Gazebo集成起来。

## 创建ROS工作空间
在终端中输入以下命令创建ROS工作空间：

`mkdir -p ~/catkin_ws/src`

`cd ~/catkin_ws/`

`catkin_make`

## 安装仿真模型和控制器
在终端中输入以下命令安装一些常用的仿真模型和控制器：

`sudo apt-get install ros-melodic-ros-control ros-melodic-ros-controllers ros-melodic-gazebo-plugins`

## 获取仿真模型
在终端中输入以下命令，获取Turtlebot3仿真模型：

`cd ~/catkin_ws/src/`

`git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git`

## 构建仿真模型
在终端中输入以下命令，构建仿真模型：

`cd ~/catkin_ws/`

`catkin_make`

## 启动仿真环境
在终端中输入以下命令启动Gazebo仿真环境：

`roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch`

这将启动一个空白的Gazebo世界。

## 启动控制器
在另一个终端中输入以下命令启动Turtlebot3控制器：

`roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

这将启动一个控制器，允许您通过键盘控制仿真机器人。

现在，您已经成功在Ubuntu上搭建了ROS仿真平台。您可以使用各种ROS和Gazebo功能来创建自己的仿真环境和机器人。