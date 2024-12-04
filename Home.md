![quest](https://github.com/user-attachments/assets/2127ff29-8bf5-4398-8d36-fc40361c4443)

> A lightweight, predictable and dependable kernel for multicore processors.

***


Quest is a relatively small real-time operating system (RTOS). It works on both uni- and multicore processors, and supports various operating modes depending on the underlying hardware features. It can be configured as either a lightweight SMP system (having a single memory image running on multiple cores), a scalable multikernel (running multiple instances of the OS on separate cores, thereby reducing cross-core contention), or as a secure separation kernel (a.k.a. partitioning hypervisor, called Quest-V, operating as a distributed system on a chip). In the latter case, hardware virtualization is used to “sandbox”, or isolate subsets of hardware resources (i.e., memory regions, CPU cores, and I/O devices) amongst different software components. In this way, the system can be made more secure and robust, in the presence of faults from both errant or malicious code.

The system features a novel real-time scheduling framework, where all control flows (including those triggered by interrupts) are associated with threads mapped to priority-aware and resource accountable virtual CPUs (VCPUs). This enables Quest to support both spatial and temporal partitioning of resources.

When operating as a distributed system on a chip, in multi-/separation kernel mode, online fault detection and recovery mechanisms can be employed to maintain system availability. Quest is open source software available under the terms of the GNU General Public License v3.

Introduction to Quest
=====================

- [Quest Features](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Quest%20Features.md)
- [Quest History](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Quest%20History.md)
- [Quest Source Tree](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Quest%20Source%20Tree.md)


Building and Debugging Quest
============================

- [Configuring and Building Quest](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Configuring%20and%20Building%20Quest.md)
- [Booting Quest from USB](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Booting%20Quest%20from%20USB.md)
- [QuestV-Yocto SDK](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/QuestV-Yocto%20SDK.md)
- [Debug Guide](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Debug%20Guide.md)

Getting Started with Quest
==========================

- [Quest Application Development](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Quest%20Application%20Development.md)
- [Quest API](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Quest%20API.md)
- [VCPU API](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/VCPU%20API.md)
- [Tuned Pipes API](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Tuned%20Pipes%20API.md)
- [Shmcomm API](https://github.com/QuestOS/SDK/blob/main/SDK-release/Docs/Shmcomm%20API.md)
