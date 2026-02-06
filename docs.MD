# LDROBOT LiDAR SDK Documentation

## Overview

This project is a Linux application for interfacing with LDROBOT LiDAR sensors. It provides a driver and two example applications: a simple demonstration and a pressure test. The SDK is designed to work with various LDROBOT LiDAR models, including the LD06, LD19, STL06P, STL27L, and STL26. It supports both serial and TCP client communication.

## Project Structure

The project is organized into the following main components:

*   `ldlidar_driver/`: This directory (located outside of the `linux_app` directory) contains the core driver for the LDROBOT LiDAR sensors. It handles the low-level communication, data parsing, and filtering.
*   `linux_app/`: This directory contains the Linux-specific application code.
    *   `src/`: This directory contains the source code for the two example applications.
        *   `linux_demo/demo.cpp`: A demonstration program that connects to the LiDAR, reads data, and prints it to the console.
        *   `pressure_test/demo.cpp`: A pressure test program that repeatedly connects to and disconnects from the LiDAR to test the driver's stability.
    *   `CMakeLists.txt`: The CMake build script that defines how the project is compiled. It creates two executables: `ldlidar_stl` (from `linux_demo`) and `pressure_test`.
    *   `auto_build.sh`: A shell script that simplifies the build process.
    *   `clean_build.sh`: A shell script that cleans the build and log files.
    *   `start_node.sh`: An interactive shell script that helps you run the `ldlidar_stl` application.
    *   `readme.md`: The original readme file with basic instructions.

## Building the Project

The project uses CMake for building. The provided `auto_build.sh` script simplifies the process.

1.  **Open a terminal** in the `linux_app` directory.
2.  **Run the build script:**
    ```bash
    ./auto_build.sh
    ```
This will create a `build` directory, configure the project for a debug build, and compile the code. The executables (`ldlidar_stl` and `pressure_test`) will be located in the `build` directory.

To clean the build files, you can run:
```bash
./clean_build.sh
```

## Running the Applications

### `ldlidar_stl` (Linux Demo)

The `ldlidar_stl` application is the main demonstration program. You can run it using the interactive `start_node.sh` script or by executing the binary directly.

#### Using the `start_node.sh` script (recommended)

1.  **Run the script:**
    ```bash
    ./start_node.sh
    ```
2.  **Follow the prompts:** The script will ask you for the product type, communication mode (serial or network), and the necessary details (serial port or IP address and port).

The script will then run the `ldlidar_stl` application with the correct parameters and save the output to a log file in the `log` directory.

#### Running the executable directly

You can also run the `ldlidar_stl` executable from the `build` directory with command-line arguments.

**For serial communication:**
```bash
./build/ldlidar_stl <product_name> serialcom <serial_port>
```
**Example:**
```bash
./build/ldlidar_stl LD06 serialcom /dev/ttyUSB0
```

**For network communication (TCP client):**
```bash
./build/ldlidar_stl <product_name> networkcom_tcpclient <server_ip> <server_port>
```
**Example:**
```bash
./build/ldlidar_stl LD06 networkcom_tcpclient 192.168.1.200 2000
```

### `pressure_test`

The `pressure_test` application is used for stability testing. It takes the same command-line arguments as `ldlidar_stl`.

**Example (serial communication):**
```bash
./build/pressure_test LD06 serialcom /dev/ttyUSB0
```

This will repeatedly connect to, read from, and disconnect from the LiDAR.

## How it Works

The core of the project is the `ldlidar::LDLidarDriver` class, which is defined in the `ldlidar_driver` directory. This class provides the main interface for interacting with the LiDAR sensors.

### `ldlidar_stl` (Linux Demo)

The `linux_demo/demo.cpp` file demonstrates the basic usage of the `ldlidar::LDLidarDriver` class. Here's a breakdown of the key steps:

1.  **Instantiate the driver:**
    ```cpp
    ldlidar::LDLidarDriver* node = new ldlidar::LDLidarDriver();
    ```
2.  **Register a timestamp function:** The driver requires a function to get the current system timestamp.
    ```cpp
    node->RegisterGetTimestampFunctional(std::bind(&GetSystemTimeStamp));
    ```
3.  **Enable filtering:** The driver includes a filtering algorithm that can be enabled or disabled.
    ```cpp
    node->EnableFilterAlgorithnmProcess(true);
    ```
4.  **Start the driver:** The `Start()` method initializes the connection to the LiDAR. It takes the LiDAR type, communication parameters, and communication mode as arguments.
    ```cpp
    node->Start(type_name, port_name, serial_baudrate, ldlidar::COMM_SERIAL_MODE);
    ```
5.  **Wait for connection:** The `WaitLidarCommConnect()` method blocks until the LiDAR is successfully connected.
    ```cpp
    node->WaitLidarCommConnect(3000);
    ```
6.  **Get laser scan data:** The `GetLaserScanData()` method retrieves the latest laser scan data from the LiDAR. It returns a `LidarStatus` enum that indicates the status of the data.
    ```cpp
    ldlidar::Points2D laser_scan_points;
    ldlidar::LidarStatus status = node->GetLaserScanData(laser_scan_points, 1500);
    ```
7.  **Process data:** If the status is `NORMAL`, the `laser_scan_points` vector will contain the laser scan data. Each point has an angle, distance, and intensity.
8.  **Stop the driver:** The `Stop()` method disconnects from the LiDAR and cleans up the resources.
    ```cpp
    node->Stop();
    ```

### `pressure_test`

The `pressure_test/demo.cpp` file is designed to test the reliability of the driver. It has a `run_lidar_node` function that is very similar to the `main` function in the `linux_demo`. The key difference is that the `main` function in the pressure test calls `run_lidar_node` in a loop, effectively creating and destroying the `LDLidarDriver` object and its connection to the LiDAR thousands of times. This helps to ensure that the driver is stable and does not have any memory leaks.

## Using as an SDK in a Robotics Project

The core of this project, the `ldlidar_driver`, can be easily integrated into a larger robotics project as a software development kit (SDK). This section outlines the key steps and components for such integration.

### Core Driver Library

The `ldlidar_driver` is a standalone library responsible for communicating with the LDROBOT LiDAR sensors, parsing their data, and providing it in a usable format. When integrating, you will primarily link against this library.

**Key Class:** `ldlidar::LDLidarDriver`

This class is the central interface for all LiDAR operations.

### Integration Steps

1.  **Include Header Files:**
    You will need to include the necessary header files from the `ldlidar_driver/include` directory in your project. These include:
    *   `ldlidar_driver.h` (core driver)
    *   Headers from `core/`, `dataprocess/`, `filter/`, `logger/`, `networkcom/`, `serialcom/` as needed.

2.  **Initialize the Driver:**
    Create an instance of `ldlidar::LDLidarDriver`.
    ```cpp
    #include "ldlidar_driver.h"
    #include <iostream>
    #include <chrono>
    #include <functional> // For std::bind

    // Example timestamp function - crucial for driver operation
    uint64_t GetSystemTimeStamp() {
      std::chrono::time_point<std::chrono::system_clock, std::chrono::nanoseconds> tp =
        std::chrono::time_point_cast<std::chrono::nanoseconds>(std::chrono::system_clock::now());
      auto tmp = std::chrono::duration_cast<std::chrono::nanoseconds>(tp.time_since_epoch());
      return ((uint64_t)tmp.count());
    }

    // In your main application or a dedicated LiDAR manager class:
    ldlidar::LDLidarDriver* lidar = new ldlidar::LDLidarDriver();
    lidar->RegisterGetTimestampFunctional(std::bind(&GetSystemTimeStamp));
    lidar->EnableFilterAlgorithnmProcess(true); // Enable built-in data filtering
    ```

3.  **Start Communication:**
    Choose your communication mode (serial or network) and provide the necessary parameters.

    **Serial Communication:**
    ```cpp
    std::string port_name = "/dev/ttyUSB0"; // Or other serial port
    uint32_t serial_baudrate = 230400; // Common baud rate for LDROBOT lidars
    ldlidar::LDType lidar_type = ldlidar::LDType::LD_06; // Specify your LiDAR model

    if (!lidar->Start(lidar_type, port_name, serial_baudrate, ldlidar::COMM_SERIAL_MODE)) {
        std::cerr << "Failed to start serial communication." << std::endl;
        // Handle error
    }
    ```

    **Network (TCP Client) Communication:**
    ```cpp
    const char* server_ip = "192.168.1.200"; // LiDAR server IP
    const char* server_port = "2000";       // LiDAR server port
    ldlidar::LDType lidar_type = ldlidar::LDType::LD_06; // Specify your LiDAR model

    if (!lidar->Start(lidar_type, server_ip, server_port, ldlidar::COMM_TCP_CLIENT_MODE)) {
        std::cerr << "Failed to start network communication." << std::endl;
        // Handle error
    }
    ```

4.  **Wait for Connection:**
    It's good practice to wait for the LiDAR communication to stabilize.
    ```cpp
    if (!lidar->WaitLidarCommConnect(3000)) { // Timeout in milliseconds
        std::cerr << "LiDAR communication did not become normal." << std::endl;
        // Handle error
    }
    ```

5.  **Obtain Laser Scan Data:**
    In your main loop or a dedicated data acquisition thread, periodically call `GetLaserScanData()`.

    ```cpp
    ldlidar::Points2D laser_scan_points; // Vector of Point2D structures
    double lidar_spin_freq;

    // Inside your main loop or data thread:
    ldlidar::LidarStatus status = lidar->GetLaserScanData(laser_scan_points, 1500); // Timeout for data reception

    if (status == ldlidar::LidarStatus::NORMAL) {
        if (lidar->GetLidarSpinFreq(lidar_spin_freq)) {
            // Process lidar_spin_freq if needed
            // std::cout << "LiDAR Speed (Hz): " << lidar_spin_freq << std::endl;
        }

        // Iterate through the scan points
        for (const auto& point : laser_scan_points) {
            // Valuable information:
            // point.stamp      : Timestamp of the data point (nanoseconds)
            // point.angle      : Angle in degrees (0.0 to 360.0)
            // point.distance   : Distance in millimeters
            // point.intensity  : Signal intensity

            // Example: Print some data
            // std::cout << "Angle: " << point.angle
            //           << ", Distance: " << point.distance
            //           << ", Intensity: " << point.intensity << std::endl;

            // Integrate with your robotics framework (e.g., populate a ROS LaserScan message)
        }
    } else {
        std::cerr << "LiDAR data acquisition error or timeout: " << static_cast<int>(status) << std::endl;
        // Handle specific error statuses (ERROR, DATA_TIME_OUT)
        if (status == ldlidar::LidarStatus::ERROR || status == ldlidar::LidarStatus::DATA_TIME_OUT) {
            lidar->Stop(); // Stop and potentially try to restart or log critical error
        }
    }
    ```

6.  **Data Structure (`ldlidar::Point2D`):**
    Each point in the `laser_scan_points` vector is of type `ldlidar::Point2D`, which contains the following members:
    *   `uint64_t stamp`: The timestamp of the measurement in nanoseconds. This is critical for synchronizing LiDAR data with other sensor readings (IMU, odometry).
    *   `float angle`: The measured angle of the point in degrees, ranging from 0.0 to 360.0. This is essential for reconstructing the 2D scan.
    *   `uint16_t distance`: The measured distance to the object in millimeters. This is the primary measurement for obstacle detection and mapping.
    *   `uint16_t intensity`: The signal intensity of the reflected laser. This can be useful for differentiating between object types or detecting reflective surfaces.

7.  **Shutdown:**
    When your application no longer needs LiDAR data, ensure proper shutdown.
    ```cpp
    lidar->Stop();
    delete lidar;
    lidar = nullptr;
    ```

### CMake Integration Example

To integrate the `ldlidar_driver` into your project's CMake build system, you would typically add something like this to your `CMakeLists.txt`:

```cmake
# Add the directory containing the ldlidar_driver source files
# Adjust the path to where ldlidar_driver is located relative to your project
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver)

# If ldlidar_driver is built as a library (e.g., ldlidar_driver_lib)
# find_package(ldlidar_driver_lib CONFIG REQUIRED) # If installed

# Your project executable
add_executable(my_robot_node src/my_robot_node.cpp)

# Link your executable against the ldlidar_driver library and pthread
target_link_libraries(my_robot_node
    PRIVATE
        ldlidar_driver # Assuming ldlidar_driver is built as a target in add_subdirectory
        pthread
)

# Specify include directories for ldlidar_driver headers
target_include_directories(my_robot_node
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/core
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/dataprocess
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/filter
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/logger
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/networkcom
        ${CMAKE_CURRENT_SOURCE_DIR}/../ldlidar_driver/include/serialcom
)
```

This will make the `ldlidar_driver` library available for linking and its header files accessible during compilation.
