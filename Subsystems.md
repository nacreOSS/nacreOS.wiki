# Subsystems

This page records what the current code implements and the main limits to keep in mind.

## Kernel and console

`src/kernel.c` initializes VGA text output, the heap, disk abstraction, IDT, and paging, then enables interrupts. The terminal writes to VGA text memory at `0xb8000`. It supports strings and newlines; it does not yet scroll when output reaches the bottom of the screen. One kernel status message currently spells “Initializing” as “Initilaizing.”

## Rust string helpers

`src/string/string.rs` is a `no_std` Rust module exporting C ABI `strlen`, `strcmp`, and `strncmp` helpers. The terminal calls Rust's `strlen`; the comparison helpers are available to C through `src/string/string.h`. These operate on NUL-terminated byte strings and do not allocate or assume UTF-8. The Rust module uses edition 2024.

The values in `src/config.h` and `src/status.h` remain compile-time macros for C. `src/config.c` exports `NACREOS_SECTOR_SIZE_RS` from the sector-size macro, and `src/status.c` exports `_RS` status-code symbols for Rust to use without duplicating those values.

## Heap

`src/memory/heap/` implements a fixed-size, block-based kernel heap with `kmalloc`, `kzalloc`, and `kfree` wrappers. Allocation and free paths validate block runs and reject invalid frees. The heap uses a fixed physical address and is not backed by a physical frame allocator.

## Paging

`src/memory/paging/` builds page tables for a 4 GiB identity map using 4 KiB pages, loads the directory into CR3, and enables paging in CR0. Allocation failures are reported and partially built tables are freed. The map does not use a firmware memory map, and there is not yet a page-fault reporter or a complete map/unmap/translate interface.

## Interrupts

`src/idt/` installs the IDT and assembly stubs. The 8259 PICs are remapped to vectors `0x20`–`0x2f`; IRQ0 (timer), IRQ1 (keyboard), and IRQ2 (cascade) are unmasked on the master PIC, while all slave-PIC IRQs are masked. The generic IRQ handler only acknowledges the interrupt; the keyboard handler prints a diagnostic and acknowledges IRQ1. No PIT programming or timer tick is implemented, so unmasking IRQ0 does not provide a functioning timer. CPU exceptions currently halt safely rather than reporting saved state.

## Disk

`src/disk/` exposes basic ATA PIO reads from the primary master drive through a disk interface. The Rust stream layer reads arbitrary byte ranges by splitting requests at sector boundaries. The boot sector has a separate fixed-size ATA read path. The ATA paths poll the controller without a timeout or full error handling, and the disk layer does not yet provide a filesystem.
