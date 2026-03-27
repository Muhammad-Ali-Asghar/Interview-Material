type: Atomic_Note
tags: [virtualization, linux, docker, kvm, networking, hardware]
links: ["[[20260316_SOA_and_Serverless_Architecture]]", "[[Index_Infrastructure]]"]

# Linux Containers, Docker, KVM, and Hardware Virtualization

> Context: Explain the mechanical differences between OS-level virtualization (Containers/Docker) and Hardware virtualization (KVM), how Intel/AMD CPUs support it, and how network virtualization is plumbed for both paradigms.

From the perspective of **Jessie Frazelle** (former Docker core maintainer and Linux kernel expert) and **Brendan Gregg** (Systems Performance expert), the term "virtualization" is a massively overloaded umbrella. 

To understand how modern cloud infrastructure works, we have to look at the three distinct layers of virtualization: Hardware, Kernel (KVM), and OS (Containers).

---

## 1. Hardware Virtualization (Intel VT-x & AMD-V)

Historically, x86 CPUs were terrible at virtualization. CPUs operate on privilege rings: Ring 0 (highest privilege, where the OS Kernel lives) and Ring 3 (where user applications live). 
To run a Virtual Machine (VM), the Hypervisor needed to be in Ring 0, which meant the Guest OS had to be pushed out to Ring 1. When the Guest OS tried to execute a privileged CPU instruction, it caused a hardware "trap", forcing the Hypervisor to intercept and manually emulate the instruction in software. This was devastatingly slow.

**The Fix:** Intel (VT-x) and AMD (AMD-V) fundamentally altered the CPU architecture by adding hardware extensions. 
They created a new state called **VMX Root** (effectively "Ring -1") and **VMX Non-Root**. 
- The Hypervisor (host) runs in VMX Root.
- The Guest OS runs in VMX Non-Root. 
The Guest OS *thinks* it has full Ring 0 access and executes privileged instructions natively on the physical CPU at bare-metal speed. If the Guest OS does something dangerous, the CPU hardware itself intercepts it (a "VM-Exit") and passes control back to the Hypervisor smoothly.

## 2. KVM (Kernel-based Virtual Machine)

**KVM** is a Linux kernel module (`kvm.ko`) that turns the Linux kernel itself into a Hypervisor. It is the absolute backbone of AWS, Google Cloud, and DigitalOcean.

- KVM directly leverages the Intel VT-x and AMD-V extensions via a device file (`/dev/kvm`).
- To the Linux kernel, **a Virtual Machine is just a standard Linux process.** It is scheduled by the standard Linux CPU scheduler.
- Because KVM only handles the raw CPU and memory execution, it relies on a userspace program called **QEMU** to emulate the physical hardware devices for the VM (like virtual hard drives, virtual USB ports, and virtual network cards).

## 3. Linux Containers & Docker (OS-Level Virtualization)

*Containers do not exist as a first-class concept in the Linux kernel.*

Unlike KVM, which spins up an entirely new, isolated Guest Kernel using hardware virtualization, containers share the exact same host kernel. A container is simply a standard Linux process wrapped in two powerful kernel features that "lie" to it:

1. **Namespaces (Isolation):** Namespaces dictate what a process can *see*.
   - `PID Namespace`: The process thinks it is PID 1 (the init process). It cannot see any other processes on the host.
   - `MNT Namespace`: The process is jailed into a specific folder and thinks it is at the root directory (`/`).
   - `NET Namespace`: The process gets its own isolated network stack (IP address, routing tables).
2. **cgroups (Limitation):** Control Groups dictate what a process can *use*. A cgroup limits the container to only using 512MB of RAM and 50% of CPU Core 1.

**Docker** is essentially just a user-friendly CLI wrapper around these low-level Linux kernel features, combined with an ingenious layered filesystem (OverlayFS) to package the application.

---

## 4. Network Virtualization (How the Plumbing Works)

If a VM or a Container is trapped inside a box, how does it talk to the internet?

### Networking in KVM (Hardware VMs)
KVM uses **TAP devices** (virtual Ethernet cables) and **Linux Bridges** (virtual network switches).
1. QEMU creates a virtual Network Interface Card (vNIC) inside the Guest OS (`eth0`).
2. On the Host OS, a TAP interface is created (`vnet0`). 
3. The hypervisor wires the Guest's `eth0` to the Host's `vnet0`. When the Guest OS tries to send a packet, the CPU triggers a VM-Exit, QEMU grabs the raw Ethernet frame from the Guest's memory, and injects it into the Host's `vnet0`.
4. The Host OS attaches `vnet0` to a virtual switch (e.g., `br0`), which is physically bridged to the host's real network card.

### Networking in Containers/Docker
Because containers share the host kernel, they don't need hardware VM-Exits or heavy QEMU emulation. They use a much faster mechanism: **veth (Virtual Ethernet) pairs**.
1. A `veth` pair is a literal virtual pipe with two ends.
2. Docker puts one end of the pipe inside the container's isolated Network Namespace and renames it `eth0`.
3. Docker keeps the other end of the pipe in the Host's main Network Namespace (e.g., `veth_xyz`).
4. Docker attaches the Host end (`veth_xyz`) to a virtual bridge called `docker0`.
5. When the container sends an HTTP request, the packet flows through the `veth` pipe to `docker0`. 
6. The Host OS uses `iptables` (NAT/Masquerade) to translate the internal Docker IP address into the Host's real physical IP address and sends it out to the internet.