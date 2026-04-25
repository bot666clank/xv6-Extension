Hi! This project extends the xv6 operating system with lightweight versions of two Linux performance tools: strace and perf. The goal was to better understand what’s happening inside a running program by adding tracing and profiling directly at the OS level.

What it does
- Adds strace-style system call tracing to xv6
- Adds perf stat-style profiling with core performance counters
- Tracks things like syscall activity, execution time, page faults, and context switches

perf: A lightweight profiling tool to track context switches, page faults, and time spent in user mode.

perf Output:
<img width="537" height="317" alt="Screenshot 2026-04-25 at 9 56 45 AM" src="https://github.com/user-attachments/assets/70da1e1a-ada3-45af-89e0-5257829d2d62" />

strace: A tracing tool that logs system call activity for a running program

strace Output:
<img width="262" height="499" alt="Screenshot 2026-04-25 at 9 57 08 AM" src="https://github.com/user-attachments/assets/d11fa713-a8e1-4ee1-a145-424270abef0e" />

Tools used: C, xv6 (Unix-like teaching OS), kernel development, system calls, scheduling, interrupts
