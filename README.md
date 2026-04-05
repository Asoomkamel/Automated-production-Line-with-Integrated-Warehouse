# [cite_start]Automated Production Line with Integrated Warehouse [cite: 3, 4]

[cite_start]This project presents the design and implementation of a fully automated manufacturing process using **Siemens S7-PLCSIM S7-300**, programmed through **TIA Portal V17**, and simulated in **Factory IO**[cite: 14]. [cite_start]The system manages a comprehensive workflow from initial sorting to final product distribution[cite: 15, 18].

---

## 🛠️ Technology Stack
* [cite_start]**PLC Logic:** Siemens S7-PLCSIM S7-300[cite: 14].
* [cite_start]**Programming Software:** TIA Portal V17 (Ladder Logic)[cite: 14, 112].
* [cite_start]**Simulation Environment:** Factory IO[cite: 14].
* [cite_start]**HMI Platform:** SIMATIC HMI[cite: 245, 318].

---

## 🏭 Process Workflow
[cite_start]The production line is divided into six key integrated stages managed by the PLC[cite: 15, 19]:

1.  [cite_start]**Sorting Process:** A color sensor identifies products; green items are removed from the line, while blue items proceed[cite: 16, 148, 149].
2.  [cite_start]**Machining Process:** Blue products undergo reshaping via a CNC machine[cite: 17, 156].
3.  [cite_start]**Assembly Process:** A SCARA (Selective Compliance Assembly Robot Arm) robot attaches components to form the final assembly[cite: 17, 164].
4.  [cite_start]**Packaging Process:** Finished products are boxed or wrapped to prepare them for shipment[cite: 18, 174].
5.  [cite_start]**Storage Process:** Packaged items are organized and temporarily held within a rack-based storage system[cite: 18, 181, 183].
6.  [cite_start]**Distribution Process:** The system retrieves products from storage and moves them to a loading zone for dispatch[cite: 18, 186, 188].

---

## 🖥️ Human-Machine Interface (HMI)
[cite_start]The HMI provides real-time monitoring and control for the entire production line[cite: 78, 285].

* [cite_start]**Real-Time Monitoring:** Displays live feedback on sensor status, actuator positions, and product flow[cite: 127, 297].
* [cite_start]**Operator Controls:** Includes Start/Stop buttons for each individual stage and the overall process[cite: 125, 292].
* [cite_start]**Safety Features:** Features a prominent Emergency Stop button that instantly halts all machinery[cite: 304, 306].
* [cite_start]**Visual Indicators:** Uses color-coded icons to represent the active or inactive status of components[cite: 291].

---

## 🚀 Implementation & Methodology
* [cite_start]**Structured Programming:** The PLC program is organized into dedicated networks for startup, emergency stop, and specific process logic[cite: 107, 109, 111].
* [cite_start]**I/O Configuration:** Sensors and actuators are mapped to specific PLC inputs and outputs for seamless data exchange with the simulation[cite: 113, 234].
* [cite_start]**System Optimization:** Conveyor speeds and sensor placements were fine-tuned to eliminate bottlenecks and minimize cycle time[cite: 279, 280, 380].
* [cite_start]**Troubleshooting:** Each stage was tested independently before full system integration to ensure smooth transitions[cite: 130, 135, 275].

---

## 👥 Project Credits
* [cite_start]**Prepared by:** Mutasim Alkamil (202270192) and Osama Maaodhah (202270222)[cite: 5, 6].
* **Supervisor:** Eng. [cite_start]Najm Aldin[cite: 7, 8].
* [cite_start]**Institution:** Sana'a University, Faculty of Engineering, Electrical Engineering Department[cite: 2, 11].
* [cite_start]**Date:** 2026[cite: 9].
