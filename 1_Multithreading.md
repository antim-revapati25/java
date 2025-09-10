# 🚀 Deep Dive into Multithreading and Process/Thread Concepts in Java

This document explains all important concepts you mentioned: **Process,
Threads, JVM, Memory Model, Program Counter, OS Scheduling, Context
Switching, Multithreading, Benefits, Challenges, Best Practices**.\
The content is structured for a GitHub repository with **Markdown
formatting**, diagrams, code snippets, and detailed explanations.

------------------------------------------------------------------------

## 🏗️ 1. Process in Java

-   A **process** is an independent unit of execution with its own
    memory space and system resources.
-   In Java, when we run:

``` bash
javac Test.java   # compilation → generates bytecode
java Test         # execution → starts a new JVM process
```

➡️ A new **JVM instance** is created → assigned memory (Heap, Method
area, Stack) and system resources.\
➡️ This process runs independently of other processes.

### Key Points:

-   Each process has its own JVM.
-   Processes do not share memory with each other (they are isolated).
-   Inter-Process Communication (IPC) is needed if two processes need to
    talk.

👉 Yes, one Java program **can have multiple processes** if launched
multiple times or by using `ProcessBuilder` API in Java.

------------------------------------------------------------------------

## 🧵 2. What is a Thread?

-   A **thread** is the smallest unit of execution within a process.
-   A Java process always starts with **one default thread** → the
    **main thread**.
-   More threads can be created to achieve **concurrency**.

### Example

``` java
class MyTask extends Thread {
    public void run() {
        System.out.println("Running task in " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        MyTask t1 = new MyTask();
        MyTask t2 = new MyTask();
        t1.start();
        t2.start();
    }
}
```

🔑 **Threads inside the same process share memory (Heap, Code, Data
segments) but have their own private resources (Stack, PC, Registers).**

------------------------------------------------------------------------

## 🗂️ 3. JVM Memory Model

Each process (JVM instance) divides memory into several areas:

  --------------------------------------------------------------------------
  Memory Area            Shared Between Threads?          Description
  ---------------------- -------------------------------- ------------------
  **Code Segment**       ✅ Yes                           Stores compiled
                                                          bytecode
                                                          (read-only).
                                                          Shared by all
                                                          threads.

  **Data Segment**       ✅ Yes                           Stores global &
                                                          static variables.
                                                          Requires
                                                          synchronization.

  **Heap**               ✅ Yes                           Stores objects
                                                          created with
                                                          `new`. Shared.
                                                          Synchronization
                                                          needed.

  **Stack**              ❌ No                            Each thread has
                                                          its own stack for
                                                          local variables
                                                          and method calls.

  **Registers**          ❌ No                            Temporary CPU
                                                          storage for
                                                          execution. Each
                                                          thread has its
                                                          own.

  **Program Counter      ❌ No                            Each thread has
  (PC)**                                                  its own PC that
                                                          tracks the current
                                                          instruction.
  --------------------------------------------------------------------------

### 🔎 Code Execution Flow in JVM

``` mermaid
flowchart TD
    A["Java Source Code (.java)"] --> B["javac Compiler"]
    B --> C["Bytecode (.class)"]
    C --> D["JVM - Java Virtual Machine"]
    D --> E["Class Loader"]
    E --> F["Bytecode Verifier"]
    F --> G["Interpreter + JIT Compiler"]
    G --> H["Native Machine Code Execution"]

```

------------------------------------------------------------------------

## 📍 4. Program Counter (PC)

-   Each thread has a **Program Counter (PC)** register.\
-   It holds the **address of the next instruction** to be executed.\
-   After each instruction executes → PC increments.

👉 In **context switching**, PC ensures the thread resumes exactly where
it left off.

**Example analogy:**\
Imagine reading a book 📖 with a bookmark → The bookmark = Program
Counter.

------------------------------------------------------------------------

## ⚙️ 5. OS Scheduling & Context Switching

-   A **single-core CPU** can run only **one thread at a time**.
-   The **OS Scheduler** decides which thread gets CPU time.
-   Algorithms like **Round Robin**, **Priority Scheduling** are used.

### Context Switching Steps

1.  Save current thread state (Registers, Stack Pointer, PC).
2.  Load next thread state.
3.  Continue execution from the saved PC.

👉 On a **multi-core CPU**, multiple threads can run truly in parallel.

------------------------------------------------------------------------

## 🌐 6. Multithreading in Java

-   **Definition**: Running multiple threads inside one JVM process that
    share memory and resources.
-   Two ways to create threads:
    1.  Extending `Thread` class\
    2.  Implementing `Runnable` interface

### Example: Runnable

``` java
class MyTask implements Runnable {
    public void run() {
        System.out.println("Task executed by " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyTask());
        Thread t2 = new Thread(new MyTask());
        t1.start();
        t2.start();
    }
}
```

------------------------------------------------------------------------

## ⚡ 7. Benefits of Multithreading

-   ✅ **Improved Performance** → tasks can run concurrently.\
-   ✅ **Responsiveness** → UI remains smooth (background tasks run in
    threads).\
-   ✅ **Resource Sharing** → threads within a process share memory
    efficiently.\
-   ✅ **Scalability** → better CPU utilization on multi-core systems.

------------------------------------------------------------------------

## ⚠️ 8. Challenges of Multithreading

-   ❌ **Race Conditions** → multiple threads accessing shared data
    without sync.\
-   ❌ **Deadlocks** → threads waiting forever for resources.\
-   ❌ **Data Inconsistency** → without proper synchronization.\
-   ❌ **Debugging Difficulty** → bugs appear only under high load.\
-   ❌ **Overhead** → synchronization and context switching cost CPU
    time.

------------------------------------------------------------------------

## 📊 9. Thread Lifecycle in Java

``` mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNABLE: start()
    RUNNABLE --> RUNNING: CPU picks thread
    RUNNING --> BLOCKED: waiting for resource
    RUNNING --> WAITING: wait() called
    RUNNING --> TERMINATED: run() ends
    WAITING --> RUNNABLE: notify()/notifyAll()
    BLOCKED --> RUNNABLE: resource available
```

------------------------------------------------------------------------

## 🛠️ 10. Best Practices

-   ✅ Use **Executor Framework** (`ExecutorService`,
    `ThreadPoolExecutor`) instead of manual threads.\
-   ✅ Synchronize only critical sections (`synchronized`,
    `ReentrantLock`).\
-   ✅ Use **concurrent collections** (`ConcurrentHashMap`,
    `CopyOnWriteArrayList`).\
-   ✅ Minimize locking to avoid bottlenecks.\
-   ✅ Handle exceptions in threads properly.\
-   ✅ Test under real workloads.

------------------------------------------------------------------------

# ✅ Final Summary

-   **Process** → Independent program with own JVM and memory.\
-   **Thread** → Lightweight unit inside process, shares memory but has
    its own stack, registers, and PC.\
-   **JVM Memory Model** → Code/Data/Heap shared; Stack/Registers/PC
    private.\
-   **Program Counter (PC)** → Bookmark for current instruction, enables
    context switching.\
-   **Scheduler** → OS decides execution order, context switches between
    threads.\
-   **Multithreading** → Achieves concurrency, but needs synchronization
    to avoid issues.\
-   **Best Practices** → Use modern frameworks, synchronize wisely, test
    under load.

------------------------------------------------------------------------
