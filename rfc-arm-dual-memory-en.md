1 Product Concept Proposal Silent Heterogeneous Dual Mode Memory AI Mini Workstation Linux Enthusiast Edition

2 Core Pain Points and Design Philosophy
2a Full soldered unified memory systems offer high bandwidth and energy efficiency, but wide buses and high capacity tiers carry heavy premiums and cannot be expanded later
2b Traditional desktop or slotted platforms expand cheaply, but standard dual channel memory bandwidth limits integrated graphics and inference speed, while discrete GPUs add power draw, fan noise, and bulk
2c Targeting enthusiasts and developers who value quiet operation and native Linux, using a cost effective 128 bit soldered high speed memory pool plus dual memory expansion slots
2d Dropping onboard discrete GPU slots and Windows compatibility baggage in favor of two compute tiers plus direct high speed port links for low cost, low noise, and smooth upgrades

3 Dual Tier Planning and Capacity Tiers
3a Both models share a unified 128 bit soldered memory bus, identical enclosure and ports, identical Linux software stack, and seamless direct linking over high speed ports
3b Base Edition A is positioned as a 24 hour always on gateway, smart home hub, background task pool, daily workstation, and lightweight AI assistant
3c Base Edition A features standard scale integrated compute cores with soldered high speed memory starting at 24GB, while 32GB runs main Qwen 4 models smoothly, with dual memory slots on the back
3d Pro Edition B is positioned for main large model inference, long context processing, multimodal generation, and heavy compute workloads
3e Pro Edition B features doubled integrated compute cores with 32GB or 48GB soldered high speed memory and dual memory slots on the back, sharing the same ports and size
3f With high capacity memory installed in the slots, cold layers or higher quantization weights of large models can spill into slotted memory to support higher quantization or larger models at lower cost

4 Core Hardware Specifications
4a Processor uses a power efficient MediaTek ARM architecture or a low power MediaTek and NVIDIA joint architecture derivative, focused on passive or low airflow quiet cooling
4b Zone 0 high speed core pool uses 128 bit bus soldered high speed memory for the system kernel, display composition, integrated compute cores, inference weights, and context cache
4c Zone 1 high capacity expansion pool uses dual standard memory slots on the back for containers, virtual machines, background services, and model cold layers
4d Network interfaces include one 2.5G port, one 10G port, and one NVIDIA high speed interconnect port supporting direct link zero copy communication
4e Expansion interfaces include one full featured Thunderbolt 4 or Thunderbolt 5 port supporting single cable display and power plus external expansion, replacing onboard discrete GPU slots
4f Display and peripherals include two video output ports and several USB ports
4g Form factor is a palm sized quiet mini PC or thin mini board supporting power input

5 Software and System Strategy
5a Preloads a custom native ARM64 Linux distribution using kernel memory partitioning and resource limit policies
5b Factory defaults bind the kernel and compute drivers to soldered high speed memory while assigning containers, browsers, and inference cold layers to slotted memory
5c At the OS level, relies on the Linux kernel network stack, zero copy transfer mechanisms, and node memory topology descriptions to support multi node linking and coordinated memory pooling
5d Whether multi node assembly and cross generation linking work seamlessly in practice depends on stable high speed interconnect kernel drivers from vendors and distributed splitting support in upper layer inference frameworks

6 Flexible Combinations and Expansion Scenarios
6a Using a single B unit works standalone as a high compute quiet workstation and local large model node without pairing with A
6b Linking two A units directly pools soldered high speed memory and background service capacity, fitting always on services, multi node background tasks, and medium scale model inference
6c Linking two B units directly combines doubled high compute cores and a larger high speed memory pool, fitting heavy large model inference, long context, and multimodal generation
6d Linking one A unit and one B unit directly balances always on gateway and background tasks with on demand burst inference, offering a balanced mix of budget and performance
6e If higher bandwidth or stronger compute models in the same series arrive later, they can join existing links for expansion as long as they retain compatible high speed ports and protocols

7 Estimated Pricing and System Cost Estimates For Enthusiast Reference
7a Base Edition A barebone is estimated around 2000 to 2600 RMB, roughly 280 to 360 USD or EUR
7b Pro Edition B barebone is estimated around 3200 to 4200 RMB, roughly 450 to 580 USD or EUR
7c Users unfamiliar with building or unwilling to tinker can estimate total cost by adding self sourced memory stick budget on top of the barebone price, subject to market conditions
7d For a dual unit direct link setup, estimating one Base unit plus one Pro unit barebone totals roughly 5200 to 6800 RMB, or about 730 to 940 USD or EUR, excluding self sourced slotted memory and direct link cables

8 Variable Items Notes Best Kept Separate or Replaced as Needed
8a Estimated pricing and self sourced memory stick budgets will shift with memory chip costs, contract manufacturing costs, and market fluctuations, and price ranges can be removed for vendor specs
8b Specific soldered memory capacities such as 24GB, 32GB, and 48GB may adjust with chip packaging and supply chain availability
8c Exact USB port counts and power input specs may be fine tuned based on board space
8d Cross generation link compatibility within the same series is subject to actual port standards and driver support at the time
