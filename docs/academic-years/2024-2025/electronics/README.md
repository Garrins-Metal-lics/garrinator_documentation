# Electronics Department - 2024-2025 Season

> **Department Lead:** [Electronics Lead Name]  
> **Team Members:** [Member1], [Member2], [Member3]  
> **Status:** Active Development  
> **Last Updated:** [Current Date]

## Overview

The Electronics Department is responsible for designing, manufacturing, and testing all electronic systems for the 2024-2025 competition robot. This includes power management, control systems, sensor integration, and communication protocols.

## Department Goals for 2024-2025

### Primary Objectives
- [ ] Design and manufacture main control board (PCB v3.0)
- [ ] Integrate sensor suite (LiDAR, cameras, IMU)
- [ ] Implement robust power management system
- [ ] Establish reliable communication protocols
- [ ] Create comprehensive testing and validation procedures

### Secondary Objectives
- [ ] Develop backup control systems
- [ ] Implement remote monitoring capabilities
- [ ] Create modular sensor interface boards
- [ ] Establish component inventory management

## Current Projects

### Main Control Board v3.0
- **Status:** Design Phase (60% Complete)
- **Timeline:** Complete by December 2024
- **Responsible:** [Lead Electronics Engineer]
- **Key Features:**
  - STM32H7 microcontroller
  - Multiple communication interfaces (CAN, UART, I2C, SPI)
  - Integrated power management
  - Expansion connectors for sensors
- **Documentation:** [pcb-designs/main-control-board.md](pcb-designs/main-control-board.md)

### Sensor Interface Board v2.1
- **Status:** Prototype Testing
- **Timeline:** Complete by January 2025
- **Responsible:** [Sensor Integration Engineer]
- **Key Features:**
  - LiDAR interface with noise filtering
  - Camera data processing
  - IMU integration with calibration
- **Documentation:** [pcb-designs/sensor-interface-board.md](pcb-designs/sensor-interface-board.md)

### Power Management System v1.3
- **Status:** Design Review
- **Timeline:** Complete by November 2024
- **Responsible:** [Power Systems Engineer]
- **Key Features:**
  - Multiple voltage rails (24V, 12V, 5V, 3.3V)
  - Battery monitoring and protection
  - Emergency stop integration
  - Efficiency optimization
- **Documentation:** [pcb-designs/power-management-board.md](pcb-designs/power-management-board.md)

## Technical Specifications

### System Requirements
- **Supply Voltage:** 24V DC (Battery)
- **Operating Current:** < 15A (typical), < 25A (peak)
- **Communication:** CAN Bus, Ethernet, Wi-Fi
- **Environmental:** Operating temperature -10°C to +50°C
- **Safety:** Emergency stop, overcurrent protection, thermal shutdown

### Key Components
| Component | Model | Quantity | Status |
|-----------|-------|----------|---------|
| Main MCU | STM32H743VIT6 | 1 | Ordered |
| LiDAR | RPLiDAR A3 | 1 | In Stock |
| Camera | Intel RealSense D435i | 2 | Ordered |
| IMU | BMI088 | 1 | In Stock |
| Power Supply | 24V/15A | 1 | In Stock |
| CAN Transceiver | TJA1050 | 4 | In Stock |

## Testing and Validation

### Testing Schedule
| Test Phase | Start Date | End Date | Status |
|------------|------------|----------|--------|
| Component Testing | Nov 2024 | Dec 2024 | ⏳ Pending |
| PCB Validation | Dec 2024 | Jan 2025 | ⏳ Pending |
| System Integration | Jan 2025 | Feb 2025 | ⏳ Pending |
| Field Testing | Feb 2025 | Mar 2025 | ⏳ Pending |

### Testing Procedures
- **Unit Testing:** Individual component validation
- **Integration Testing:** Inter-board communication
- **System Testing:** Full robot integration
- **Environmental Testing:** Temperature and vibration
- **Safety Testing:** Emergency stop and fault conditions

**Documentation:** [testing-procedures.md](testing-procedures.md)

## Design Decisions

### Major Design Choices

1. **Microcontroller Selection: STM32H7 Series**
   - **Date:** October 2024
   - **Rationale:** High performance, extensive peripherals, team familiarity
   - **Impact:** Enables complex algorithms, multiple communication interfaces
   - **Alternative Considered:** Raspberry Pi 4 (rejected due to real-time requirements)

2. **Communication Architecture: CAN Bus Primary**
   - **Date:** September 2024
   - **Rationale:** Robust, automotive-grade, real-time capability
   - **Impact:** Reliable inter-system communication, fault tolerance
   - **Alternative Considered:** Ethernet (retained for high-bandwidth data)

3. **Power Architecture: Centralized Distribution**
   - **Date:** October 2024
   - **Rationale:** Simplified design, better monitoring, cost-effective
   - **Impact:** Single point of power management, easier troubleshooting
   - **Alternative Considered:** Distributed power (rejected due to complexity)

## Current Challenges

### Technical Challenges
1. **Component Availability**
   - Issue: Some specialized ICs have long lead times
   - Impact: Potential delay in PCB manufacturing
   - Mitigation: Alternative component sourcing, early ordering

2. **EMI/EMC Compliance**
   - Issue: High-frequency switching causing interference
   - Impact: Sensor noise, communication issues
   - Mitigation: Better PCB layout, shielding, filtering

3. **Thermal Management**
   - Issue: High-power components generating heat
   - Impact: Performance degradation, reliability concerns
   - Mitigation: Thermal analysis, heatsinks, fan cooling

### Resource Challenges
1. **Budget Constraints**
   - Available: €2,500
   - Allocated: €2,200
   - Remaining: €300 (12% buffer)

2. **Testing Equipment**
   - Need: High-frequency oscilloscope for debugging
   - Status: Requesting university lab access
   - Timeline: November 2024

## Lessons Learned (From Previous Years)

### From 2023-2024 Season
- **Early Prototyping:** Start with breadboard prototypes before PCB design
- **Component Backup:** Always have backup components for critical systems
- **Documentation:** Maintain detailed schematics and assembly notes
- **Testing:** Implement comprehensive testing at each development stage

### Applied Improvements
- Implemented modular design for easier debugging
- Created comprehensive component inventory system
- Established regular design review meetings
- Developed standardized testing procedures

## Resources and Documentation

### Internal Documentation
- [Component Specifications](component-specifications.md)
- [PCB Design Guidelines](pcb-designs/README.md)
- [Testing Procedures](testing-procedures.md)
- [Integration Notes](integration-notes.md)

### External References
- [STM32H7 Reference Manual](https://www.st.com/resource/en/reference_manual/rm0433-stm32h742-stm32h743753-and-stm32h750-value-line-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [CAN Bus Specification](https://www.iso.org/standard/63648.html)
- [EMC Design Guidelines](resources/emc-design-guidelines.pdf)

### Meeting Notes
- [Weekly Electronics Meetings](meetings/)
- [Design Review Sessions](design-reviews/)
- [Integration Planning](integration-meetings/)

## Contact Information

- **Department Lead:** [Name] - [email] - [phone]
- **PCB Designer:** [Name] - [email]
- **Testing Coordinator:** [Name] - [email]
- **Component Manager:** [Name] - [email]

## Quick Links

- [🔌 PCB Designs](pcb-designs/README.md)
- [📊 Component Specifications](component-specifications.md)
- [🧪 Testing Procedures](testing-procedures.md)
- [🔧 Integration Notes](integration-notes.md)
- [📋 Meeting Notes](meetings/README.md)

---
**Next Department Review:** [Next Review Date]  
**Integration Deadline:** February 15, 2025  
**Competition Readiness:** May 1, 2025 