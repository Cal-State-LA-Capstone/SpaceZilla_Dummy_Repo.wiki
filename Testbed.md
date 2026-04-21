## Overview
<!-- Purpose of the testbed -->
The testbed provides an accessible simulation environment for testing SpaceZilla functionalities within different predefined scenarios. Through the testbed, we can showcase the behavior of SpaceZilla and its accuracy to our expected outcomes, ensuring that our application meets the quality standards for a file transfer protocol deployed within a high-latency, delay-prone network. Configuration, management, and maintenance over the testbed and its components/sub-components are handled by a corresponding testbed sub-team, of whom concurrently oversee the integration pipeline automation (DevOps Workflow) regarding feature development.

Our testbed architecture follows similarly to that of last year's project, SMTP Gatewaying Across Delay Tolerant Networks (2024-2025), where each of the Raspberry PI boards act as an active/inactive node within a delay-tolerant network with the purpose of representing a typical network that utilize LEO (Low Earth Orbit) and MEO (Medium Earth Orbit) to establish connections to deployed spacecraft and prospective Lunar/Martian endpoints. Due to the conditions that are commonly found within deep-space transmission, the testbed is designed to simulate high latency times and packet loss. The Raspberry PI cluster has ION (Interplanetary Overlay Network) installed through PyION as well as CFDP (CCSDS Fila Transfer Protocol) to accomodata the dependencies that SpaceZilla is reliant on.

The testbed itself is comprised of a physical cluster of **4 Raspberry PI 5** boards, **1 NetGear GS3960** switch, and **1 GL.iNet Slate 7 (GL-BE3600)** router. 
- Each Raspberry PI board uses **Ubuntu 24.04.02 LTS** as its operating system.
- The NetGear Switch provides link capabilities to establish a working layer 2 interconnection structure.
- The Gl.iNet router provides routing capabilities to allow external secured network access for each node.

Testbed Specifications:
- Raspberry PI 5 (x4)
- NetGear GS3960
- GL.iNet Slate 7 (GL-BE3600)
- Long RJ45 Ethernet Patch Cable
- Short RJ45 Ethernet Patch Cable (x4)
- USB-A to USB-C Cable (x4)
- Power Cable for swtich 
- Power Cable for router
- Monitor 
- Keyboard
- Mouse
- PLA Filament Network Rack Frame
- PLA Filament Raspberry PI 5 Rack Mount
- PLA Filament NetGear GS3960 Rack Mount
- PLA Filament Gl.iNet Slate 7 Rack Mount

## Local Testbed Setup
<!-- How to run ION locally for testing -->

## JPL Testbed
<!-- How to connect to or simulate JPL testbed -->

## Test Scenarios
<!-- List of test cases -->

## Expected Outputs
<!-- What correct behavior looks like -->

## Testbed Specifications
- Raspberry PI 5 (x4)
- NetGear GS3960
- GL.iNet Slate 7 (GL-BE3600)
- Long RJ45 Ethernet Patch Cable
- Short RJ45 Ethernet Patch Cable (x4)
- USB-A to USB-C Cable (x4)
- Power Cable for swtich 
- Power Cable for router
- Monitor 
- Keyboard
- Mouse
- PLA Filament Network Rack Frame
- PLA Filament Raspberry PI 5 Rack Mount
- PLA Filament NetGear GS3960 Rack Mount
- PLA Filament Gl.iNet Slate 7 Rack Mount