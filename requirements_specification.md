# Requirements Specification
## CDE2310 – Fundamentals of Systems Design
### Autonomous Mobile Robot (AMR) – Warehouse Intralogistics Mission
**Version:** 1.0  
**Date:** April 2026  
**Status:** Draft

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for the Autonomous Mobile Robot (AMR) system developed for the CDE2310 AY25-26 final mission. The system must autonomously navigate a simulated warehouse maze, detect landmarks, and deliver payloads to multiple stations.

### 1.2 Scope
The system comprises a TurtleBot3 Burger robot platform, a Raspberry Pi Camera V2 (8MP), custom payload delivery mechanisms, ROS 2 software stack, and up to 6 physical arena markers. The robot must operate fully autonomously once the mission starts with no manual intervention permitted.

### 1.3 Definitions

| Term | Definition |
|------|------------|
| AMR | Autonomous Mobile Robot |
| Station A | Static payload delivery zone identified by a fixed marker |
| Station B | Dynamic payload delivery zone on a motorised linear rail |
| Station C | Lift lobby for bonus objective |
| Station D | Level 2 final delivery point for bonus objective |
| FAT | Factory Acceptance Test |
| SLAM | Simultaneous Localisation and Mapping |
| PPB | Ping Pong Ball (payload unit) |
| TA | Teaching Assistant (mission examiner) |

---

## 1.4 Priority Scale

All requirements are assigned a priority level using the following scale:

| Priority | Label | Description |
|----------|-------|-------------|
| P1 | Critical | Absolute must — mission cannot proceed without this. Failure = mission failure. |
| P2 | High | Core requirement for successful scoring. Must be achieved for a passing result. |
| P3 | Medium | Improves performance or score but is not strictly required for basic mission completion. |
| P4 | Low | Bonus objectives or enhancements. Adds points but failure has no negative impact. |
| C | C – Constraint | A fixed rule imposed by the mission brief. Not negotiable — must be complied with. |

---

## 2. Overall System Description

The system simulates a real-world warehouse AMR workflow. The robot must autonomously leave the start zone, map an unknown maze, detect fiducial markers, and deliver 3 ping pong balls each to Station A and Station B. A bonus objective exists for lift navigation to Station D.

---

## 3. Functional Requirements

### 3.1 Navigation Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NAV-01 | The robot shall autonomously leave the start zone without manual teleoperation once the mission begins. | P1 – Critical |
| NAV-02 | The robot shall navigate a randomised maze environment without prior knowledge of the layout. | P1 – Critical |
| NAV-03 | The robot shall perform autonomous SLAM to build and close a map of the maze. | P1 – Critical |
| NAV-04 | The robot shall not use line-following as its primary navigation strategy. | P1 – Critical |
| NAV-05 | The robot shall autonomously seek unmapped regions to achieve full map closure. | P1 – Critical |
| NAV-06 | The robot shall navigate from the start zone to Station A. | P1 – Critical |
| NAV-07 | The robot shall navigate from Station A to Station B (or reverse sequence is permitted). | P1 – Critical |
| NAV-08 | The robot shall navigate to the Lift Lobby (Station C) using land-based markers. | P4 – Low |
| NAV-09 | The robot shall exit the lift at Level 2 and navigate to Station D. | P4 – Low |

### 3.2 Landmark Detection Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| LMK-01 | The robot shall detect fiducial markers (QR code, ArUco, or RFID) placed in the arena. | P1 – Critical |
| LMK-02 | The robot shall identify and distinguish between Station A and Station B markers. | P1 – Critical |
| LMK-03 | The robot shall detect the Lift Lobby (Station C) marker. | P4 – Low |
| LMK-04 | The team may place a maximum of 6 markers in the arena, with no more than 2 per delivery zone. | C – Constraint |
| LMK-05 | All placed markers must be installed and removed within the 25-minute mission time. | C – Constraint |
| LMK-06 | Markers must not leave any mark, stain, or damage on any arena element. | C – Constraint |

### 3.3 Payload Delivery – Station A (Static)

| ID | Requirement | Priority |
|----|-------------|----------|
| STA-01 | The robot shall detect the static marker at Station A and align itself within the docking tolerance. | P1 – Critical |
| STA-02 | The robot shall deliver all 3 ping pong balls into the Station A receptacle. | P1 – Critical |
| STA-03 | The robot shall deliver ping pong balls in a team-specific timed delay sequence (to be released in Week 7). | P1 – Critical |
| STA-04 | All 3 ping pong balls must remain within the receptacle after delivery. | P1 – Critical |
| STA-05 | The robot may retry the delivery sequence if an error occurs; each retry incurs a time penalty. | P3 – Medium |

### 3.4 Payload Delivery – Station B (Dynamic)

| ID | Requirement | Priority |
|----|-------------|----------|
| STB-01 | The robot shall detect and identify the moving target's marker at Station B. | P1 – Critical |
| STB-02 | The robot shall track the oscillating platform's motion profile. | P1 – Critical |
| STB-03 | The robot shall time its docking and execute payload delivery of 3 ping pong balls onto the moving platform. | P1 – Critical |
| STB-04 | The platform will begin moving only when the team gives the start signal. | C – Constraint |
| STB-05 | The robot may retry the delivery if errors occur; each retry reflects reduced operational efficiency. | P3 – Medium |

### 3.5 Bonus – Lift Navigation (Station C & D)

| ID | Requirement | Priority |
|----|-------------|----------|
| BON-01 | The robot shall navigate to the Lift Lobby (Station C) using land-based markers. | P4 – Low |
| BON-02 | The robot shall initiate an API call to summon the lift upon detecting the lobby marker. | P4 – Low |
| BON-03 | The robot shall enter the lift safely once lift arrival is confirmed. | P4 – Low |
| BON-04 | The robot shall emit the appropriate API command to travel to Level 2. | P4 – Low |
| BON-05 | The robot shall exit the lift at Level 2 and navigate to Station D for final payload delivery. | P4 – Low |
| BON-06 | Failure in this phase must not impact the primary mission score. | C – Constraint |

### 3.6 Software & ROS 2 Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| SW-01 | The entire robot operation shall be launchable via a single `ros2 launch` file. | P2 – High |
| SW-02 | The system shall support ROSBAG recording of mission data. | P4 – Low |
| SW-03 | The RViz map shall be screen-recorded for all mission attempts, regardless of map completion outcome. | P1 – Critical |
| SW-04 | The software shall not require manual operator intervention once the mission has started. | P1 – Critical |

---

## 4. Non-Functional Requirements

| ID | Requirement | Category |
|----|-------------|----------|
| NF-01 | The entire mission including setup and cleanup must be completed within 25 minutes. | Performance |
| NF-02 | The robot platform must be a TurtleBot3 Burger with the provided Raspberry Pi Camera V2 (8MP). | C – Constraint |
| NF-03 | The system must be operable by any person using the User Manual alone, without assistance from the team during the mission. | Usability |
| NF-04 | The robot must not physically damage the arena walls, elements, or other components. | Safety |
| NF-05 | The robot must cease operation and return to the start line cleanly if the TA intervenes. | Safety |
| NF-06 | All documentation must be version-controlled following SemVer (MAJOR.MINOR.PATCH) on GitHub. | Documentation |
| NF-07 | Any AI-generated content in documentation must be human-verified and attributed in commit messages. | Documentation |

---

## 5. Mission Operational Constraints

| ID | C – Constraint |
|----|------------|
| OC-01 | All members except ONE designated operator must remain behind the checking table for mission time to start. |
| OC-02 | Mission time starts when the operator requests it, or when the robot moves off the start line — whichever comes first. |
| OC-03 | Any interruption to the system or terminal by anyone (including TA intervention) ends the current mission attempt. |
| OC-04 | The team may re-attempt the mission as many times as desired within the 25-minute time limit. |
| OC-05 | At the 14-minute mark, the team may forfeit competitive scoring and attempt partial scoring from the delivery zones directly. |
| OC-06 | The User Manual (max 5 pages, printed) must pass TA inspection before the mission is allowed to begin. |

---

## 6. Scoring Requirements

| ID | Requirement |
|----|-------------|
| SC-01 | The system shall be capable of achieving full map closure for competitive timing scoring. |
| SC-02 | The system shall complete Station A delivery to qualify for mission achievement scoring. |
| SC-03 | The system shall complete Station B delivery to maximise mission achievement score. |
| SC-04 | Mission achievement scoring takes precedence over time-based competitive scoring. |
| SC-05 | The final score shall reflect the best attempt across multiple mission tries. |

---

## 7. Traceability Summary

| Mission Objective | Related Requirements |
|-------------------|----------------------|
| Autonomous navigation & mapping | NAV-01 to NAV-05, SW-03 |
| Station A delivery | NAV-06, LMK-01, LMK-02, STA-01 to STA-05 |
| Station B delivery | NAV-07, LMK-01, LMK-02, STB-01 to STB-05 |
| Bonus – Lift & Station D | NAV-08, NAV-09, LMK-03, BON-01 to BON-06 |
| Operational compliance | OC-01 to OC-06, NF-01 to NF-07 |
| Scoring | SC-01 to SC-05 |

---

*End of Requirements Specification — v1.0*
