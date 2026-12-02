# Subsystems

This page records what the current code implements and the main limits to keep in mind.

## Kernel and console

`src/kernel.c` initializes VGA text output, the heap, disk abstraction, IDT, and paging, then enables interrupts. The terminal writes to VGA text memory at `0xb8000`. It supports strings and newlines; it does not yet scroll when output reaches the bottom of the screen.

## Heap

`src/memory/heap/` implements a fixed-size, block-based kernel heap with `kmalloc`, `kzalloc`, and `kfree` wrappers. Allocation and free paths validate block runs and reject invalid frees. The heap uses a fixed physical address and is not backed by a physical frame allocator.

## Paging

`src/memory/paging/` builds page tables for a 4 GiB identity map using 4 KiB pages, loads the directory into CR3, and enables paging in CR0. Allocation failures are reported and partially built tables are freed. The map does not use a firmware memory map, and there is not yet a page-fault reporter or a complete map/unmap/translate interface.

## Interrupts

`src/idt/` installs the IDT and assembly stubs. The 8259 PICs are remapped to vectors `0x20`–`0x2f`; the timer, keyboard, and cascade lines are unmasked on the master PIC, while slave-PIC IRQs are masked. The keyboard handler prints a diagnostic. CPU exceptions currently halt safely rather than reporting saved state. A PIT-driven timer and scheduler are not implemented.

## Disk

`src/disk/` exposes basic ATA PIO reads from the primary master drive through a disk interface. The boot sector also has a fixed-size ATA read path. Reads poll the controller without a timeout or full error handling, and the disk layer does not yet provide a filesystem.
