# Zenoh

## On the Controller

On Controller:

```bash
zenoh-bridge-ros2dds -l tcp/<ip-of-controller>:<port-of-zenoh>
```

Example:

```bash
zenoh-bridge-ros2dds -l tcp/10.10.45.108:7447 
```

## On the Robot

On robot:

```bash
zenoh-bridge-ros2dds -e tcp/<ip-of-controller>:<port-of-zenoh> -n <namespace>
```

'/n' defines the namespace

Example:

```bash
zenoh-bridge-ros2dds -e tcp/10.10.45.108:7447 -n /rens02
```
