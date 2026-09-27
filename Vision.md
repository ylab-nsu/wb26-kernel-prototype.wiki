# Problem intorduction
There are several educational projects that help first year students study computing platforms at different levels of abstraction at the Faculty of Information Technologies (FIT) in NSU:
- CdM processors family, which help students learn common ISA implementation practices
- Cocas assembler and linker, with that students can study how to use assembly language to programm the platform built on top of ISA in order to process data and manage I/O
- CdM-16 LLVM back-end with C and Rust frontends, that help students to explore the process of translation between high-level programming languages and assembly

On their second year students begin studying operating systems. There is no simple example of an operating system to study and explore how it works, modify or even try to write some components.

But an OS for this purpose is already being developed by Nikolay Repin and Timofey Khrapovitskiy. It has following key features:
- Written in Rust for memory safety guarantees
- Microkernel architecture
- Message-oriented
- Lockless concurrency
- Extensive use of Rust futures for I/O drivers
- Platform-agnostic, primarily for RISC-V

# Goals

The first goal of our project is to bring the OS kernel to the state when it can run multiple userspace processes and provide them an API to interact with I/O. To achieve this we will:
- Implement processes and threads API
- Impletent device management subsystem
- Finish and integrate existing drivers
- Finish APIs for instants, durations and timers

After that we will create facilities for student to explore the OS and to try to implement some of its' components themselves:
- Demo of OS components working on the hardware
- Tasks for students to complete:
  - Implementing drivers
  - Implementing OS subsystems (e.g. scheduler, executable loader)