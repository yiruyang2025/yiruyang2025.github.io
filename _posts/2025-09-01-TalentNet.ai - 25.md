---
layout: post
title: TalentNet.ai - 25
date: 2025-09-01
description: zh2ang peng
categories: AI/ML
thumbnail: assets/img/9.jpg
images:
  lightbox2: true
  photoswipe: true
  spotlight: true
  venobox: true
---


<br>


## Topics

  - [Zapbench](https://github.com/google-research/zapbench)
  - [2009 - ImageNet](https://ieeexplore.ieee.org/document/5206848)
  - [2012 - AlexNet](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
  - [Few-shot / 📍 SSL / Transfer Learning](https://x.com/XiaohuaZhai/status/1707327109331362008?s=20)
  - [2015 - Distilling the Knowledge in a Neural Network](https://x.com/jeffdean/status/1997132722788356353?s=46&t=1tqSPaJVuc_ns2oTMZs8EQ), Jeff Dean


<br>



## Space

  - [2025 - Visual Perception Engine - run on NVIDIA Jetson](https://github.com/nasa-jpl/visual-perception-engine)
  - [Aria Data Provider](https://github.com/facebookresearch/projectaria_tools)
  - [Space News](https://www.linkedin.com/posts/spacenews_spacex-ipo-could-drive-investor-interest-activity-7426003449491693568-1k9e?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAC5vvBgB20VgN9iW9bBoWdHZWq21kkV22wk)
  - [StarCloud](https://www.linkedin.com/in/philipjohnst0n?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app)
  - [Starfish Space](https://www.linkedin.com/in/austin-link-space?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app)
  - [2025 - Space Science and Tech](https://eaps.ethz.ch/en/research/institutes/geophysics/space-science-technology.html)


<br>


## Personal Local AI

```
Linux: Pi
  session + files + bash + tool execution
        |
        | HTTP request: full context snapshot
        v
Home Mac Studio: llama-server
  GGUF weights + tokenizer + KV/state + sampling
        |
        | SSE stream: text delta / tool call
        v
Linux: Pi executes tool, appends result, sends next request
```


```
**Core computational kernels**

General Matrix Multiplication (GEMM), convolution, attention, softmax, normalization, embedding gather, and Mixture-of-Experts (MoE) dispatch. GEMM and convolution typically exhibit regular, compute-intensive execution patterns. Attention combines dense computation with memory-intensive operations, while softmax and normalization are often bandwidth-bound. Embedding gather and MoE dispatch involve irregular memory access, with MoE dispatch additionally constrained by communication bandwidth and load imbalance.
```



| Architecture | FPGA Implementation | ASIC Implementation |
|---|---|---|
| **CPU — Central Processing Unit** | A soft-core processor built from configurable logic, registers and on-chip memory. | A dedicated processor chip or an embedded CPU core within a system-on-chip (SoC). |
| **GPU — Graphics Processing Unit** | Programmable parallel execution units implemented in FPGA fabric, typically with lower density, clock frequency and energy efficiency than dedicated GPU silicon. | Massively parallel processors with specialized execution units and memory hierarchies, such as NVIDIA and AMD GPUs. |
| **NPU — Neural Processing Unit** | Reconfigurable multiply–accumulate (MAC) arrays, custom datapaths and on-chip memory optimized for neural network workloads. | Dedicated neural network accelerators, such as Google TPUs, smartphone NPUs and custom AI inference chips. |


```
System
└─ Package / Chiplet
   └─ Die / SoC
      └─ CPU、GPU、NPU ## IP block
         └─ Core / Tile / PE
            └─ Datapath
               └─ Gate / Transistor
```

**Amdahl's Law**

For a fixed workload, let $p$ denote the fraction of the original execution time that can be perfectly parallelized and $N$ the number of identical processing units.

The theoretical speedup is

$$
\boxed{
S(N)=\frac{1}{(1-p)+\frac{p}{N}}
}
$$

| Symbol | Definition | Physical Interpretation |
|:---:|---|---|
| $N$ | Number of processing units | Available parallel computing resources |
| $p$ | Parallelizable fraction | Work that can be distributed across processors |
| $1-p$ | Sequential fraction | Work that must execute sequentially |
| $p/N$ | Parallel execution time | Ideal execution time of the parallel portion, normalized to the original runtime |
| $S(N)$ | Overall speedup | Original execution time divided by parallel execution time |

The equation assumes perfect load balancing, identical processors and zero communication or synchronization overhead.



## Multicore CPU vs. GPGPU — Architectural Comparison

| Dimension | Multicore CPU | GPGPU |
|---|---|---|
| **Primary Design Objective** | Minimize individual task latency | Maximize aggregate computational throughput |
| **Parallelism Model** | MIMD — Multiple Instruction, Multiple Data | SIMT — Single Instruction, Multiple Threads |
| **Parallelism Strategy** | Task-level parallelism and SIMD vectorization | Massive data-level and thread-level parallelism |
| **Control Flow** | Independent instruction streams across cores, typically with sophisticated branch prediction | Threads within a warp typically execute a common instruction on active lanes |
| **Latency Management** | Cache hierarchies, out-of-order execution and speculative execution | Latency hiding through scheduling multiple resident warps |
| **Core Organization** | Relatively few, complex, high-performance cores | Many arithmetic execution lanes grouped into multiprocessors |
| **Memory Hierarchy** | Large caches optimized for low-latency access | High memory bandwidth, caches and software-managed shared memory |
| **Branch Handling** | Efficient execution of irregular and branch-intensive workloads | Warp divergence can reduce execution efficiency |
| **Strengths** | Sequential execution, complex control flow and latency-sensitive tasks | Large-scale, regular, compute-intensive parallel workloads |
| **Limitations** | Lower peak throughput for massively parallel arithmetic workloads | Reduced efficiency with divergent branches, insufficient parallelism and irregular pointer chasing |
| **Typical Workloads** | Operating systems, databases, compilers and control-intensive algorithms | Matrix multiplication, deep learning, scientific simulation and image processing |





<br><br><br><br><br>



## Products

  - Otter.ai
  - Fireflies.ai
  - RIVR - Zurich
  - [Magenta](https://magenta.withgoogle.com/), [make music and art using ML](https://x.com/douglas_eck?lang=en)





<br>


## Topics

**The historical progression is: inheritance → DNA structure and copying → sequencing → mutation mechanisms → functional interpretation.**

| **Core question** | **Nobel foundation** | **Frontier research** | **Potential and current limits** |
|---|---|---|---|
| **Could a protein-altering variant be harmful?** | **1968 · Physiology or Medicine** — Robert W. Holley, Har Gobind Khorana and Marshall W. Nirenberg: interpretation of the genetic code and its role in protein synthesis. | **Google DeepMind · AlphaMissense:** predicts the potential pathogenicity of **missense variants**, which change a protein’s amino-acid sequence. | Helps prioritise variants for investigation. **A prediction is neither experimental proof nor a fetal diagnosis**, and missense predictions do not cover every variant class. ([www.nobelprize.org][1]) |
| **How could a variant disrupt gene regulation or RNA splicing?** | **1965 · Physiology or Medicine** — François Jacob, André Lwoff and Jacques Monod: genetic regulation. **1993 · Physiology or Medicine** — Richard J. Roberts and Phillip A. Sharp: split genes. | **Google DeepMind · AlphaGenome:** predicts sequence-dependent molecular features and variant effects, including **gene expression, splicing and chromatin-related features**, across coding and noncoding regions. | Supports mechanistic interpretation of variants. **A predicted molecular effect does not establish disease, penetrance or clinical severity.** The model is not validated or approved for clinical use. ([www.nobelprize.org][1]) |
| **Which genome-wide variants deserve investigation first?** | **1980 · Chemistry** — Paul Berg: recombinant-DNA research; Walter Gilbert and Frederick Sanger: nucleic-acid sequencing methods. | **Google DeepMind · AlphaGenome Atlas — September 2026:** precomputed molecular-effect predictions for approximately **9 billion possible single-nucleotide variants**. The **AlphaGenome Variant Impact (AVI) score** integrates AlphaGenome and AlphaMissense predictions. | Enables prioritisation of coding and noncoding variants. **These are possible substitutions and predicted effects—not 9 billion observed or proven pathogenic variants.** The resource does not replace clinical variant classification. ([www.nobelprize.org][2]) |
| **What molecular structures and interactions could explain biological effects?** | **2024 · Chemistry** — David Baker: computational protein design; Demis Hassabis and John Jumper: protein-structure prediction. | **Google DeepMind / Isomorphic Labs · AlphaFold 3:** predicts structures of complexes involving **proteins, DNA, RNA, ligands and other molecular components**. | Supports mechanistic hypotheses and drug discovery. **Structure prediction alone does not establish whether a variant is pathogenic or how it affects a fetus.** The Nobel recognition should not be described as an award specifically for AlphaFold 3. ([www.nobelprize.org][3]) |
| **How can literature, genomic databases and computational analyses be connected?** | **No single corresponding Nobel Prize:** this direction combines molecular biology, statistics, computing and scientific methodology. | **Anthropic · Claude Science — June 2026:** a scientific workbench connecting literature, databases and computational tools, with **traceable code, outputs and analysis histories**. | Can accelerate evidence synthesis and reproducible analysis. **It is a research-workflow platform, not a dedicated fetal pathogenicity model.** Traceability supports review but does not guarantee correctness. ([www.anthropic.com][4]) |
| **How can AI-generated biological hypotheses be tested experimentally?** | **2007 · Physiology or Medicine** — Mario R. Capecchi, Martin J. Evans and Oliver Smithies: targeted genetic modification in mice using embryonic stem cells. **2020 · Chemistry** — Emmanuelle Charpentier and Jennifer A. Doudna: a genome-editing method. | **Anthropic’s life-sciences research:** combines AI with experimental biology. Claude Science supports workflows including **CRISPR screen design and biological-data analysis**. | Could strengthen the **prediction → experiment → revision** cycle. **A cellular or animal-model effect does not automatically establish human fetal disease or predict its severity.** ([www.nobelprize.org][5]) |

[1]: https://www.nobelprize.org/prizes/lists/all-nobel-laureates-in-physiology-or-medicine/1969-1960/?utm_source=chatgpt.com "All Nobel Prizes in Physiology or Medicine"

[2]: https://www.nobelprize.org/prizes/chemistry/1980/summary/%C3%A2%E2%82%AC%C2%9D/?utm_source=chatgpt.com "The Nobel Prize in Chemistry 1980"

[3]: https://www.nobelprize.org/prizes/chemistry/2024/summary/%26nbsp%3BThe/?utm_source=chatgpt.com "The Nobel Prize in Chemistry 2024"

[4]: https://www.anthropic.com/news/claude-science-ai-workbench?utm_source=chatgpt.com "Claude Science, an AI workbench for scientists \ Anthropic"

[5]: https://www.nobelprize.org/prizes/medicine/2007/advanced-information/?utm_source=chatgpt.com "The Nobel Prize in Physiology or Medicine 2007 - Advanced information"



<br><br><br><br>





<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


<p align="left">
  <img src="https://yiruyang2025.github.io/assets/img/post_1.png" alt="Flops" width="75%">
</p>



<br><br>


## Start the repository

- [🦀](https://tourofrust.com/?utm_source=chatgpt.com)


<br><br>


## Global Spacecraft & Mission Vehicle

| **Category**                              | **Representative Systems**                                                                       | **Main Hardware Components**                                                        | **Main Software / Control Systems**                                                  | **Primary Functions**                               |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------- |
| **Reusable Launch Vehicles (RLV)**        | SpaceX Falcon 9 / Falcon Heavy / Starship, Blue Origin New Glenn, CNSA Long March 9 (under dev.) | 1st & 2nd stages, LOX–fuel tanks, Raptor/Merlin engines, grid fins, landing legs    | Flight computer (FalconCore), guidance & navigation (GNC), real-time telemetry stack | Lift payloads from Earth to orbit; re-entry & reuse |
| **Expendable Launch Vehicles (ELV)**      | Ariane 6, ULA Vulcan, Rocket Lab Electron, JAXA H3                                               | Multi-stage rocket bodies, solid/liquid boosters, fairing, avionics bay             | On-board guidance SW, telemetry bus, stage-separation logic                          | One-time orbital delivery of satellites / probes    |
| **Crewed Spacecraft / Capsules**          | Crew Dragon (SpaceX), Orion (NASA), Shenzhou (CNSA)                                              | Pressurized capsule, docking adapter, life-support ECLSS, heat shield, parachutes   | Flight management SW, docking autopilot, life-support control                        | Transport astronauts to LEO / Moon / ISS            |
| **Cargo Spacecraft**                      | Dragon Cargo, Cygnus (Northrop), Tianzhou (CNSA)                                                 | Uncrewed capsule, pressurized module, solar arrays, propulsion unit                 | Autonomous rendezvous / docking SW, power management system                          | Deliver supplies / experiments to space stations    |
| **Space Station Modules**                 | ISS, Tiangong, Gateway (ESA/NASA)                                                                | Pressurized habitat modules, truss structure, solar arrays, radiators, robotic arms | Environmental control SW, robotic manipulation SW (Canadarm), telemetry network      | Long-term habitation and experiments                |
| **Lunar / Planetary Landers**             | Perseverance Rover, Chang’e Lander, Vikram (India)                                               | Descent stage, landing legs, radar altimeter, cameras, drills, sample arm           | Terrain-relative navigation, hazard avoidance AI, autonomous descent logic           | Soft-land and operate on planetary surface          |
| **Rovers (Surface Mobiles)**              | Curiosity, Perseverance, Yutu, Rosalind Franklin                                                 | Mobility chassis, wheels/tracks, robotic arm, camera mast, instruments              | Autonomous navigation stack (Vision / SLAM / Path Planning), tele-ops SW             | Surface exploration and sampling                    |
| **Orbiters / Probes**                     | Mars Reconnaissance Orbiter, JUICE (ESA), Chandrayaan-2 Orbiter                                  | Bus structure, high-gain antenna, solar arrays, sensors, propulsion                 | Attitude & orbit control (AOCS), data compression & transmission SW                  | Long-term observation of planets / moons            |
| **Space Telescopes**                      | Hubble, JWST, Euclid, Roman Space Telescope                                                      | Optical assembly, mirrors, cryocoolers, detectors, attitude control                 | Fine guidance system, pointing SW, image processing pipeline                         | Deep-space astronomy and imaging                    |
| **Satellite Constellations**              | Starlink, OneWeb, Galileo, BeiDou                                                                | Small satellite bus, phased-array antenna, electric thrusters                       | Network routing SW, autonomous collision avoidance, fleet control                    | Global communications / navigation                  |
| **Small Sats / CubeSats**                 | Planet Labs Dove, ETH CHESS, NASA MarCO                                                          | Cube bus (1U-12U), solar panels, radio transceiver, micro thruster                  | Open-source flight SW (FreeRTOS, COSMOS), attitude control algorithms                | Low-cost Earth observation & tech demo              |
| **Deep Space Probes**                     | Voyager, New Horizons, OSIRIS-REx, Hayabusa 2                                                    | RTG power unit, high-gain antenna, science payload, propulsion                      | Long-range communication protocols, autonomous fault recovery SW                     | Interplanetary exploration / sample return          |
| **Space Tugs / Transfer Vehicles**        | Momentus Vigoride, Northrop MEV                                                                  | Propulsion module (ion or chemical), docking adapter, avionics                      | Rendezvous SW, orbit optimization planner                                            | Move satellites between orbits / extend lifetimes   |
| **Upper Stages / Kick Stages**            | Falcon Upper Stage, Rocket Lab Photon                                                            | Engine + propellant tank, avionics pod, payload adapter                             | Burn sequence SW, guidance loop                                                      | Final orbit insertion / payload deployment          |
| **Re-entry / Heat Protection Subsystems** | Dragon PICA-X shield, Orion AVCOAT                                                               | Ablative material, heat sensors, ceramic tiles                                      | Thermal simulation SW, event-trigger controller                                      | Protect vehicle during atmospheric re-entry         |
| **Avionics / Flight Computers**           | SpaceX F9 FCC, ESA OBDH, NASA RAD750                                                             | Radiation-hardened CPU, power bus, sensors I/O                                      | Real-time OS (VxWorks, RTEMS), fault-tolerant control                                | Central brain for vehicle operations                |
| **Ground Segment Systems**                | SpaceX Mission Control, ESA ESOC, NASA JPL DSN                                                   | Ground antennas, tracking stations, server clusters                                 | Mission control SW, telemetry database, visualization tools                          | Command uplink / data downlink / mission monitoring |


<br>


## Europe

| Institute             | Base                            | Best Fit                                         | Main Strength                                         |
| ----------------- | ------------------------------- | ------------------------------------------------ | ----------------------------------------------------- |
| Seedcamp          | London                          | AI, SaaS, fintech, developer tools               | Strong European pre-seed and seed network             |
| Point Nine        | Berlin                          | B2B SaaS, AI infrastructure, marketplaces        | Deep early-stage software expertise                   |
| Balderton Capital | London                          | Enterprise software, fintech, consumer, AI       | Strong European network and follow-on support         |
| Index Ventures    | London, San Francisco, New York | AI, enterprise software, infrastructure, fintech | Excellent Europe-to-US expansion network              |
| Earlybird         | Berlin, Munich, London, Milan   | AI applications, foundation models, deep tech    | Strong technical and research-driven investment focus |
| Cherry Ventures   | Berlin, London, Stockholm       | AI, B2B software, consumer, deep tech            | Founder-led support and strong European coverage      |
| LocalGlobe        | London                          | Consumer, SaaS, marketplaces, fintech            | Strong pre-seed and seed company discovery            |
| Accel             | London, Palo Alto               | SaaS, cloud, cybersecurity, AI                   | Global brand and strong later-stage financing access  |
| Founderful        | Switzerland                     | Deep tech, robotics, industrial AI               | Strong ETH, EPFL, and Swiss university ecosystem      |
| redalpine         | Switzerland                     | AI, software, deep tech, health tech             | Strong Swiss technical startup network                |


<br>


## Zurich


| Source                    | URL                   | Use For                                                                                                         |
| ------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------- |
| Handelsregisteramt Zürich | zh.ch/handelsregister | Primary legal record for Zürich companies; certified extracts, articles of association, and deposited documents |
| Zefix                     | zefix.ch              | National company index; search by company name or CHE number and access cantonal registry links                 |
| SHAB                      | shab.ch               | Official gazette for legally effective publications of incorporations, amendments, liquidations, and deletions  |                                                                                               |
| -------------------- | -------------- | --------------------------------------------------------------------------------------------------------- |
| Zefix Federal Portal | zefix.admin.ch | Federal access point, nationwide company search, API access, and synchronization with cantonal registries |
| opendata.swiss       | opendata.swiss | Bulk data downloads, academic research, registry analysis, and monitoring of newly registered companies                                                                                              |
| ------------- | ----------------------- | ----------------------------------------------------------------------------------------------------- |
| Moneyhouse    | moneyhouse.ch           | Directors, management history, related companies, company monitoring, and selected credit information |
| HELP Registry | handelsregister.help.ch | Reverse address lookup and identification of companies registered at the same building                |
| OnlineInfo    | onlineinfo.ch           | Fast German and English company snapshots                                                             |
| graph.swiss   | graph.swiss             | Visualization of corporate, director, and management relationships                                    |




<br><br><br><br><br><br><br><br><br><br><br><br><br><br>



## Reading Notes 2025


  - [2025 - Gemma 3 Technical Report](https://storage.googleapis.com/deepmind-media/gemma/Gemma3Report.pdf)
  - [2025 - SigLIP 2](https://arxiv.org/abs/2502.14786)
  - [2024 - PaliGemma 2](https://arxiv.org/abs/2412.03555)
  - [News Report](https://mp.weixin.qq.com/s/XbFGYqIYCj0L6jTUxMCF9Q)
  - [2025 - Scaling Pre-training to One Hundred Billion Data for Vision Language Models](https://arxiv.org/pdf/2502.07617)




<br><br><br>



<br><br>
