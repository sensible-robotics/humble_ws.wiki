Assuming you are in Docker, you run the following 2 commands in different terminals:

1. Launch Tiago: 

```
ros2 launch robots_config tiago_config.launch.py
```

2. Launch IK test: 

```
ros2 launch jose jose_markers.launch.py
```


Remember that each terminal can be started with:

```
docker exec -it sandbox_container bash
```

and then sourced with:

```
cd src/sandbox_ws
source install/setup.bash`
```

where **sandbox_container** is the name of your currently docker container (replace as needed)