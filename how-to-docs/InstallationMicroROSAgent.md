# MicroROS Agent

## Build Micro ROS agent

See: https://github.com/micro-ROS/micro-ROS-Agent/tree/jazzy
See: https://micro.ros.org/docs/concepts/build_system/
See: https://micro.ros.org/docs/tutorials/core/first_application_linux/


```
mkdir -p ~/micro_ros_agent_ws/src
cd ~/micro_ros_agent_ws/src

git clone -b jazzy git@github.com:micro-ROS/micro-ROS-Agent.git
git clone -b jazzy git@github.com:micro-ROS/micro_ros_msgs.git

cd ..

colcon build

```

## Run the micro_ros_agent

```
source ~/micro_ros_agent_ws/install/setup.bash
```

Using ethernet (cable or Wifi):
```
ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888 -v6
```

Using serial:

```
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -v6
```


## If agent doesn't work?
See: https://hub.docker.com/r/microros/micro-ros-agent

[Install Docker](Install_docker.md)

Start agent:
```
docker run -it --rm --net=host microros/micro-ros-agent:jazzy udp4 -p 8888
```

Or

```
docker run -it --rm microros/micro-ros-agent:jazzy serial --dev /dev/ttyUSB0 -b 921600 -v4
```