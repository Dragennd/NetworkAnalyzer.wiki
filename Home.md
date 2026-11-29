## Overview
The Network Analyzer is a network monitoring and troubleshooting tool built in C# with cross-platform support for Windows and Linux. It downloads as a single executable for quick launch on any computer, while maintaining portability.

The application currently consists of two major features - the Latency Monitor and the IP Scanner - with others planned for future versions. Along with this, it can also generate reports for the two main features to allow for easy sharing of the results.

## Purpose
The Network Analyzer is useful for monitoring for issues with packet loss and abnormal connection latency with the Latency Monitor. It also is useful with scanning network subnets with the IP Scanner in an attempt to locate endpoint devices and any active ports on located devices.

> [!NOTE]
> This Wiki is here to provide a overview of the application's functionality as well as tips and tricks for using it. It likely won't go into great depth regarding the code behind the application, but may reference certain technologies in the process of providing said overview.
>  
> Please submit any bugs or feature requests using the [Issue](https://github.com/Dragennd/NetworkAnalyzer/issues) page.

## First Run on Linux Systems
[![PKEXEC Prompt](https://github.com/user-attachments/assets/32856c1b-bb12-4b12-944a-618e9648514d)]

When you go to launch the executable for the Network Analyzer on Linux, the Network Analyzer checks to ensure it will be able to open sockets on the system for use with the Latency Monitor. If it finds that it lacks the required permissions, it will prompted for permission before allowing access to the Network Analyzer. The changes applied by this functionality are `sudo setcap cap_net_raw+ep`.

The prompt uses pkexec, on systems that support it, and provides a textbox to copy the necessary command to run in the terminal using `sudo` on systems that don't have pkexec available.