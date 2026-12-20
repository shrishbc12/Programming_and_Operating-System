# Programming_and_Operating-System

C programs and lab work for the **Programming and Operating System** module. The labs start with basic process concepts (PIDs, exit codes, user input), move on to how a program is laid out in memory (text, data, BSS, stack, heap), then cover functions, creating processes with `fork()`, and multi-threading with POSIX threads (`pthread`).

**Author:** Shrish Budhathoki

**Institution:** Softwarica College of IT & E-Commerce

**Programme:** BSc (Hons) Ethical Hacking and Cybersecurity

**Environment:** Kali Linux, `gcc`, `gdb`

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Lab Summary](#lab-summary)
3. [Requirements and Setup](#requirements-and-setup)
4. [Lab 2: Process Basics](#lab-2-process-basics)
5. [Lab 2.1: Process Information](#lab-21-process-information)
6. [Lab 3: Data Types and Memory Addresses](#lab-3-data-types-and-memory-addresses)
7. [Lab 3.1: Text and Data Segments](#lab-31-text-and-data-segments)
8. [Lab 3.2: BSS, Stack and Heap](#lab-32-bss-stack-and-heap)
9. [Lab 5: Functions](#lab-5-functions)
10. [Lab 6: Process Creation with fork()](#lab-6-process-creation-with-fork)
11. [Lab 8: POSIX Threads](#lab-8-posix-threads)
12. [Compile Everything at Once](#compile-everything-at-once)
13. [Concepts Covered](#concepts-covered)
14. [License](#license)

---

## Repository Structure

```
Programming_and_Operating-System/
├── README.md
├── LICENSE
│
├── lab2/                              Process basics
│   ├── alive.c                        Stays running for 30 seconds
│   ├── control.c                      Asks to continue, returns exit code
│   ├── exit.c                         Returns exit code from user's number
│   ├── identity.c                     Prints PID and parent PID
│   ├── input.c                        Reads a name and greets the user
│   └── outputs/                       Terminal logs of each program
│       ├── alive
│       ├── control
│       ├── exit
│       ├── identity
│       └── input
│
├── lab2.1/                            Process information
│   ├── proc_info.c                    PID, PPID, time, executable path
│   └── proc_info_output               Terminal log
│
├── lab3/                              Data types and memory addresses
│   ├── data_type_size.c               Size of each C data type
│   ├── pointer_memory_alloc.c         Stack pointer vs heap data
│   ├── variable_address.c             Address of variables in each region
│   └── output/                        Screenshots of the results
│       ├── data_type_size-output.png
│       ├── pointer_memory_alloc_output.png
│       └── variable_add_output.png
│
├── lab3.1/                            Text and data segments (GDB)
│   ├── demo2.c
│   └── demo2_output                   Terminal / GDB log
│
├── lab3.2/                            BSS, stack and heap (GDB)
│   ├── demo1.c
│   └── demo1_output                   Terminal / GDB log
│
├── lab5/                              Functions
│   ├── No_arg_No_return.c
│   ├── No_arg_with_return.c
│   ├── With_arg_No_return.c
│   ├── With_arg_With_return.c
│   └── all_output                     Terminal log of all four programs
│
├── lab6/                              Process creation
│   ├── process_approach.c
│   └── process_output                 Terminal log
│
└── lab8/                              POSIX threads
    ├── 1st.c                          Thread created without join
    ├── 2st.c                          Thread with pthread_join()
    ├── 3rd.c                          Main and child thread running concurrently
    ├── 4th.c                          Sequential execution
    ├── 5th.c                          Passing an argument to a thread
    ├── 6th.c                          Parallel execution with two threads
    └── output/                        Screenshots of the code and results
        ├── 1st_code.png, 1st_output.png
        ├── 2nd_code.png, 2nd_output.png
        ├── 3rd_code.png, 3rd_output.png
        ├── 4th_code.png, 4th_output.png
        ├── 5th_code.png, 5th_output.png
        └── 6th_code.png, 6th_output.png
```

> Files named `*_output`, and everything inside `lab2/outputs/`, are saved terminal sessions (commands and results), not executable programs.

---

## Lab Summary

| Lab | Topic | Programs | Main idea |
|-----|-------|----------|-----------|
| **2** | Process basics | `alive`, `identity`, `control`, `exit`, `input` | A running program is a process with a PID and an exit status |
| **2.1** | Process information | `proc_info` | Reading process details from the OS |
| **3** | Data types and memory | `data_type_size`, `variable_address`, `pointer_memory_alloc` | Where variables live: stack, heap, data/BSS |
| **3.1** | Text and data segments | `demo2` | Code, constants and initialised globals sit in different sections |
| **3.2** | BSS, stack and heap | `demo1` | Inspecting memory regions with GDB |
| **5** | Functions | 4 programs | Functions with and without arguments / return values |
| **6** | Process creation | `process_approach` | `fork()` and `wait()` with three child processes |
| **8** | POSIX threads | `1st` to `6th` | Creating, joining and timing threads; sequential vs parallel |

---

## Requirements and Setup

You need a Linux system (the labs were done on Kali Linux) with the GCC compiler and GDB.

```bash
# Check they are installed
gcc --version
gdb --version

# Install if missing (Debian / Ubuntu / Kali)
sudo apt update
sudo apt install build-essential gdb
```

Get the code:

```bash
git clone https://github.com/shrishbc12/Programming_and_Operating-System.git
cd Programming_and_Operating-System
```

The general pattern for every lab is (Lab 8 also needs `-lpthread`, see below):

```bash
cd labX                      # go into the lab folder
gcc file.c -o file           # compile
./file                       # run
```

---

## Lab 2: Process Basics

**Goal:** Understand that every running program is a *process* with its own ID (PID), a parent process (PPID), and an *exit status* that it hands back to the OS.

**Folder:** `lab2/`  |  **Saved outputs:** `lab2/outputs/`

```bash
cd lab2
```

### `alive.c`: a process you can find while it runs
Prints "I am starting...", sleeps for 30 seconds (one `sleep(1)` per loop), then prints "I am finished.".

```bash
gcc alive.c -o alive
./alive
```

While it is running, open a **second terminal** and look for it:

```bash
ps aux | grep alive
```

Expected output of the program:

```
I am starting...
I am finished.
```

> Run the `ps` command within the 30 seconds, otherwise the process has already ended and only the `grep` line shows up.

### `identity.c`: PID and parent PID
Uses `getpid()` and `getppid()` to print the process's own ID and its parent's ID, then sleeps for 20 seconds so you can check it from another terminal.

```bash
gcc identity.c -o identity
./identity
```

In a **second terminal**, use the PID that was printed:

```bash
ps -p <PID> -o pid,ppid,cmd
```

Example output:

```
My PID is: 383060
My Parent PID is: 45245
Sleeping for 20 seconds...
```

The parent PID is usually your shell (bash/zsh), since the shell started the program.

### `control.c`: choosing the exit code
Prints its PID and asks `Do you want to continue? (1 for Yes, 0 for No)`. Entering `1` prints "Continuing...", waits 5 seconds and returns `0`. Anything else prints "Exiting..." and returns `1`.

```bash
gcc control.c -o control
./control
echo $?        # shows the exit code of the last program
```

### `exit.c`: success and failure status
Asks for a number. A positive number prints `Success` and returns `0`; zero or negative prints `Failure` and returns `1`.

```bash
gcc exit.c -o exit
./exit
echo $?
```

Try `2` (exit code `0`) and then `-10` (exit code `1`) and compare `echo $?` each time.

### `input.c`: reading from standard input
Reads a single word with `scanf` and greets the user.

```bash
gcc input.c -o input
./input
```

```
Enter your name: shrish
Hello, shrish! Welcome to OS Class.
```

> `scanf("%s", ...)` stops at the first space, so enter a single word.

**What to observe:** exit code `0` means success and non-zero means failure, and `ps` lets you see processes that are currently running.

---

## Lab 2.1: Process Information

**Goal:** Collect several pieces of process information in one program.

**Folder:** `lab2.1/`  |  **Saved output:** `lab2.1/proc_info_output`

### `proc_info.c`
Prints the process ID, parent process ID, the current local time, and the executable path (`/proc/self/exe`).

```bash
cd lab2.1
gcc proc_info.c -o proc_info
./proc_info
```

Example output:

```
=== Process Information ===
My Process ID (PID): 388462
Parent Process ID: 383078
Current Time: Mon Dec 14 11:52:21 2026
Executable Path: /proc/self/exe
```

The saved log also shows how to find where functions such as `printf` and `getpid` are declared:

```bash
grep "printf" /usr/include/stdio.h | head -2
grep "getpid" /usr/include/unistd.h | head -2
```

**What to observe:** `/proc/self/exe` is a special Linux path that always points to the program currently running.

---

## Lab 3: Data Types and Memory Addresses

**Goal:** See how big each data type is and which memory region each kind of variable lives in.

**Folder:** `lab3/`  |  **Screenshots:** `lab3/output/`

```bash
cd lab3
```

### `data_type_size.c`: size of data types
Uses `sizeof` to print the size in bytes of `char`, `int`, `float`, `double`, `long` and a pointer.

```bash
gcc data_type_size.c -o data_type_size
./data_type_size
```

On a typical 64-bit Linux system: `char` = 1, `int` = 4, `float` = 4, `double` = 8, `long` = 8, pointer = 8 bytes.

### `variable_address.c`: where each variable lives
Declares a global (`global_var`), an uninitialised global (`bss_var`), a local variable (`local_var`), a static local (`local_static`), and a `malloc`'d value (`heap_var`), and prints the address of each.

```bash
gcc variable_address.c -o variable_address
./variable_address
```

| Variable | Region |
|----------|--------|
| `global_var` (initialised global) | Data segment |
| `bss_var` (uninitialised global) | BSS |
| `local_static` (static local) | Data segment |
| `local_var` (normal local) | Stack |
| `heap_var` (the pointer itself) | Stack |
| `*heap_var` (the data it points to) | Heap |

### `pointer_memory_alloc.c`: pointer on the stack, data on the heap
Allocates an `int` with `malloc`, stores `30` in it, and prints the address of the pointer (stack), the address of the data (heap), and the stored value.

```bash
gcc pointer_memory_alloc.c -o pointer_memory_alloc
./pointer_memory_alloc
```

**What to observe:** addresses change between runs because of address space layout randomisation (ASLR). Stack addresses look very different from heap addresses, and globals sit at low addresses near the program's code.

---

## Lab 3.1: Text and Data Segments

**Goal:** Locate code, read-only constants and initialised global data in memory.

**Folder:** `lab3.1/`  |  **Saved log:** `lab3.1/demo2_output`

### `demo2.c`
- `data_global_var`, an initialised global, lives in the **data** section.
- `text_string_literal`, a string constant, lives in **read-only data** (`.rodata`).
- `check_execution()`, a function, lives in the **text** (code) section.

The program prints all three addresses, runs the function, and has a comment marking where to set a breakpoint.

Compile with debug symbols (`-g`) and run:

```bash
cd lab3.1
gcc -g demo2.c -o demo2
./demo2
```

To inspect it in GDB:

```bash
gdb ./demo2
(gdb) break 22        # breakpoint near the end of main
(gdb) run
(gdb) print &data_global_var
(gdb) info proc mappings
(gdb) quit
```

Check the line number in your copy of the file with `grep -n "Breakpoint here" demo2.c`, since a different editor may shift lines.

---

## Lab 3.2: BSS, Stack and Heap

**Goal:** Locate uninitialised global data (BSS), local variables (stack) and dynamic memory (heap).

**Folder:** `lab3.2/`  |  **Saved log:** `lab3.2/demo1_output`

### `demo1.c`
- `bss_global_var`, an uninitialised global, lives in **BSS** (it defaults to `0`).
- `stack_local_var`, a local variable set to `42`, lives on the **stack**.
- `heap_ptr`, memory from `malloc` holding `99`, lives on the **heap**.

```bash
cd lab3.2
gcc -g demo1.c -o demo1
./demo1
```

To inspect it in GDB:

```bash
gdb ./demo1
(gdb) break 23        # breakpoint just before the printf calls
(gdb) run
(gdb) print &bss_global_var
(gdb) print &stack_local_var
(gdb) print heap_ptr
(gdb) info proc mappings
(gdb) quit
```

**What to observe:** BSS is near the program image, the heap is a separate region that grows upward, and the stack is a high address region.

---

## Lab 5: Functions

**Goal:** Practice the four basic forms of a C function.

**Folder:** `lab5/`  |  **Saved log:** `lab5/all_output`

| File | Function | Arguments | Return | Output |
|------|----------|-----------|--------|--------|
| `No_arg_No_return.c` | `print_something()` | No | No | `No arguments and No return!` |
| `No_arg_with_return.c` | `get_fixed_number()` | No | Yes (`42`) | `Got: 42` |
| `With_arg_No_return.c` | `print_sum(5, 3)` | Yes | No | `Sum is: 8` |
| `With_arg_With_return.c` | `add(5, 3)` | Yes | Yes (`8`) | `Result: 8` |

```bash
cd lab5

gcc No_arg_No_return.c -o No_arg_No_return
gcc No_arg_with_return.c -o No_arg_with_return
gcc With_arg_No_return.c -o With_arg_No_return
gcc With_arg_With_return.c -o With_arg_With_return

./No_arg_No_return
./No_arg_with_return
./With_arg_No_return
./With_arg_With_return
```

**What to observe:** `void` means nothing is returned, and a function that returns a value lets `main` store and reuse it.

---

## Lab 6: Process Creation with fork()

**Goal:** Create several child processes that work at the same time, and make the parent wait for all of them.

**Folder:** `lab6/`  |  **Saved log:** `lab6/process_output`

### `process_approach.c`
The parent calls `fork()` three times. Each child runs `calculate_sum` and exits:

| Child | Calculation |
|-------|-------------|
| 1 | `10 + 5 = 15` |
| 2 | `50 + 25 = 75` |
| 3 | `100 + 200 = 300` |

The parent calls `wait(NULL)` three times so it only finishes after all three children are done.

```bash
cd lab6
gcc process_approach.c -o process_approach
./process_approach
```

Expected output:

```
[Parent Process] Forking children to perform parallel calculations...

[Child Process 1] Math: 10 + 5 = 15
[Child Process 2] Math: 50 + 25 = 75
[Child Process 3] Math: 100 + 200 = 300

[Parent Process] All children finished their work. Exiting.
```

**What to observe:** the children run as separate processes, so the order of the three "Child Process" lines can change between runs. A child must `return` or `exit` itself, otherwise it would continue running the parent's code and fork more processes.

---

## Lab 8: POSIX Threads

**Goal:** Create threads with the `pthread` library, make the main thread wait for them, pass data to a thread, and compare sequential and parallel execution time.

**Folder:** `lab8/`  |  **Screenshots:** `lab8/output/`

| File | What it shows |
|------|---------------|
| `1st.c` | A thread is created but `main()` returns first, so the thread usually never prints |
| `2st.c` | `pthread_join()` makes `main()` wait for the thread |
| `3rd.c` | Main thread and child thread each run a 5-iteration loop at the same time |
| `4th.c` | Sequential: the same function runs twice on one thread (two loops of 100,000,000 increments) |
| `5th.c` | Passing an `int` to a thread through a `void *` argument |
| `6th.c` | Parallel: the same two loops run in two threads |

Compile with the pthread library:

```bash
cd lab8
gcc 1st.c -o 1_program -lpthread
./1_program
```

Repeat for the other files (`2st.c`, `3rd.c`, `4th.c`, `5th.c`, `6th.c`).

### `1st.c`: thread created without join
`pthread_create()` returns immediately. When `main()` reaches `return 0;` the whole process exits and kills the child thread.

```
main thread is running
```

### `2st.c`: waiting with `pthread_join()`
`pthread_join(thread1, NULL)` blocks `main()` until the thread finishes, and releases the thread's resources.

```
main thread is running
thread 1 is running
```

### `3rd.c`: concurrent execution
Both threads sleep one second per iteration, so their messages are mixed together and the whole run takes about 5 seconds, not 10.

### `5th.c`: passing an argument
The address of `value` is passed as `void *` and cast back to `int *` inside the thread. The variable must stay in scope until the thread finishes.

```
Value is 10
```

### `4th.c` and `6th.c`: sequential vs parallel
Both programs do the same work: two variables are each incremented 100,000,000 times (`value` starts at 10, `value1` at 100). Run both with `time` to compare:

```bash
gcc 4th.c -o 4th_program -lpthread
gcc 6th.c -o 6th_program -lpthread
time ./4th_program
time ./6th_program
```

Both print the same final values:

```
Value is 100000010
Value is 100000100
```

followed by `Sequential: ...` or `Parallel: ...`. In the parallel version the two `Value is` lines can appear in either order.

**What to observe:** `pthread_create()` does not wait, `pthread_join()` does. The parallel version does about the same total CPU work as the sequential one, but on a multi-core machine its wall-clock (`real`) time is roughly half.

---

## Compile Everything at Once

From the root of the repository, this compiles every program into a `build/` folder:

```bash
mkdir -p build
for f in lab*/*.c; do
  gcc -g "$f" -o "build/$(basename "${f%.c}")" -lpthread
done
ls build
```

Then run any of them, for example `./build/identity`.

---

## Concepts Covered

- Processes, PIDs and parent/child relationships (`getpid`, `getppid`)
- Exit status codes and `echo $?`
- Standard input and output (`printf`, `scanf`)
- Process memory layout: text, read-only data, data, BSS, stack, heap
- Pointers and dynamic memory (`malloc`, `free`)
- Function types in C (with/without arguments and return values)
- Process creation and synchronisation (`fork`, `wait`)
- Threads with `pthread_create` and `pthread_join`, concurrency vs parallelism, and measuring speedup with `time`
- Passing arguments to a thread with `void *`
- Compiling with `gcc` and debugging with `gdb`

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
