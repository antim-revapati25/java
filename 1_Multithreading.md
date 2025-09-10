# Multithreading in Java – Deep Dive

This document is a **detailed, structured explanation** of Java's multithreading and process concepts.  
It covers processes, JVM execution, memory model, threads, scheduling, context switching, and comparisons with multiprocessing.

---

## 1. Process vs Thread

### Process
- A **process** is an instance of a program that is being executed.  
- Each process has its own memory, resources, and JVM instance (in case of Java).  
- Example: Running `java Test` starts a new process with its own JVM.

### Thread
- A **thread** is the smallest unit of execution within a process.  
- Threads are also called **lightweight processes** because they share resources of the parent process.  
- Each process starts with **one thread (the `main` thread)**. From there, multiple threads can be created to run tasks concurrently.

```mermaid
flowchart TD
    A["Program Execution"] --> B["Process"]
    B --> C["Main Thread"]
    C --> D["User-created Threads"]
```

👉 **Key Difference**:  
- **Processes** don’t share memory with each other.  
- **Threads** share memory of the process they belong to.

---

## 2. Can One Java Program Have Multiple Processes?

Yes ✅.  
- If you start the same `.class` file multiple times (e.g., `java Test` in different terminals), **each execution is a separate process**.  
- Each process has its **own JVM instance** and **own memory allocation**.

---

## 3. How Java Code Executes

The journey from `.java` file to machine code:  

```mermaid
flowchart TD
    A["Java Source Code (.java)"] --> B["javac Compiler"]
    B --> C["Bytecode (.class)"]
    C --> D["JVM Instance (Process)"]
    D --> E["Class Loader"]
    E --> F["Bytecode Verifier"]
    F --> G["Interpreter + JIT Compiler"]
    G --> H["Native Machine Code Execution"]
```

Steps:  
1. `javac Test.java` → Compiles source code into **bytecode**.  
2. `java Test` → Starts a new **process** with its own **JVM instance**.  
3. JVM loads classes, verifies bytecode, and uses **JIT Compiler** to translate into native machine code for execution.

---

## 4. Java Memory Model (Inside a Process)

Each JVM process gets memory divided into different segments:  

### 4.1 Code Segment (Shared)
- Contains compiled bytecode / native code.  
- **Read-only**.  
- Shared among all threads of a process.

### 4.2 Data Segment (Shared)
- Stores **global and static variables**.  
- Shared by all threads in a process.  
- Requires **synchronization** to prevent race conditions.

### 4.3 Heap (Shared)
- Stores objects created using `new`.  
- Shared by all threads of a process.  
- Needs **synchronization** to avoid data inconsistency.

### 4.4 Stack (Thread-Specific)
- Each thread has its **own stack**.  
- Stores **method calls, local variables, return addresses**.  
- Not shared.

### 4.5 Registers (Thread-Specific)
- CPU registers used during execution.  
- Each thread has its own registers.  
- Used for fast execution and **context switching**.

### 4.6 Program Counter (PC) (Thread-Specific)
- Keeps track of the **current instruction** being executed.  
- Each thread has its own PC.  
- Updated after every instruction is executed.  
- On **context switch**, the PC is saved and restored.

```mermaid
flowchart LR
    A["Process Memory"] --> B["Code Segment (Shared)"]
    A --> C["Data Segment (Shared)"]
    A --> D["Heap (Shared)"]
    A --> E["Stack (Per Thread)"]
    A --> F["Registers (Per Thread)"]
    A --> G["Program Counter (Per Thread)"]
```

---

## 5. Thread Scheduling & Context Switching

### 5.1 OS Scheduler
- The **Operating System (OS)** decides which thread runs at what time.  
- Scheduling is needed because most CPUs have limited cores.

### 5.2 Context Switching
- If only **1 CPU core** exists, threads run **concurrently** (taking turns).  
- The OS saves the state of a thread (**registers + PC**) when switching to another thread.  
- Later, it restores the saved state to resume execution.

👉 Example:  
- Thread1 finishes 50% of its task → switched out.  
- Thread2 runs → switched out.  
- Thread1 resumes from where it left off (thanks to saved PC + registers).

```mermaid
sequenceDiagram
    participant CPU
    participant Thread1
    participant Thread2

    CPU->>Thread1: Execute 50%
    CPU-->>Thread1: Save state (Registers + PC)
    CPU->>Thread2: Start execution
    CPU-->>Thread2: Save state
    CPU->>Thread1: Resume execution
```

### 5.3 Multi-core CPU
- If multiple cores exist, threads can run **in true parallelism**.  
- Example: Thread1 on Core1, Thread2 on Core2.

---

## 6. Multithreading in Java

### Definition
Multithreading = Running **multiple threads within the same process**, sharing resources like memory but running independently.

### Benefits
- ✅ Improved performance (parallelism).  
- ✅ Better responsiveness.  
- ✅ Resource sharing reduces overhead.  

### Challenges
- ❌ Concurrency issues (race conditions, deadlocks).  
- ❌ Synchronization overhead.  
- ❌ Harder to test/debug.  

---

## 7. Multithreading vs Multiprocessing

| Feature            | Multithreading | Multiprocessing |
|--------------------|----------------|-----------------|
| Memory Sharing     | Shared memory within a process | Independent memory for each process |
| Overhead           | Low (lightweight) | High (heavyweight) |
| Communication      | Easier (shared memory) | Harder (inter-process communication) |
| Failure Impact     | Crash of one thread can affect process | Independent failures |
| Example            | Java Threads | Multiple JVM instances |

```mermaid
flowchart LR
    A["Single Process"] --> B["Thread1"]
    A --> C["Thread2"]
    A --> D["Thread3"]

    E["Multiple Processes"] --> F["Process 1"]
    E --> G["Process 2"]
    E --> H["Process 3"]
```

---

## 8. Summary

- **Process** = Independent execution unit with its own memory & JVM.  
- **Thread** = Lightweight execution unit inside a process.  
- **Memory Model**: Code/Data/Heap are shared; Stack/Registers/PC are private to each thread.  
- **Context Switching** lets threads share CPU time.  
- **Multithreading** improves performance but introduces concurrency challenges.  
- **Multiprocessing** isolates processes but uses more resources.

---
