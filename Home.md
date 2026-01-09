## Overview
The Network Analyzer is a network monitoring and troubleshooting tool built in C# for use with the Windows Operating System. It downloads as a single EXE for quick launch on any computer, while maintaining portability.

The application currently consists of two major features - the Latency Monitor and the IP Scanner - with others planned for future versions. Along with this, it can also generate reports for the two main features to allow for easy sharing of the results.

## Purpose
The Network Analyzer is useful for monitoring for issues with packet loss and abnormal connection latency with the Latency Monitor. It also is useful with scanning network subnets with the IP Scanner in an attempt to locate devices on them and, if enabled on the devices, connect to them via SSH, RDP or SMB.

> [!NOTE]
> This Wiki is here to provide a overview of the application's functionality as well as tips and tricks for using it. It likely won't go into great depth regarding the code behind the application, but may reference certain technologies in the process of providing said overview.
>  
> If additional detail is needed, please submit an [Issue](https://github.com/Dragennd/NetworkAnalyzer/issues).