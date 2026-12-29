# Threads and Multithreading Laboratory

## Student Information
- Name: Guido Manfred G. Mejos
- Section: 
- Date: December 29, 2026

## Laboratory Description
This laboratory demonstrates thread creation, multithreading, thread coordination, and shared-resource management using Python.

## Completed Tasks
1. Single Thread
2. Multiple Threads
3. Thread Synchronization using join()
4. Shared Resource Management using Lock()

## Learning Outcomes
- Create and execute threads.
- Demonstrate concurrent execution.
- Explain thread coordination.
- Apply locks to protect shared resources.

## Answers to Guide Questions

### Part 2: Task 1 – Single Thread
1. **What is the purpose of `threading.Thread()`?**
   It creates a new thread object and assigns a target function (`display_numbers`) to run separately from the main thread.
2. **What happens when `start()` is executed?**
   It launches the thread and schedules it to execute the target function concurrently with the main program.
3. **What is the purpose of `join()`?**
   It pauses the calling (main) thread until the target thread finishes executing, ensuring proper order of completion.
4. **What happens if `join()` is removed?**
   The main thread does not wait for `t1` to finish, so `"Program completed."` prints immediately before the numbers finish printing.

### Part 3: Task 2 – Multiple Threads
1. **How many threads are created in the program?**
   Two worker threads (`t1` and `t2`) are explicitly created, running alongside the default main thread (3 threads total).
2. **Do the two threads execute independently?**
   Yes. Once started, both `t1` and `t2` run their loops independently and overlap their `time.sleep(1)` wait periods.
3. **Why might the output order change when the program is executed again?**
   The operating system's thread scheduler determines which thread gets CPU time and in what order, so switching between `t1` and `t2` is non-deterministic.
4. **What is the difference between sequential and concurrent execution?**
   In sequential execution, one task must finish before the next begins (~10 seconds total here). In concurrent execution, tasks make progress over overlapping time periods (~5 seconds total here).

### Part 4: Task 3 – Thread Synchronization Using `join()`
1. **Why does the main program wait when `join()` is used?**
   `t1.join()` tells the main thread to pause until thread `t1` terminates, ensuring `"Main program continues."` runs only after `"Download completed."`.
2. **What happens when `join()` is removed?**
   The main thread continues immediately without waiting for `download_file()` to finish, printing `"Main program continues."` while the download is still running.
3. **In what situations is thread synchronization necessary?**
   Whenever a following step depends on a thread's result or completion—such as waiting for a file download, database query, or background computation before processing data or exiting.

### Part 5: Task 4 – Managing Shared Resources Using Thread Locks
1. **What is a shared resource?**
   Any variable, memory space, file, or hardware resource that multiple threads can read from or write to simultaneously (here, the global variable `counter`).
2. **What is a race condition?**
   A bug that occurs when multiple threads access and modify shared data at the same time, causing the final outcome to depend on unpredictable execution timing (leading to lost updates).
3. **What is the purpose of `threading.Lock()`?**
   It enforces mutual exclusion, allowing only one thread at a time to acquire the lock and modify the shared resource while others wait.
4. **What is a critical section?**
   The block of code that accesses or modifies a shared resource (here, `counter += 1`) and must not be executed by more than one thread simultaneously.
5. **Why is synchronization important when multiple threads access shared data?**
   Without synchronization, interleaved read-modify-write operations can overwrite each other and corrupt the data. Synchronization keeps shared state accurate and predictable.

### Section VII: Final Review Questions
1. **What is the difference between a process and a thread?**
   A process is an independent program in execution with its own memory space and resources. A thread is the smallest unit of execution inside a process; threads within the same process share memory and resources, making them lighter and faster to create and switch between.
2. **What are the advantages of using multithreading?**
   Better responsiveness, faster completion of I/O-bound tasks by overlapping wait times, efficient resource sharing within a single process, and lower overhead compared to spawning multiple processes.
3. **How does multithreading improve application responsiveness?**
   It offloads slow or blocking operations (like downloads or network requests) to background threads so the main thread remains free to handle user input and UI updates without freezing.
4. **What is the difference between concurrency and parallelism?**
   Concurrency means managing multiple tasks by interleaving their progress over overlapping time periods (possible on a single core). Parallelism means physically executing multiple tasks at the exact same instant (requires multiple CPU cores).
5. **Why is a lock necessary when multiple threads access shared data?**
   To prevent race conditions and ensure operations on shared data are atomic—only one thread modifies the data at a time so no updates are lost or corrupted.
6. **What might happen if a thread is not properly synchronized?**
   The program can suffer from race conditions, corrupted or inconsistent data, premature termination before background work finishes, or deadlocks if locks are misused.
7. **Can multiple threads execute simultaneously on a single-core processor? Explain.**
   Not truly at the exact same instant. A single-core CPU executes one thread at a time and rapidly switches between them (context switching), creating the illusion of simultaneous execution (concurrency rather than true parallelism).
8. **How does the operating system manage kernel-level threads?**
   The OS kernel maintains thread control blocks (TCBs) for each thread, tracks their states (ready, running, blocked/waiting), schedules them across CPU cores using scheduling algorithms, and handles context switching and synchronization primitives.

---

## Execution Screenshots

### Task 1: Single Thread
<img width="272" height="160" alt="Screenshot 2026-12-29 180101" src="https://github.com/user-attachments/assets/fb86c24d-d1d6-4179-bd14-8a63a55904a5" />

### Task 2: Multiple Threads
<img width="258" height="260" alt="Screenshot 2026-12-29 180442" src="https://github.com/user-attachments/assets/e114839b-4e9d-4fa6-8136-638391866d99" />

### Task 3: Thread Synchronization using join()
<img width="260" height="116" alt="Screenshot 2026-12-29 180539" src="https://github.com/user-attachments/assets/81db2005-cfee-4c02-b6d8-1ed0ffa96191" />

### Task 4: Shared Resource Management using Lock()
<img width="242" height="56" alt="Screenshot 2026-12-29 180642" src="https://github.com/user-attachments/assets/d905895c-dd3e-4df0-9fd3-5f5660f16185" />





