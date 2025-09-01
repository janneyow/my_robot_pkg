# MY_ROBOT_PKG
A minimal ROS 2 Python template for our lab.
Key ideas:
- Interfaces live in their own package (`my_ros_interfaces`)
- Python nodes live in their own package(s) (`my_ros_python_pkg`), instead of in `scripts`
- Executables are exposed via `setup.py` -> `entry_points`

### Workspace setups (where this repo should live):
- Put this entire repo under a ROS2 workspace's `src/`
    ```bash
    # 0) ROS distro
    source /opt/ros/$ROS_DISTRO/setup.bash       

    # 1) Create workspace and clone this repo into src/
    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws/src
    git clone https://github.com/janneyow/my_robot_pkg.git

    # 2) Build everything (uses symlinks so Python edits don’t need rebuilds)
    cd ~/ros2_ws
    colcon build --symlink-install
    source install/setup.bash                 # re-source in every new terminal
    ```
- Stacking workspaces
    - If you have multiple ROS workspaces and need to stack them, you can source them before this one (e.g. if you have a `xarm_ros` workspace set up and you are setting up this repo in a different workspace, you can source the `xarm_ros` workspace first before this)
        ```bash
        source /opt/ros/$ROS_DISTRO/setup.bash # recommended to put it in .bashrc
        source ~/xarm_ros/install.setup.bash
        soruce ~/ros2_ws/install.setup.bash # this workspace
        ```

## 0. Recommended layout
```
my_robot_pkg/
├── my_ros_interfaces   # .msg / .srv / .action only
│   ├── action
│   │   └── MyCustomAction.action
│   ├── CMakeLists.txt
│   ├── LICENSE
│   ├── msg
│   │   └── MyCustomMsg.msg
│   ├── package.xml
│   └── srv
│       └── MyCustomService.srv
├── my_ros_python_pkg   # ROS2 python packages
│   ├── config
│   │   └── defaults.yaml
│   ├── launch
│   │   └── demo.launch.py
│   ├── LICENSE
│   ├── my_ros_python_pkg
│   │   ├── __init__.py
│   │   ├── my_python_library   # External python library
│   │   │   ├── __init__.py
│   │   │   └── sample_class.py
│   │   ├── my_ros2_node.py
│   │   ├── my_service_client.py
│   │   └── my_service_server.py
│   ├── package.xml
│   ├── resource
│   │   └── my_ros_python_pkg
│   ├── setup.cfg
│   └── setup.py
└── README.md
```

## 1. Creating ROS2 Packages
For ROS2 interfaces package (msg, srv, actions)
```bash
ros2 pkg create <package_name>
```
For ROS2 python package
```bash
ros2 pkg create --build-type ament_python <package_name>
```

## 2. Build and source
```bash
cd ros2_ws

# symlink install avoids re-building every time *.py or config/*.yaml. is changed
colcon build --symlink-install  
# Or building selected packages only
colcon build --packages-select my_ros_interfaces --symlink-install

source install/setup.bash
```
- Note: you will need to rebuild if you change `setup.py` entry_points or `package.xml`

## 3. Adding new Python nodes
1. Create the file under the package module:
    ```bash
    my_ros_python_pkg/my_ros_python_pkg/my_new_node.py
    ```

1. Add a `main()` in that python file
1. Register the executable in `setup.py`:
    ```bash
    entry_points={
        'console_scripts': [
            # ...existing entries
            'my_new_node = my_ros_python_pkg.my_new_node:main',
        ],
    }
    ```

1. Build and run
    ```bash
    colcon build --symlink-install 
    source install/setup.bash
    ros2 run my_ros_python_pkg my_new_node
    ```

## 4. Adding a new message/service/action
1. Create new files
1. Update `CMakeLists.txt` under `rosidl_generate_interfaces`
1. If you are using other packages, eg `sensor_msgs`, update `package.xml` and `CMakeLists.txt`
1. Rebuild interfaces and re-source
    ```bash
    colcon build --packages-select my_ros_interfaces --cmake-clean-cache
    source install/setup.bash
    ros2 interface show <your_new_msg/srv/action>
    ```
1. Using in other packages
    - Import type, eg `from my_ros_interfaces.srv import MyCustomService.srv`
    - Add runtime deps to the consumer `package.xml`
        ```bash
        <exec_depend>my_ros_interfaces</exec_depend>
        ```
    - Build the consumer package again 

## 5. Launch and parameters
1. You can add parameters to `config/your_params.yaml`
2. Include the config file in a launch file
3. Install via setup.py

## 6. Styles and conventions
- Interfaces in their own packages, no nodes in interfaces package.
- Python packages:
    - No `scripts/` folder, put code under module, expose via `entry_points`
    - Each node file should provide a `main()` entry point.
- `package.xml` hols ROS deps, `setup.py` holds PyPI deps
- Add simple `launch` and `YAML` for parameterized nodes.

