# Network System Monitor

A Linux command-line application written in **C++** for monitoring TCP and UDP network connections.

## Features

- Inspect active TCP connections and their states.
- Inspect UDP sockets.
- Filter connections by protocol, port, and connection state.
- Sort connection entries by local address, process ID, or state.
- Display connection statistics grouped by protocol and state.
- Associate sockets with process IDs and process names where permissions and system information allow.
- Trace socket inodes through process file descriptors.

## Technology Stack

- C++
- Linux
- `/proc` filesystem
- TCP and UDP networking concepts

## Requirements

- Linux
- A C++11-compatible compiler (GCC recommended)
- Access to the relevant `/proc` entries; additional permissions may be required to inspect processes owned by other users.

## Build

The repository contains a `Makefile` and separates declarations and implementation into `include/` and `src/`.

Build using the repository's Makefile:

```bash
git clone https://github.com/JFKDAS342/network-system.git
cd network-system
make
```

Run the executable produced by the Makefile. The exact executable name depends on the current Makefile configuration.

## Implementation Notes

The application reads Linux networking information from `/proc` and resolves socket inode references against process file descriptors. Results can vary depending on kernel version and user permissions.

## Purpose

This project demonstrates Linux-specific system programming, process inspection, network connection monitoring, and working with TCP/UDP socket metadata.

## Author

[JFKDAS342](https://github.com/JFKDAS342)
