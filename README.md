# Multithreaded Deep Packet Inspection (DPI) Engine

## Overview

A C++ based multithreaded Deep Packet Inspection (DPI) engine for analyzing network traffic from PCAP files.

## Features

- Multithreaded packet processing
- Ethernet, IPv4, TCP and UDP parsing
- TLS SNI extraction
- Connection tracking
- Application classification
- Rule-based filtering

## Technologies

- C++
- Multithreading
- Computer Networks
- Operating Systems

## Project Architecture

Reader Thread
→ Load Balancer Threads
→ Fast Path Threads
→ Output Thread

## Future Improvements

- Live packet capture
- Traffic analytics dashboard
- Threat detection
- TLS fingerprinting
