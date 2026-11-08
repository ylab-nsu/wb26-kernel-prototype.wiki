# Authors

- Andrey Eliseev [@aelsi2](https://github.com/aelsi2)
- Matvey Zenin [@Proletcultist](https://github.com/proletcultist)
- Vladimir Markidonov [@PytoByte](https://github.com/pytobyte),
- Nikolay Mashkin [@LookAsLukas](https://github.com/lookaslukas)

# Introduction

First year students of NSU FIT CS&SD study digital platforms using the CDM-8 and CDM-16 educational processors as simplified models for real processors. A logical follow-up to the digital platforms course is the operating systems course taken in the second year. Instead of an educational OS, tasks are completed on Illumos, a real Unix-like operating system. This comes with a disadvantage in that it is difficult for inexperienced students to look inside the operating system and understand its inner workings. Illumos has a huge codebase with many moving parts, and there is legacy code which does not stand as a good example for studying. This is why it would be practical to develop an educational operating system which would have a small, easy to understand codebase, suitable for studying. The development of such an operating system has already started, but the project currently consists of a lot of disconnected parts that don’t work together. Our goal is to refine the existing code and bring the OS to a state where it can host an interactive shell that lets the user launch programs in separate processes and observe the kernel’s inner behavior.

# Glossary

- OS – a set of programs including the kernel and userspace programs that manage computer resources and provide a way to perform useful computations and communicate with the user via external devices.
- Privileged processor mode – the processor mode that allows the running program full access to the hardware.
- Unprivileged processor mode – the processor mode that does not allow the running program direct access to the hardware and arbitrary memory locations.
- Kernel – the part of the operating system running in the privileged processor mode.
- Userspace programs – programs that run in the unprivileged processor mode.
- QEMU – machine emulator that can create a complete software-based hardware environment and launch a guest OS in it 
- User process – a userspace program with one or more threads running sequentially in an isolated address space, with the associated kernel data structures required to support it.
- Driver – a part of the kernel responsible for providing a restricted and uniform API for interacting with hardware devices or kernel services to user processes.
- System calls (syscalls) – a restricted mechanism for userspace programs to call kernel code.

# Actors

1. Student – a person who studies operating systems, using our OS as an example

# Functional requirements

The operating system kernel must be able to launch (via system calls) and run multiple user processes simultaneously. It must have extensive logging with separate configurable (via system calls) verbosity levels for different subsystems. It must also provide a system call for accessing the logs.

## UC #1 – Boot up the OS

<table>
  <tr>
    <td><b>Actor</b></td>
    <td>Student</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td>Launch the OS.</td>
  </tr>
  <tr>
    <td><b>Preconditions</b></td>
    <td>
      <ol>
        <li>The student has QEMU installed.</li>
        <li>The student has the OS image.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Main flow</b></td>
    <td>
      <ol>
        <li>The student launches a virtual machine in QEMU providing the OS image.</li>
        <li>The kernel initializes its internal structures and services.</li>
        <li>The kernel discovers devices emulated by QEMU.</li>
        <li>The kernel matches available drivers to discovered devices, initializes and attaches them to these devices.</li>
        <li>The kernel launches an interactive shell as a userspace process that uses syscalls to read and write to the UART port emulated by QEMU.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Alternative flows</b></td>
    <td>
      <b>A1: Internal fatal error</b>
      <ol>
        <li>The kernel prints an error message, processor context and stack trace to the UART port.</li>
      </ol>
    </td>
  </tr>
</table>

## UC #2 – Launch multiple processes

<table>
  <tr>
    <td><b>Actor</b></td>
    <td>Student</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td>Create multiple processes and observe their lifecycle in the kernel.</td>
  </tr>
  <tr>
    <td><b>Preconditions</b></td>
    <td>The system, and an interactive shell must be running (see UC#1).</td>
  </tr>
  <tr>
    <td><b>Main flow</b></td>
    <td>
      <ol>
        <li>The student starts multiple programs via the shell.</li>
        <li>The student sets the kernel log level with the command line utility.</li>
        <li>The student opens the kernel log.</li>
        <li>
          The kernel outputs to this log messages containing information about:
          <ul>
            <li>Process lifetime events – creation, completion.</li>
            <li>Process scheduling – a separate log message for each reschedule event, and the cause (e.g. on timer, on syscall).</li>
          </ul>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Alternative flows</b></td>
    <td>
      <b>A1: Internal fatal error</b>
      <ol>
        <li>The kernel prints an error message, processor context and stack trace to the UART port.</li>
      </ol>
      <b>A2: An error occurred when starting up or running the program</b>
      <ol>
        <li>The system prints an error message to the system logs.</li>
        <li>The process terminates.</li>
        <li>The shell shows an error code.</li>
      </ol>
    </td>
  </tr>
</table>

## UC #3 – Observe interactions between a process and the kernel

<table>
  <tr>
    <td><b>Actor</b></td>
    <td>Student</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td>Create a program and observe how it interacts with the kernel.</td>
  </tr>
  <tr>
    <td><b>Preconditions</b></td>
    <td>
      <ol>
        <li>The student writes their own program compatible with the OS.</li>
        <li>The student transfers the application binary to target storage (e.g. SD card)</li>
        <li>The operating system and a shell is running (see UC#1)</li>
        <li>Target storage available for reading in the operating system.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Main flow</b></td>
    <td>
      <ol>
        <li>The student starts the program via the shell.</li>
        <li>The OS creates a process, loads the program, and executes it.</li>
        <li>The kernel logs all interactions with the program.</li>
        <li>The student observes the program output and exit code in the shell.</li>
        <li>The student uses a command line utility to print the system logs.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Alternative flows</b></td>
    <td>
      <b>A1: Internal fatal error</b>
      <ol>
        <li>The kernel prints an error message, processor context and stack trace to the UART port.</li>
      </ol>
      <b>A2: An error occurred when starting up or running the program</b>
      <ol>
        <li>The system prints an error message to the system logs.</li>
        <li>The process terminates.</li>
        <li>The shell shows an error code.</li>
      </ol>
    </td>
  </tr>
</table>

## UC #4 – Implement a driver

<table>
  <tr>
    <td><b>Actor</b></td>
    <td>Student</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td>Write and test a driver.</td>
  </tr>
  <tr>
    <td><b>Preconditions</b></td>
    <td>
      <ol>
        <li>The student has a template for a driver implementation and a userspace program to test the driver implementation.</li>
        <li>The student writes their own driver using a template.</li>
        <li>The student statically links the kernel with the driver.</li>
        <li>The system, and an interactive shell must be running (see UC#1).</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Main flow</b></td>
    <td>
      <ol>
        <li>The student starts the program that tests the driver implementation via shell.</li>
        <li>The testing program outputs the test results.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Alternative flows</b></td>
    <td>
      <b>A1: Internal fatal error</b>
      <ol>
        <li>The kernel prints an error message, processor context and stack trace to the UART port.</li>
      </ol>
      <b>A2: An error occurred when starting up or running the program</b>
      <ol>
        <li>The system prints an error message to the system logs.</li>
        <li>The process terminates.</li>
        <li>The shell shows an error code.</li>
      </ol>
    </td>
  </tr>
</table>

# Non-functional requirements

- Code style requirements:
    - Unsafe code is localized to low-level modules where it is necessary and hidden behind safe abstractions.
    - Platform-specific logic is localized to a single library.
- The operating system provides a system call wrapper library for userspace programs written in Rust.
- The operating system runs on QEMU RISC-V 64-bit guest.

