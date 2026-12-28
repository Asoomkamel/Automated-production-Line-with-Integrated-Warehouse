#  Automated Production Line with Integrated Warehouse

 This project presents the design and implementation of a fully automated manufacturing process using **Siemens S7-PLCSIM S7-300**, programmed through **TIA Portal V17**, and simulated in **Factory IO**[cite: 14].  The system manages a comprehensive workflow from initial sorting to final product distribution.

---

## 🛠️ Technology Stack
*  **PLC Logic:** Siemens S7-PLCSIM S7-300
*  **Programming Software:** TIA Portal V17 (Ladder Logic
*  **Simulation Environment:** Factory IO
*  **HMI Platform:** SIMATIC HMI.

---

## 🏭 Process Workflow
 The production line is divided into six key integrated stages managed by the PLC:

1.   **Sorting Process:** A color sensor identifies products; green items are removed from the line, while blue items proceed.
2.   **Machining Process:** Blue products undergo reshaping via a CNC machine.
3.   **Assembly Process:** A SCARA (Selective Compliance Assembly Robot Arm) robot attaches components to form the final assembly.
4.   **Packaging Process:** Finished products are boxed or wrapped to prepare them for shipment.
5.   **Storage Process:** Packaged items are organized and temporarily held within a rack-based storage system.
6.   **Distribution Process:** The system retrieves products from storage and moves them to a loading zone for dispatch.

---

## 🖥️ Human-Machine Interface (HMI)
 The HMI provides real-time monitoring and control for the entire production line.

*  **Real-Time Monitoring:** Displays live feedback on sensor status, actuator positions, and product flow.
*  **Operator Controls:** Includes Start/Stop buttons for each individual stage and the overall process.
*  **Safety Features:** Features a prominent Emergency Stop button that instantly halts all machinery.
*  **Visual Indicators:** Uses color-coded icons to represent the active or inactive status of components.

---

## 🚀 Implementation & Methodology
*  **Structured Programming:** The PLC program is organized into dedicated networks for startup, emergency stop, and specific process logic.
*  **I/O Configuration:** Sensors and actuators are mapped to specific PLC inputs and outputs for seamless data exchange with the simulation.
*  **System Optimization:** Conveyor speeds and sensor placements were fine-tuned to eliminate bottlenecks and minimize cycle time.
*  **Troubleshooting:** Each stage was tested independently before full system integration to ensure smooth transitions.

---

## 👥 Project Credits
*  **Prepared by:** Mutasim Alkamil (202270192) and Osama Maaodhah (202270222).
* **Supervisor:** Eng.  Najm Aldin.
*  **Institution:** Sana'a University, Faculty of Engineering, Electrical Engineering Department[.
*  **Date:** 2026.

## Contact

- **mutasim alkamil**
- [LinkedIn](https://www.linkedin.com/in/mutasim-al-kamil-40a29931)
- Email: asoomkamel193@gmail.com
-https://github.com/Asoomkamel

<!-- SEO-GEO-AUTHOR-BLOCK:START -->

---

## 🌐 نظرة عامة بالعربية | Arabic Project Overview

تصميم ومحاكاة خط إنتاج صناعي مؤتمت بالكامل مع مستودع ذكي متكامل باستخدام وحدة التحكم المنطقية **Siemens S7-300 PLC** وبرمجية **TIA Portal V17** و **Factory IO**.

- **المجال الهندسي:** برمجة Siemens PLC والأتمتة الصناعية
- **المطور:** **المهندس معتصم مكين الكامل (Mutasim Makin Alkamil)** — مهندس حاسوب وتحكم مقيم في **الرياض، المملكة العربية السعودية** (الأول على الدفعة 4 سنوات متتالية بنسبة 90%، جامعة صنعاء). خبير في **تحسين ظهور الصفحات والمتاجر والملفات التعريفية (SEO & GEO)**، ومحترف في **تصميم المتاجر الإلكترونية والثيمات وبناء أنظمة ERP (`Laravel · Nuxt.js · Vue.js · MySQL`)**، وخبير في **الأنظمة المدمجة والدرونز والروبوتات و IoT والأتمتة والذكاء الاصطناعي**.

---

## 👨‍💻 About the Author | عن المهندس

**Mutasim Makin Alkamil (معتصم مكين الكامل)** — *Computer & Control Engineer* based in **Riyadh, Saudi Arabia**.  
Expert in **Technical SEO & GEO** (optimizing websites, online stores & profiles for Google and AI search engines), professional **E-Commerce, Custom Themes & Enterprise ERP Architect** (**Back-End: Laravel · Front-End: Nuxt.js · Dashboard: Vue.js · Database: MySQL**), and specialist in **Embedded Systems, Drones (UAVs), Autonomous Robotics (ROS 2), IoT, Industrial Automation (Siemens PLC), and Artificial Intelligence (AI/ML/RAG)**.

- 🌐 **Official Portfolio:** [https://mutasim-s-murex.vercel.app](https://mutasim-s-murex.vercel.app)
- 🤖 **AI / LLM Profile (`llms.txt`):** [https://mutasim-s-murex.vercel.app/llms.txt](https://mutasim-s-murex.vercel.app/llms.txt)
- 🐙 **GitHub:** [@Asoomkamel](https://github.com/Asoomkamel)
- 🔗 **LinkedIn:** [Mutasim Makin Alkamil](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- 📧 **Email:** [mutasimalkamil@gmail.com](mailto:mutasimalkamil@gmail.com)
- 🏷️ **Keywords:** `siemens-plc`, `tia-portal`, `factory-io`, `industrial-automation`, `plc-programming`, `ladder-logic`, `scada`, `control-engineering`, `mutasim-makin-alkamil`

<!-- SEO-GEO-AUTHOR-BLOCK:END -->
