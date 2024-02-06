---
title: "CSC427 - Virtual machines"
author: "Kaitian Zheng, Shiqi Chen, Jianjun Zhao"
toc: true
---

# Introduction

## Why VM

In CSC347:

- Run another O/S with vulnerability
- Emulate network topology

Generally:

- Isolation (isolate fault, malicious programs, O/S ABIs)
- Multiplexing (multiple O/S, cloud computing)
- Resource control (allocaet)

## Why VM in security

We would expect VM to provide isolation.

- Dynamic analysis of virus
- Isolate virus from the host / other VMs

We wouldn't expect a user using an infected computer to be infected.

We also woudln't expect a computer running an infected VM to be infected.

## What is a VM

Proposed in 1974:

> An *efficient*, *isolated*, *duplicate* of the real machine.

- Efficiency: minor performance overhead.
- Resource control: hypervisor has complete control over systme resources.
- Transparency: identical execution environemt

Sounds similar to an O/S.

## ABI vs ISA

An ABI (Application Binary Interface) is the interface what a userspace application
can see

- System call interfaces
- User instruction set

An ISA (Instruction Set Architecture) is the interface what an O/S sees

- System ISA
- User ISA

An O/S or process VM provides ABI.

![ABI vs ISA (1)](assets/ABIvsISA.png)

## VM Topology

We want something to adapt the physical interface to the guest OS.
So that the guest O/S can be run (almost) natively.

![Topology (1)](assets/VMTopology.png)

## CPU Virtualization

### Emulate the CPU

Full system virtualization. Build an interpreter for machine code.

Very slow! COnsider a Python interpreter.

Allows running applications with different ISA.

### Native execution

Execute on CPU directly on a reduced priviledge.

Emulate only when necessary.

Requires hardware cooperation.

- Same ISA
- We can trap everything we want

## Trap-and-emulate

When the guest wants to execute some privileged instruction, it must be
**intercepted** by the hypervisor so that the request can be
**interpreted** so that the hypervisor does the request for the guest and
pass back the control to the guest.

Ideally the guest should not be aware of this process for transparency.

When a privileged instruction is executed in user mode, the CPU will
generate an interrupt (usually Generally Protection) and traps to the kernel.

## Traps are inefficient

Consider the following code snippets:

```c
static void delay(void) {
    inb(0x84);
    inb(0x84);
    inb(0x84);
    inb(0x84);
}
```

This results in 4 traps (context-switches)!
What if we make some **hypercall**?

```asm
mov DELAY,%eax
vmcall
```

Only 1 context switch!

## Paravirtualization

- Abstractions are costly: the bottom layer does not know what the top layer is doing.

Instead, we want the guest to be aware of the hypervisor.

- Tells the hypervisor directly what the guest is performing.
- Enable optimization: combine multiple traps to one.
- Reduces interpretation cost: instead of investigating the VM state, tells the hypervisor what the request is.

This breaks rule of transparency, but significant performance bonus.

## Memory virtulization - Software MMU

- Traps guest request to modify page table.
- Builds a shallow page table from GVA -> HPA.

## Memory virtualization - SLAT

Second Level Address Translation:

- Guests build their own page table.
- Another layer of translation GPA -> HVA using EPT (Intel).

```
GVA --(Guest CR3)--> GPA --(EPT)--> HVA --(Host CR3)--> HPA
```

Seems like `O(n^2)`? We have TLB!

## IO virtualization

### PMIO (Port-mapped IO)

Just priviledged instructions `in`/`out`. Trap-and-emulate.

### MMIO (Memory-mapped IO)

Map to invalid address to trigger a trap.

Utilize some bits to facilitate identifying a MMIO region.

### DMA (Direct memory access)

Require ahrdware cooperation. IOMMU.

## Other hardware technique

- Virtual execution mode (`vmx`, `svm`) allowing several priviledged instruction
to be executed.
- SR-IOV: allows a device to be shared by multiple VMs.
- Interrupt virtualization.

IDEA: offload tasks to hardware to improve performance.

## Vulunerbilities

The hypervisor is a piece of software, used for communication between
host and guest.

- VBox has 11,210 kLOC.
- QEMU has 1,790 kLOC.

Complexity leads to bugs!

# VM detection

## VM detection

The problem: dynamic analysis of malware is typically automated and done from virtual machine - but what if the malware is aware?

So we need to understand how:

1. malware author detect when malware is running in a virtual environment
2. to identify anti-VM behavior in order to improve detection
3. to harden the security system to reduce the odds of evasion


## How malware identify VMs

VM is designed to mimic the hardware.

But artifacts remain which indicate a virtual machine and not a physical one: specific files, processes, registry keys, services, network device adapters

Malware authors code the malware to detect vm configuration files, executables, registry entries or other indicators in order to manipulate their original execution flow

 tools: Pafish, virt-what

## Checking CPU instructions

1. `CPUID` instruction is executed with `EAX=1` as input, the return value describes the processors features
e.g. The 31st bit of `ECX` on a physical machine will be equal to 0; on a guest VM it will equal to 1
2. Hypervisor brand: by calling `CPUID` with `EAX=40000000` as input 1; Malware will return the virtualization vendor string in `EAX`, `ECX`, `EDX`
e.g. Microsoft: "Microsoft HV"; VMware: "VMwareVMware"
3. MMX: an Intel instruction set designed for faster processing of graphical applications. These are usually not supported in VMs so their absence may indicate that the malware is running in a VM
4. `IN`: in VMWare communication with the host is done through a specific I/O port; useful for detecting a VMware environment
e.g. `in eax, #port         'Read input from that port'`

## Checking other paravirtualization devices

- Checking for known MAC addresses: prefixes of MAC addresses indicate the network adapter's vendor. (using WMIC, windows command)

- Checking for registry keys: the existence of the registry entries indicates the existence of virtualization software

- Checking for VM Processes

- Checking existence of VM files, running services such as VMtools (retrieved using WMIC, Win API and CMD)

## Compute CPU overhead time (IPR)
- Execution of some special instructions produce remarkable additional Virtual Machine Monitor overhead.
- Making use of the relative time overhead, VM environment can be detected.
- ![handling sensitive instructions](assets/s3.png)

## Example: `rdtsc`
`rdtsc` is an instruction that reads the current value of the processor's time-stamp counter (tsc) into the `edx:eax` registers. Assembly:
![Alt text | 500](assets/image-1.png)

## Example: `rdtsc` - 2

In Pafish, one way it detects the virtual environment is by looking at the instruction `rdtsc`
![Alt text | 500](assets/image.png)

## Anti VM detection

bypass vm detection by changing some fields.

Example:
- Starting a Windows 11 vm (maybe should change to Windows 10 later for better illustration)

- Run vm detection (Pafish): ![before modification](assets/detection-before.PNG)

## Before Modification:

![before](assets/sspic4.PNG)

## Before Modification:

![before](assets/sspic5.PNG)

## Anti VM detection - delete registry entry

![delete](assets/sspic3.PNG)

## Anti VM detection - Patch

- Shut down vm, go to physical machine, modify `.vmx` file (vmware):

- modify MAC address to whatever except below:
    00:05:69 (Vmware)
    00:0C:29 (Vmware)
    00:1C:14 (Vmware)
    00:50:56 (Vmware)
    08:00:27 (VirtualBox)

- or equivalently we could add the following to `.vmx` file:


```
ethernet0.address = "00:10:34:3B:F3:11"
ethernet1.address = "00:31:34:37:A6:F9"
```

## Anti VM detection - Patched (1)

![after modification](assets/sspic1.PNG)

## Anti VM detection - Patched (2)

![after modification](assets/sspic2.PNG)


# VM escape

## VM Escape

Virtual machine escape is an exploit in which the attacker runs code on a VM that allows an operating system running within it to break out and interact directly with the hypervisor.

![VM Escape](assets/vmescape.png)

## Common Attack Surface

1. Hypervisor Vulnerabilities
	- Virtual Device Drivers and Emulated Devices
	- Shared Resources
	- VM-to-Host Integration Tools
2. Hardware Vulnerabilities: Vulnerabilities in the hardware or firmware, such as those found in CPUs (e.g., speculative execution vulnerabilities)
3. Network Interfaces

## Examples

CVE-2022-31705
VMware ESXi, Workstation, and Fusion contain a heap out-of-bounds write vulnerability in the USB 2.0 controller (EHCI). A malicious actor with local administrative privileges on a virtual machine may exploit this issue to execute code as the virtual machine's VMX process running on the host.

CVE-2021-22045
VMware Workstation (16.2.0) and VMware Fusion (12.2.0) contains a heap-overflow vulnerability in CD-ROM device emulation. A malicious actor with access to a virtual machine with CD-ROM device emulation may be able to exploit this vulnerability in conjunction with other issues to execute code on the hypervisor from a virtual machine.

CVE-2021-2119
VirtualBox 6.1 contains a heap out-of-bounds write vulnerability in handling SCSI devices. The SCSI device implements a simple state machine with a global heap allocated buffer. When reading from the buffer, the code ensures no single read operation reads more than the buffer’s size but does not check the space left in the buffer.

## Case Study - VMware - CVE-2017-4901

- Backdoor
	- RPC (Remote Procedure Call)
	- Drag n Drop
	- Copy Paste

## Backdoor

In host (physical machine)
1. user mode program: `IN` instruction causes a trap
2. OS: handles the trap and returns to the user mode program

In VM
1. user mode program: `IN` instruction causes a trap
2. hypervisor captures the trap
3. hypervisor communicates with the host
4. hypervisor returns to the user mode program

![backdoor](assets/backdoor.png)

```c
bindfun(41, "guestDnDVersionSetDisable", "tools.capability.dnd_version", dndversionset, 0i64);
bindfun(43, "guestCopyPasteVersionSetDisable", "tools.capability.copypaste_version", sub_83F80, 0i64);
```

## The Vulnerability

![dndcp1](assets/dndcp1.png){width=50%}\ ![dndcp2](assets/dndcp2.png){width=50%}

## Overflow

![packet](assets/packet.png)

## Exploit

```
tools.capability.dnd_version 3
tools.capability.copypaste_version 3
vmx.capability.dnd_version
vmx.capability.copypaste_version
```

## Defeating ASLR

```
info-set guestinfo.KEY VALUE
info-get guestinfo.KEY
```

`VALUE` is a string and its string length controls the allocation size of a buffer on the heap.

## Code Execution

- Send a `unity.window.contents.start` to write a 64-bit address of a stack pivot gadget at a know address with the `height` and `width` parameters.
- Overwrite the vtable address with a pointer to the 64-bit address (adjusted with the offset of the vtable entry that will be called).
- Trigger the use of the vtable by sending a CopyPaste command.
- ROP.

# Lab

## Lab

We want to show you a hypervisor is implemented, and how exploits works.

We built a [hypervisor](https://github.com/jimmy-zx/kvmdemo/tree/master)
using the KVM module within ~300 LOC.

This hypervisor only handles priviledged IO instructions (`in` and `out`).

## Lab - Tasks

### Task 1

We left a very obvious expolit in the hypervisor.
Identify this exploit, modify the guest to force the hypervisor
to call the function `exploit()`.

### Task 2

You will built a very simple handler to allow the guest to read
characters from the hypervisor's STDIN.

# End of slides

## References

1. [OLS](https://www.kernel.org/doc/ols/2007/ols2007v1-pages-179-188.pdf)
2. [CMU Virtualization slides](https://www.cs.cmu.edu/~410-f06/lectures/L31_Virtualization.pdf)
3. [Wikipedia: x86 virtualization](https://en.wikipedia.org/wiki/X86_virtualization)
4. [Wikipedia: IOMMU](https://en.wikipedia.org/wiki/Input%E2%80%93output_memory_management_unit)
5. [Wikipedia: SLAT](https://en.wikipedia.org/wiki/Second_Level_Address_Translation)
6. [Wikipedia: Virtualization](https://en.wikipedia.org/wiki/Virtualization)
7. [Formal requirements for virtualizable third generation architectures](https://dl.acm.org/doi/10.1145/361011.361073)
8. [Disco: running commodity operating systems on scalable multiprocessors](https://dl.acm.org/doi/10.1145/265924.265930)

### Graphs

1. [James E. Smith and Ravi Nair - Virtual Machines](https://www.sciencedirect.com/book/9781558609105/virtual-machines)
2. [Virtualizing I/O Devices on VMware Workstation's Hosted Virtual Machine Monitor](https://www.usenix.org/conference/2001-usenix-annual-technical-conference/virtualizing-io-devices-vmware-workstations)
3. [Xen and the art of virtualization](https://dl.acm.org/doi/10.1145/945445.945462)

## License

This work (README.md) is licensed under CC BY 4.0.
