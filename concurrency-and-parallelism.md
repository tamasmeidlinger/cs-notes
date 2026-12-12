# Concurrency and Parallelism

# Foundations

## Program, Process, and Thread

### Program
A **program** is a set of instructions stored on a computer. It is passive until executed.

### Process
A **process** is a running instance of a program.

A process has its own:
- Virtual address space (memory).
- Process ID (PID).
- Open files and other OS resources.
- One or more threads.

Each process normally has its own isolated virtual address space.

### Thread
A **thread** is an independent execution path within a process.

An **execution path** is the sequence of instructions that a thread follows as it executes a program. It represents an independent flow of execution through the program.

A process starts with at least one thread, usually called the **main thread**. It can create additional threads.

Each thread has its own:
- Instruction pointer: identifies the next instruction to execute.
- CPU registers: hold the thread's current execution state.
- Call stack: keeps track of its active function calls.

Threads within the same process share:
- Process memory, including objects allocated in the heap.
- Open files and other process resources.

**Important:** Threads share memory but have independent execution paths. They can make progress independently, even though they may access the same data.

### Process vs. Thread

| Process | Thread |
|---|---|
| Running instance of a program. | Execution path within a process. |
| Has its own virtual address space. | Shares its process's address space. |
| Has its own process resources. | Shares many process resources. |
| Contains one or more threads. | Belongs to a process. |

**Task vs. Thread:** A task is a general term for a unit of work. A thread is an execution entity managed by the OS. A task may be executed by a thread or managed by a higher-level system such as `asyncio`.

## CPU Cores and Logical CPUs

### CPU core
A physical processing unit capable of executing instructions.

Multiple physical cores allow multiple instruction streams to execute simultaneously.

### Logical CPU (hardware thread)
A logical CPU is an execution context exposed by a physical CPU core.

Technologies such as Intel Hyper-Threading and AMD SMT allow one physical core to expose multiple logical CPUs.

For example, a CPU may have:
- 4 physical cores.
- 8 logical CPUs.

Two logical CPUs sharing one physical core are not equivalent to two independent physical cores. They share some execution resources.

### Scheduler
The **OS scheduler** decides which runnable threads receive CPU time and on which logical CPUs.

The scheduler generally schedules individual threads, not entire processes as indivisible units.

For example, two processes with two threads each give the scheduler four threads it can potentially schedule.

## Thread Execution and Context Switching

A CPU core can execute a limited number of instruction streams at a time.

When multiple threads need CPU time, the scheduler decides which thread gets to run.

### Context switch

A **context switch** happens when the CPU stops executing one thread and switches to another.

Conceptually, the OS:
1. Saves the current thread's execution state.
2. Selects another runnable thread.
3. Restores that thread's execution state.
4. Continues executing it.

The saved state includes information such as CPU registers and the instruction pointer.

Context switching allows multiple threads to share CPU time, but it introduces some overhead.

## Call Stack and Heap

These are two important memory concepts.

### Call stack
The **call stack** keeps track of active function calls.

Each function call creates a **stack frame** containing information needed for that function's execution, such as local execution state and return information.

The call stack follows **LIFO (Last In, First Out)**: the most recently called function finishes first.

Each thread has its own call stack. This allows threads to execute different functions independently.

### Heap
The **heap** is memory used for dynamically allocated objects.

Unlike the call stack, heap allocations are not managed in a simple LIFO order. Objects can remain in memory as long as they are still needed and referenced.

In Python:
- Objects such as lists, dictionaries, and instances are generally allocated on the heap.
- Variable names are references to objects.
- An object can remain alive after the function that created it has returned, as long as a reference to it still exists.

**Important:** The heap is a memory allocation concept, not necessarily a physical region shaped like a pile. Also, Python's implementation details mean you should not assume that every local variable is stored directly on the traditional OS call stack.

## Process Memory and Virtual Memory

### Virtual address space

Every process has its own **virtual address space**: the range of virtual memory addresses it can use.

The same virtual address can refer to different physical memory locations in different processes.

```text
Process A                  Process B

Virtual address 0x1000     Virtual address 0x1000
        |                          |
        v                          v
Physical memory X         Physical memory Y
```

This provides **process isolation**: one process normally cannot directly access another process's private memory.

Processes can deliberately share memory through mechanisms such as shared memory mappings, but this requires explicit setup.

### Memory mapping
**Memory mapping** connects a region of virtual memory to some backing storage, such as:
- Physical RAM.
- A file.
- Shared memory.
- Anonymous memory.

**Backing storage** is the place where the actual data behind a memory mapping comes from or is stored.

For example, when a virtual memory region is mapped:

- **RAM**: The mapping is backed by physical memory.
- **File**: The mapping corresponds to data in a file on disk.
- **Anonymous memory**: Memory not backed by a specific file, typically used for things like heap allocations.

A process uses virtual addresses. The OS and hardware handle how those addresses correspond to physical memory.

### MMU, page tables, and TLB

**MMU (Memory Management Unit):** CPU hardware that translates virtual addresses into physical addresses.

**Page tables:** Data structures maintained by the OS that describe how virtual memory pages map to physical memory or other backing storage.

**TLB (Translation Lookaside Buffer):** A CPU cache that stores recently used address translations, making them faster to access.

The relationship:
1. The OS creates and maintains page tables.
2. The CPU's MMU uses the page tables to translate virtual addresses.
3. The TLB caches recent translations to avoid repeatedly looking them up.

**In other words:** The OS manages the mappings; the MMU performs address translation in hardware.

### Pages and page faults

Virtual memory is divided into fixed-size blocks called **pages**.

A common page size on x86-64 Linux is 4 KB.

A **page fault** occurs when a process accesses a virtual memory page that requires OS handling.

A page fault is not necessarily an error. For example, the OS might need to:
- Load a page into RAM.
- Create a new memory mapping.
- Handle an invalid memory access.

### Demand paging
The OS does not necessarily load all of a process's memory into physical RAM when the process starts.

Instead, memory pages can be brought into RAM when they are needed. This is called **demand paging**.

### Inspecting process memory on Linux

```bash
# View a process's memory mappings
cat /proc/<PID>/maps

# View process memory information
cat /proc/<PID>/status
```

In `/proc/<PID>/status`:

- `VmSize`: total virtual memory size.
- `VmRSS`: memory currently resident in physical RAM.

## How a Program Starts

A simplified Linux startup sequence:

1. The shell receives a command to execute a program.
2. The shell asks the OS to create a process, commonly using `fork()` or a related mechanism.
3. The child process calls `execve()` to load the requested executable.
4. The OS establishes the process's execution environment and initial thread.
5. The Python interpreter starts.
6. Python executes the script.
7. The OS scheduler gives the thread CPU time to execute.

The CPU executes machine instructions. In CPython, the interpreter executes Python bytecode, using its own machine-code implementation.

### Important Linux system calls

| System call | Purpose |
|---|---|
| `fork()` | Creates a child process. |
| `execve()` | Replaces the current process's program image with another program. |
| `clone()` | Creates a Linux task with configurable resource sharing; used to implement processes and threads. |

A few important details:

- **`fork()`** typically uses copy-on-write. Parent and child initially share physical memory pages, but modifications cause separate copies to be made when necessary.
- **`execve()`** replaces the current process's program image. The process PID normally stays the same.
- **`clone()`** allows Linux to configure which resources are shared between tasks. This is how Linux supports thread-like and process-like creation.

A **program image** is the in-memory representation of a program that the OS loads into a process for execution.

### System calls

A **system call** is an interface through which a program requests a service from the OS kernel.

Examples include:
- Opening files.
- Creating processes.
- Communicating through network sockets.
- Mapping memory.

System calls are OS interfaces, not features of the C programming language.

Python, C, Rust, and other languages can use system calls directly or through libraries and runtime functions.

For example, Python's `open()` function eventually uses OS interfaces to access a file.

---

# Concurrency and Parallelism

## Sequential Execution

**Sequential execution** means one task completes before the next task begins.

```text
Time -->

Task A: [---------]
Task B:            [---------]
Task C:                       [---------]
```

If each task takes 5 seconds, the total execution time is 15 seconds.

## Concurrency

**Concurrency** means multiple tasks can make progress during overlapping periods of time.

One task does not necessarily have to wait for another task to finish completely before it can make progress.

Concurrency does not require multiple CPU cores.

### Concurrency on one CPU core

A single core can switch between multiple threads:

```text
Time -->

Thread A: [Run]       [Run]       [Run]
Thread B:      [Run]       [Run]
```

The threads take turns using the CPU. This is called **interleaved execution**.

Only one thread executes at a time on that core, but both threads make progress during the same overall period.

## Parallelism

**Parallelism** means multiple tasks execute at the same time.

This requires multiple execution resources, such as separate CPU cores.

```text
CPU Core 1: [Task A----------------]
CPU Core 2: [Task B----------------]
```

### Concurrency vs. Parallelism

| Concurrency | Parallelism |
|---|---|
| Tasks make progress during overlapping periods. | Tasks execute at the same instant. |
| Does not require multiple cores. | Requires multiple execution resources. |
| Can use interleaved execution. | Uses simultaneous execution. |

**Key relationship:**
- Parallelism can provide concurrency.
- Concurrency does not require parallelism.

A program can be concurrent without being parallel.

## OS Scheduling and Thread States

The OS scheduler generally schedules individual threads.

A thread can be in different states:

| State | Meaning |
|---|---|
| Running | Currently executing on a CPU. |
| Runnable | Ready to execute but waiting for CPU time. |
| Blocked / Waiting | Cannot continue until something happens. |

### Example: A thread waiting for network data

1. A thread requests network data.
2. The data has not arrived yet.
3. The thread becomes blocked.
4. The scheduler selects another runnable thread.
5. Network data arrives.
6. The OS wakes the waiting thread.
7. The thread becomes runnable and can execute again when scheduled.

**Important:** A blocked thread does not continuously consume CPU time while waiting.

This allows the CPU to work on other tasks while one thread waits.

### Waiting vs. preemption

These are different situations:

- **Waiting:** A task cannot continue until an event occurs, such as network data arriving.
- **Preemption:** The scheduler takes CPU time away from a running task so another task can run.

A preempted thread can remain runnable. A blocked thread must wait for the event it needs before becoming runnable again.

## Preemptive vs. Cooperative Scheduling

These are two ways execution can be handed from one task to another.

### Preemptive scheduling

The scheduler can interrupt a running thread and give CPU time to another thread.

The running thread does not need to voluntarily give up control.

This is how normal OS thread scheduling works.

### Cooperative scheduling

A task voluntarily suspends its execution at specific points, allowing another task to run.

The task must cooperate by yielding control.

Python's `asyncio` uses cooperative scheduling.

| Preemptive | Cooperative |
|---|---|
| Scheduler can interrupt a running task. | Task voluntarily suspends. |
| Used by normal OS thread scheduling. | Used by `asyncio` coroutines. |
| Does not require the task to cooperate to be interrupted. | Requires tasks to reach suspension points. |

## Coroutines and the Event Loop

### Coroutine

A **coroutine** is a function that can pause its execution and resume later, allowing other tasks to run in the meantime.

In Python, `async def` defines a coroutine function.

Calling a coroutine function creates a coroutine object; it does not immediately execute the function body.

### Event loop

An **event loop** is a scheduler that manages and runs coroutines.

It:
1. Runs a ready coroutine.
2. Lets it execute until it finishes or suspends.
3. Runs another ready coroutine.
4. Resumes suspended coroutines when they are ready.

Many coroutines can share a single OS thread.

### Example

```python
import asyncio

async def download_file(name, seconds):
    print(f"{name}: Starting download")

    await asyncio.sleep(seconds)  # Simulates waiting for network data

    print(f"{name}: Download finished")


async def main():
    await asyncio.gather(
        download_file("File A", 3),
        download_file("File B", 1)
    )

asyncio.run(main())
```

Expected output:

```
File A: Starting download
File B: Starting download
File B: Download finished
File A: Download finished
```

**Important:** `await` does not always mean the coroutine will suspend for a noticeable amount of time. If the awaited operation is already ready, execution may continue immediately.

### Coroutine vs. Thread

| Coroutine | Thread |
|---|---|
| Managed by an event loop. | Managed by the OS scheduler. |
| Usually cooperatively scheduled. | Normally preemptively scheduled. |
| Many can share one OS thread. | Has its own execution stack. |
| Suspends at `await` points. | Can be interrupted by the OS scheduler. |

## I/O and Network Communication

### I/O (Input/Output)

I/O means communicating with something outside the CPU's immediate execution.

Examples:
- Network communication.
- Reading or writing files.
- Database queries.
- Reading user input.

I/O operations often involve waiting.

### What happens during network communication?

Network data can arrive even when the application thread is not running.

A simplified sequence:

1. The network interface card (NIC) receives network packets.
2. Hardware can use **DMA (Direct Memory Access)** to transfer data into system memory without the CPU copying every byte.
3. The OS network stack processes the packets.
4. Received data becomes available in socket buffers.
5. A waiting application thread or event loop can be notified when data is ready.
6. The application reads the data when it gets CPU time.

A NIC does not necessarily have a general-purpose CPU. It has specialized hardware for network communication; advanced NICs may also perform additional processing.

## Why Concurrency Is Useful

Imagine downloading three files.

**Sequential approach:**

```text
Download A: [----- 5 seconds -----]
Download B:                         [----- 5 seconds -----]
Download C:                                                   [----- 5 seconds -----]

Total: approximately 15 seconds
```

**Concurrent approach:**

```text
Download A: [----- 5 seconds -----]
Download B: [----- 5 seconds -----]
Download C: [----- 5 seconds -----]

Total: approximately 5 seconds
```

This concurrent example assumes the downloads can overlap without a significant bandwidth bottleneck. Actual completion times depend on network conditions and available resources.

The main advantage is that the program can make progress on other tasks while one task is waiting.

The CPU does not necessarily perform more calculations. Instead, the program overlaps waiting periods.

### I/O-bound vs. CPU-bound

**I/O-bound workload:** Spends a significant amount of time waiting for input or output operations.

Examples:
- Downloading files.
- Making HTTP requests.
- Querying databases.

**CPU-bound workload:** Spends most of its time performing calculations.

Examples:
- Mathematical computations.
- Image processing.
- Data transformations.

Concurrency is especially useful for I/O-bound workloads. CPU-bound workloads may benefit from parallel execution, depending on the language and execution model.

# Shared Memory and Synchronization

## Shared vs. Isolated Memory

### Shared Memory

Threads belonging to the same process share its memory.

This means multiple threads can access the same objects and data, such as global variables and objects allocated on the heap.

Each thread still has its own:
- Call stack.
- Local execution state.
- CPU registers and instruction pointer.

```text
Process
  |
  +-- Shared memory
  |     |
  |     +-- Global variables
  |     +-- Heap objects
  |
  +-- Thread A
  |     +-- Own call stack
  |
  +-- Thread B
        +-- Own call stack
```

**Important:** Threads can access the same shared objects, but each thread has its own execution path and local function state.

### Isolated Memory

Processes normally have separate virtual address spaces.

```text
Process A                 Process B
  |                         |
  +-- Memory A              +-- Memory B
  |                         |
  +-- Thread A              +-- Thread B
```

One process cannot normally access another process's private memory directly.

Processes can deliberately communicate through **IPC (Inter-Process Communication)** mechanisms, such as:
- Queues.
- Pipes.
- Shared memory.
- Sockets.

**Key distinction:**

| Threads | Processes |
|---|---|
| Share process memory. | Normally have isolated memory. |
| Can directly access shared objects. | Need IPC to communicate. |
| Communication is relatively straightforward. | Communication generally requires additional mechanisms. |

---

## Race Conditions

A **race condition** occurs when the outcome of a program depends on the timing or order of operations performed by multiple execution paths.

It commonly occurs when multiple threads access and modify shared data without proper synchronization.

### Example: Shared Counter

Imagine two threads incrementing the same counter:

```python
counter = 0

# Thread A
counter += 1

# Thread B
counter += 1
```

You might expect the final result to be `2`.

However, `counter += 1` is a read-modify-write operation. Conceptually, it involves three steps:

1. Read the current value.
2. Add 1.
3. Write the new value.

The operations could interleave like this:

```text
Initial counter = 0

Thread A: Reads counter  → 0
Thread B: Reads counter  → 0
Thread A: Adds 1         → 1
Thread B: Adds 1         → 1
Thread A: Writes 1
Thread B: Writes 1

Final counter = 1  ❌
```

Both threads read the original value before either writes its result.

One increment is effectively lost.

This is called a **lost update**.

### Key Terms

| Term | Meaning |
|---|---|
| Race condition | Outcome depends on timing or execution order. |
| Shared data | Data accessible by multiple execution paths. |
| Read-modify-write | Reading data, changing it, and writing it back. |
| Lost update | One operation overwrites another operation's result. |
| Synchronization | Coordinating access to shared resources. |

---

## Critical Sections

A **critical section** is a part of code that accesses shared data or resources and needs protection against unsafe concurrent access.

Using the counter example:

```python
counter += 1
```

The read-modify-write operation is the critical section because another thread interfering with it could cause a race condition.

### Why protect it?

We want to prevent multiple threads from interfering with each other's operations.

```text
Thread A                Thread B
   |                       |
Acquire lock            WAIT
   |                       |
Read counter               |
   |                       |
Modify counter             |
   |                       |
Write counter              |
   |                       |
Release lock               |
                           |
                        Acquire lock
                           |
                        Modify counter
                           |
                        Release lock
```

Only one thread should execute the protected section at a time.

### Related Terms

| Term | Meaning |
|---|---|
| Shared resource | Data or resource accessed by multiple threads. |
| Critical section | Code that accesses a shared resource and requires protection. |
| Synchronization | Mechanisms used to coordinate access. |
| Mutual exclusion | Ensuring only one thread at a time enters a protected section. |

---

## Mutexes and Locks

A **mutex (mutual exclusion)** is a synchronization mechanism that ensures only one thread at a time can access a protected critical section.

Think of it as a key to a room: only the thread holding the key can enter.

### Python Example

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter

    with lock:
        counter += 1
```

### How It Works

1. `threading.Lock()` creates a lock.
2. `with lock:` attempts to acquire it.
3. If another thread holds the lock, this thread waits.
4. Once acquired, the thread executes the critical section.
5. When execution leaves the `with` block, the lock is automatically released.

Using `with` is recommended because the lock is released even when an exception occurs inside the block.

### Important Terms

| Term | Meaning |
|---|---|
| Lock | Synchronization mechanism controlling access. |
| Acquire | Attempt to obtain the lock. |
| Release | Make the lock available again. |
| Mutual exclusion | Only one thread can enter the protected section at a time. |

**Important:** All threads accessing the same shared data must follow the same locking protocol. A lock only protects against interference from threads that respect that lock.

---

## Atomic Operations

An **atomic operation** is an operation that happens as one indivisible unit.

Indivisible means another thread cannot interfere halfway through the operation or observe a partially completed result.

### Example: Incrementing a Counter

```python
counter += 1
```

Although it looks like one operation, it conceptually involves:
1. Reading the counter.
2. Adding 1.
3. Writing the result.

We should not assume this entire sequence is atomic.

### How Does a Lock Help?

```python
with lock:
    counter += 1
```

The lock protects the entire sequence, preventing other cooperating threads from entering the same critical section simultaneously.

This makes the sequence effectively indivisible relative to threads using the same lock.

### Key Distinction

| Term | Meaning |
|---|---|
| Atomicity | An operation behaves as one indivisible unit. |
| Lock | A mechanism that coordinates access to shared resources. |
| Critical section | Code that needs protection from concurrent interference. |

**Important:** A lock does not turn the underlying operation into a hardware atomic instruction. It provides mutual exclusion around the code.

Also, Python's GIL does not guarantee that every multi-step operation is thread-safe. Proper synchronization is still necessary.

---

## Deadlocks

A **deadlock** occurs when two or more threads wait indefinitely for resources held by each other, preventing any of them from continuing.

### Example

Imagine two threads and two locks:

- Thread A acquires Lock 1.
- Thread B acquires Lock 2.
- Thread A requests Lock 2 but must wait for B.
- Thread B requests Lock 1 but must wait for A.

```text
Thread A                  Thread B
   |                         |
Acquire Lock 1          Acquire Lock 2
   |                         |
Request Lock 2          Request Lock 1
   |                         |
   +------ WAIT  WAIT ------+
             |
          DEADLOCK
```

Neither thread can proceed because each is waiting for the other.

### Four Conditions for Deadlock

A deadlock requires these four conditions to exist simultaneously:

| Condition | Meaning |
|---|---|
| Mutual exclusion | A resource can only be used by one thread at a time. |
| Hold and wait | A thread holds one resource while waiting for another. |
| No preemption | A resource cannot simply be taken away from its holder. |
| Circular wait | Threads form a circular chain of waiting for each other's resources. |

### Preventing Deadlocks

One common technique is **consistent lock ordering**.

For example, always acquire Lock 1 before Lock 2.

This prevents threads from acquiring the same locks in opposite orders, eliminating that particular circular-wait situation.

### Important Distinction

- Race condition: The outcome depends on execution timing.
- Deadlock: Threads are stuck waiting for resources.

---

## Starvation and Livelock

These are two other problems that can occur in concurrent programs.

### Starvation

**Starvation** occurs when a thread waits indefinitely because other threads repeatedly get access to the resources it needs.

Example:
- Thread A needs a lock.
- Threads B and C repeatedly acquire that lock.
- Thread A keeps waiting and never gets a chance.

The thread isn't necessarily deadlocked; it simply doesn't get its turn.

### Livelock

**Livelock** occurs when threads keep reacting to each other, changing their states, but none makes meaningful progress.

Imagine two people trying to pass each other in a hallway:
- Person A moves left.
- Person B also moves left.
- Both move right.
- Both move left again.

They're active, but neither gets past the other.

### Comparison

| Problem | What happens? |
|---|---|
| Deadlock | Threads are stuck waiting for each other. |
| Starvation | A thread never gets sufficient access to a resource. |
| Livelock | Threads remain active but make no progress. |

**Remember:**
- Deadlock = stuck.
- Starvation = overlooked.
- Livelock = moving but getting nowhere.

---

## Semaphores

A **semaphore** is a synchronization mechanism that controls how many threads can access a resource simultaneously.

Unlike a mutex, which allows only one thread at a time, a semaphore can allow multiple threads.

### Example: Limited Resource Capacity

Imagine a service that allows a maximum of three simultaneous connections.

We can use a semaphore initialized with three permits:

```python
import threading
import time

semaphore = threading.Semaphore(3)

def access_resource():
    with semaphore:
        print("Using resource")
        time.sleep(2)
        print("Finished")

threads = [
    threading.Thread(target=access_resource)
    for _ in range(6)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

### How It Works

- `Semaphore(3)` creates three available permits.
- Each thread must acquire a permit before entering.
- Once three threads have acquired permits, additional threads must wait.
- When a thread exits the `with` block, its permit is released.
- Another waiting thread can proceed.

A semaphore maintains a counter of available permits.

### Mutex vs. Semaphore

| Mutex / Lock | Semaphore |
|---|---|
| Allows one thread at a time. | Can allow multiple threads. |
| Protects exclusive access. | Limits concurrent access. |
| Controls access to a critical section. | Controls the number of simultaneous users. |

**Remember:** A mutex protects exclusive access; a semaphore controls capacity.

---

## Condition Variables

A **condition variable** allows threads to wait until a particular condition becomes true, rather than repeatedly checking it.

It is useful when one thread depends on another thread performing an action.

### Example: Waiting for Data

Imagine a consumer thread that needs data from a producer thread.

```python
import threading
import time

condition = threading.Condition()
data_ready = False

def consumer():
    global data_ready

    with condition:
        while not data_ready:
            condition.wait()

        print("Data is ready!")

def producer():
    global data_ready

    time.sleep(2)

    with condition:
        data_ready = True
        condition.notify()

consumer_thread = threading.Thread(target=consumer)
producer_thread = threading.Thread(target=producer)

consumer_thread.start()
producer_thread.start()

consumer_thread.join()
producer_thread.join()
```

### How It Works

1. Consumer acquires the condition's lock.
2. It checks whether data is ready.
3. Since it isn't, `condition.wait()` releases the lock and makes the consumer wait.
4. Producer acquires the lock and makes the data ready.
5. Producer calls `condition.notify()` to wake a waiting thread.
6. Consumer wakes up and reacquires the lock.
7. Consumer checks the condition again and continues.

### Important Methods

| Method | Purpose |
|---|---|
| `wait()` | Releases the lock and waits for notification. Reacquires the lock when awakened. |
| `notify()` | Wakes one waiting thread. |
| `notify_all()` | Wakes all waiting threads. |

### Why Use `while` Instead of `if`?

A notification does not guarantee that the condition is still true when the thread wakes up.

A thread should always check the condition again while holding the lock.

It may also wake up without a notification, which is called a **spurious wakeup**.

**Remember:**
- A lock protects access to shared data.
- A condition variable coordinates when threads should wait and resume.

---

## Producer-Consumer Pattern

The **Producer-Consumer pattern** is a design where one or more producers generate tasks or data, and one or more consumers process them.

They communicate through a shared queue.

### Example

Imagine a download manager:

- Producer: Finds URLs and adds download tasks to a queue.
- Consumer: Takes URLs from the queue and downloads files.

```text
Producer(s)
    |
    v
  [Queue]
    |
    v
Consumer(s)
```

### Python Example

Python provides `queue.Queue`, which is thread-safe.

```python
import threading
import queue
import time

tasks = queue.Queue()

def producer():
    for i in range(5):
        tasks.put(f"Task {i}")
        print(f"Produced Task {i}")

    tasks.put(None)  # Stop signal

def consumer():
    while True:
        task = tasks.get()

        try:
            if task is None:
                break

            print(f"Processing {task}")
            time.sleep(1)

        finally:
            tasks.task_done()

consumer_thread = threading.Thread(target=consumer)
producer_thread = threading.Thread(target=producer)

consumer_thread.start()
producer_thread.start()

producer_thread.join()
tasks.join()
consumer_thread.join()
```

### Important Queue Methods

| Method | Purpose |
|---|---|
| `put()` | Adds an item to the queue. |
| `get()` | Retrieves an item; waits if the queue is empty. |
| `task_done()` | Signals that a retrieved item has been processed. |
| `join()` | Waits until all queued tasks have been marked as done. |

### Why Use a Queue?

`queue.Queue` handles synchronization internally:

- Multiple threads can safely add and retrieve items.
- Consumers wait when the queue is empty.
- Producers can wait if a bounded queue is full.

You don't need to manually implement locks and condition variables for ordinary queue operations.

### Backpressure

**Backpressure** means slowing down producers when consumers cannot keep up.

A bounded queue can help:

```python
tasks = queue.Queue(maxsize=10)
```

The queue can hold at most 10 items. Once full, a producer calling `put()` must wait until space becomes available.

**Remember:** Producers generate work, consumers process work, and the queue coordinates communication.

---

## Thread Safety

**Thread safety** means that code or a data structure can be used by multiple threads concurrently without causing incorrect behavior.

### Example: Thread-Safe Queue

Python's `queue.Queue` is thread-safe.

Multiple threads can call `put()` and `get()` concurrently without implementing their own locks.

A normal shared variable, however, may need protection:

```python
counter = 0

def increment():
    global counter
    counter += 1
```

Calling `increment()` from multiple threads can cause a race condition.

Using a lock protects it:

```python
import threading

lock = threading.Lock()

def increment():
    global counter

    with lock:
        counter += 1
```

### Important Distinction

| Term | Meaning |
|---|---|
| Thread-safe | Safe to use concurrently from multiple threads. |
| Not thread-safe | Concurrent use can produce incorrect behavior. |
| Synchronization | Mechanisms used to coordinate concurrent access. |

**Important:** Thread safety is a property of code or an operation. A thread-safe data structure does not automatically make every sequence of operations involving it thread-safe.

For example, checking whether a queue is empty and then separately retrieving an item is not necessarily safe as a combined operation when multiple consumers are involved.

**Remember:** Thread safety is achieved by designing code to handle concurrent access correctly, often with locks, queues, and other synchronization mechanisms.

---

## Memory Visibility and Ordering

These concepts explain how changes made by one thread become visible to other threads.

### Memory Visibility

**Memory visibility** means whether one thread can see changes made to shared data by another thread.

For example:

```python
data = None

# Thread A
data = "Hello"

# Thread B
print(data)
```

Thread B needs to see Thread A's update to `data`.

Synchronization mechanisms such as locks help ensure that changes are properly visible between threads.

### Memory Ordering

**Memory ordering** concerns the order in which memory operations become visible to other threads.

Compilers and CPUs can sometimes reorder operations internally for performance, provided the behavior remains valid under the applicable memory rules.

Synchronization mechanisms establish the ordering guarantees that concurrent programs need.

### How Do Locks Help?

When threads use the same lock:

1. Thread A acquires the lock.
2. Thread A modifies shared data.
3. Thread A releases the lock.
4. Thread B acquires the same lock.
5. Thread B can safely observe the changes made by A.

This is one reason synchronization is important beyond simply preventing simultaneous modifications.

### Key Distinctions

| Concept | Meaning |
|---|---|
| Memory visibility | Whether another thread can see a change. |
| Memory ordering | The order in which memory operations become visible. |
| Synchronization | Mechanisms that coordinate access and establish visibility and ordering guarantees. |

**Remember:** Synchronization isn't only about preventing two threads from modifying data simultaneously. It's also about ensuring threads see consistent and properly ordered data.

---
