# NacreOS

NacreOS is a small x86 operating-system learning project. The current working tree contains an experimental BIOS boot sector, a 32-bit assembly kernel entry, and a Makefile-based build that produces disk-image pieces for QEMU.

## Repository map

| Path                | Role                                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `src/boot/boot.asm` | 16-bit BIOS boot sector. Sets up a basic GDT and begins the protected-mode transition.                                                   |
| `src/kernel.asm`    | 32-bit kernel entry code. Loads data segment selectors, initializes a stack, enables A20 through port `0x92`, then halts in a spin loop. |
| `src/linker.ld`     | Places kernel sections at 1 MiB and emits a flat binary.                                                                                 |
| `Makefile`          | Assembles the boot sector and kernel, links the kernel, and starts QEMU.                                                                 |
| `build+run.sh`      | Adds the expected `i686-elf` cross-toolchain to `PATH`, then invokes the build and emulator targets.                                     |
| `bin/`, `build/`    | Generated binaries and intermediate objects; these are not source.                                                                       |

## Current boot path

The boot sector is assembled as a raw 512-byte BIOS sector and ends with the `0xAA55` signature. BIOS begins executing it at `0x7c00`. The code clears and initializes real-mode segment registers and the stack, loads a three-entry GDT, sets `CR0.PE`, and is intended to far-jump into 32-bit code.

The protected-mode far jump is currently commented out and replaced by an infinite loop. The kernel object is built separately; the current build script does not yet load that kernel from disk or transfer control to it. The kernel entry likewise currently initializes basic machine state and then loops. This is a scaffold rather than a complete bootable OS flow.

## Build and run

The script expects a cross toolchain at `../cross` that provides `i686-elf-ld` and `i686-elf-gcc`. NASM is invoked directly, and the emulator target expects `qemu-system-x86_64`.

```sh
./build+run.sh
```

Or invoke individual Make targets:

```sh
make build
make run
make clean
```

`make build` builds the boot and kernel binaries and concatenates the boot sector into `bin/os.bin`. Review the Makefile before relying on the generated disk image: the current recipe does not append the kernel image to it. `make clean` currently removes only `bin/boot.bin`, so it is not a full cleanup.

## Implementation game plan

Work in order: each slice builds on the previous one and should boot in QEMU before moving on. Keep the first version single-CPU, single-address-space, and deliberately small. Use serial output as an early debugging path so a broken screen does not hide boot failures. Check off a slice only when its acceptance check works from a clean build.

### 1. Make a kernel reach its entry point

- [ ] Fix the build so the disk image has a documented layout: boot sector first, kernel at a known sector range. Make clean remove generated outputs and make build fail on missing tools or inputs.
- [ ] Have the 16-bit loader read the kernel sectors with BIOS disk services into a known safe physical address. Keep BIOS calls in real mode.
- [ ] Enable A20, load the GDT, set protected mode, and far-jump to the 32-bit entry. Set up a known-good stack before calling higher-level code.
- [ ] Align the linker load address with where the loader puts the kernel. Document any load/entry assumptions in one place.
- [ ] Acceptance: QEMU prints a kernel-entry marker over serial and then halts; a bad disk read produces a visible error instead of hanging silently.

### 2. Add a tiny C kernel and diagnostics

- [ ] Add a freestanding C compilation path using the cross compiler, with no hosted runtime, startup files, or implicit libc calls.
- [ ] Add a small serial driver (COM1) and `kprintf` for strings, characters, and hexadecimal values.
- [ ] Add a VGA text console or keep serial as the initial console; route panic and boot diagnostics through a common interface.
- [ ] Add `panic()` and a deliberate halt path. Clear BSS before entering C and verify the stack alignment/calling convention.
- [ ] Acceptance: the kernel prints a banner and diagnostic values, reports a deliberate panic, and halts predictably.

### 3. Establish CPU exceptions and physical memory

- [ ] Install an IDT with handlers for CPU exceptions. Print the exception number and saved instruction pointer, then halt on an unhandled exception.
- [ ] Obtain a physical memory map from the bootloader (or use a clearly documented temporary QEMU memory range); reserve the kernel, boot data, and VGA/firmware regions.
- [ ] Implement a page-aligned physical frame allocator. Start with a bitmap or free list and expose allocate/free operations with bounds checks.
- [ ] Add allocator diagnostics that report free frames and detect exhaustion or double-free during development.
- [ ] Acceptance: intentionally trigger a divide-by-zero and an invalid opcode and see useful exception reports; allocate and free frames and verify counts return to the starting value.

### 4. Turn on paging safely

- [ ] Build page directory/table helpers for 4 KiB pages and document the initial virtual-address layout.
- [ ] Identity-map the kernel, its stack, boot information, VGA memory, and any code/data needed immediately after paging is enabled.
- [ ] Enable paging in `CR0`; keep the first mapping simple and avoid moving the kernel yet.
- [ ] Add map, unmap, and translate helpers with permission bits; invalidate the TLB when changing active mappings.
- [ ] Add a page-fault handler that reports the faulting address from `CR2` and the error code.
- [ ] Acceptance: the kernel continues printing after paging is enabled, a mapped address translates as expected, and an intentional unmapped access reports a page fault.

### 5. Add timer interrupts and task switching

- [ ] Remap and initialize the PIC, install IRQ handlers, and program the PIT to a modest fixed tick rate. Send end-of-interrupt acknowledgements.
- [ ] Introduce a task structure with saved registers, a dedicated kernel stack, state, and a function/argument entry point.
- [ ] First implement cooperative switching at explicit yield points; save and restore the required CPU state and switch stacks.
- [ ] Add a simple round-robin scheduler and idle task. Keep tasks in the same address space initially; do not mix process isolation into the first scheduler.
- [ ] Once cooperative switching is stable, use timer ticks to request preemption and switch at a safe interrupt-return boundary.
- [ ] Add basic synchronization (begin with interrupt-safe spinlocks or a simple mutex) and document which contexts may use each primitive.
- [ ] Acceptance: two tasks make visibly interleaved progress, a sleeping/blocked task resumes, and timer interrupts continue without corrupting state.

### 6. Add a small filesystem and file interface

- [ ] Define a narrow VFS interface for opening, reading, writing, listing, and closing files; start with a read-only or writable in-memory filesystem.
- [ ] Add directory and file nodes, path traversal, and clear error returns for missing paths and invalid operations.
- [ ] Populate a small initial RAM filesystem with a welcome message and a few text files so the shell has useful content immediately.
- [ ] Add tests or a boot-time self-check for create/write/read/list behavior and path edge cases.
- [ ] Only after the in-memory interface is stable, add a block-device abstraction and a simple on-disk format (for example, a fixed-size teaching filesystem). Keep disk format parsing separate from VFS path handling.
- [ ] Acceptance: the kernel can list files and read a known file through the same file API the shell will use; if writable storage is added, data survives a reboot in QEMU.

### 7. Add an interactive kernel shell

- [ ] Add keyboard input (start with PS/2 in QEMU) and a line editor supporting printable characters, backspace, and enter. Keep input handling separate from command parsing.
- [ ] Implement a prompt and tokenizer with a small, documented limit on line and argument sizes.
- [ ] Add `help`, `echo`, `clear`, `mem`, `tasks`, `ls`, and `cat` commands; route file commands through the VFS API.
- [ ] Report unknown commands and malformed arguments without crashing. Keep the shell in its own scheduled task if task switching is ready; otherwise run it in the kernel loop and move it later.
- [ ] Acceptance: from a fresh QEMU boot, a user can type commands, inspect memory/tasks, and list/read files.

### 8. Consolidate into a usable milestone

- [ ] Document the disk image layout, toolchain versions, build/run steps, serial setup, and known emulator assumptions.
- [ ] Add a clean-build smoke check that verifies the boot signature and starts QEMU; keep subsystem self-checks available behind a debug option.
- [ ] Write down the current limits (for example: one CPU, no user mode, no process isolation, limited storage) so new contributors know what is and is not implemented.
- [ ] Acceptance: another group member can clone the repository, build it using the written steps, boot the image, use the shell, and understand the subsystem boundaries from the code and docs.
