# xv6-riscv: Priority and Lottery Scheduling

An extension of MIT's [xv6-riscv](https://github.com/mit-pdos/xv6-riscv) teaching kernel, built as an Operating Systems course project at Amirkabir University of Technology.

## What I added
- **Priority scheduler:** priorities 0–100 (lower runs first, default 50), round-robin among ties
- **Lottery scheduler:** the next process is chosen by a random ticket draw (default 1 ticket; children inherit their parent's tickets)
- **System calls:** `getpinfo`, `setpriority`, `settickets`
- **User programs:** `ps`, `chpri`, and tests `ps_test`, `priority_test`, `lottery_test`

The main changes are in `kernel/proc.c` and `kernel/sysproc.c`.

## Build and run
Requires a RISC-V toolchain and QEMU. Use `CPUS=1` to compare schedulers, and run `make clean` when switching between them.

```bash
make clean && make qemu CPUS=1                      # round-robin (default)
make clean && make qemu CPUS=1 SCHEDULER=PRIORITY
make clean && make qemu CPUS=1 SCHEDULER=LOTTERY
```

Inside xv6:

```bash
ps
chpri <pid> <priority>
priority_test
lottery_test
ps_test
```

## Results
Turnaround time in ticks on a single core (one sample run each).

**Priority scheduler**

| Priority   | 10 | 30 | 50 / 50   | 70  | 90  |
|------------|----|----|-----------|-----|-----|
| Turnaround | 29 | 57 | 114 / 115 | 142 | 169 |

**Lottery scheduler**

| Tickets    | 150 | 115 | 80 / 80   | 45  | 10  |
|------------|-----|-----|-----------|-----|-----|
| Turnaround | 78  | 99  | 125 / 127 | 146 | 164 |

## Limitations
The priority scheduler has no aging, so low-priority processes can starve.

---
The original xv6 documentation is in [README](README).
