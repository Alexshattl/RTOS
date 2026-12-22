[RTOS (English).md](https://github.com/user-attachments/files/36701514/RTOS.English.md)
# **Introduction to RTOS** 

An explanatory guide to the 12-video series by Shawn Hymel (DigiKey) 

This document explains every video in the “Introduction to RTOS” playlist published by DigiKey. The series teaches the core ideas of real-time operating systems with FreeRTOS on an ESP32 board programmed from the Arduino IDE. Each video builds on the previous one: it begins with what an RTOS is, moves through tasks, scheduling and memory, then through the tools tasks use to cooperate (queues, mutexes, semaphores, timers, interrupts), then through the bugs that arise (deadlock, starvation, priority inversion), and ends with multi-core systems. 

For each video you will find what it covers, a diagram, the key ideas, the functions it uses, the demo, a short code example and the challenge set at the end. The code examples are my own condensed illustrations of each video’s idea for an ESP32 in the Arduino IDE, not copies of the author’s sketches; the full demos, challenges and solutions are in the series repository. Snippets after Part 2 reuse the `app_cpu` constant defined there. Code for the whole series (demos, challenges and solutions) is at github.com/ShawnHymel/introductionto-rtos. 

### **Series at a glance** 

|**Part**|**Title**|**Main topic**|**Length**|**Published**|
|---|---|---|---|---|
|1|What is a Real-Time<br>Operating System?|RTOS vs. super loop, tasks and<br>threads|11:34|Jan 4, 2021|
|2|Getting Started with<br>FreeRTOS|Setting up and creating the first task|11:46|Jan 11,<br>2021|
|3|Task Scheduling|Preemption, task states, context<br>switching|10:59|Jan 18,<br>2021|
|4|Memory Management|Static, stack and heap; stack overflow|10:40|Jan 25,<br>2021|
|5|Queue|Passing data safely between tasks|12:01|Feb 8,<br>2021|
|6|Mutex|Race conditions and mutual exclusion|13:44|Feb 15,<br>2021|
|7|Semaphore|Counting, binary and signalling|12:07|Feb 22,<br>2021|
|8|Software Timer|Timers that call your code later|12:59|Mar 8,<br>2021|
|9|Hardware Interrupts|ISRs, critical sections, deferred<br>handling|15:10|Mar 15,<br>2021|
|10|Deadlock and Starvation|The dining philosophers problem|12:18|Mar 22,<br>2021|
|11|Priority Inversion|Bounded and unbounded priority<br>inversion|12:35|Mar 29,<br>2021|
|12|Multicore Systems|AMP vs. SMP, core affinity, spinlocks|16:27|Apr 5, 2021|



Introduction to RTOS – explanatory guide  ·  page 1 

## **How the series fits together** 

The twelve videos form a learning path in four stages: 

- **Foundations (Parts 1–4):** what an RTOS is, how to create tasks, how the scheduler decides what runs, and how memory is shared out. After these you can run several independent jobs and size them correctly. 

- **Communication and protection (Parts 5–7):** queues pass data, mutexes protect critical sections, semaphores signal events. These are the “kernel objects” that make concurrency safe. 

- **Time and events (Parts 8–9):** software timers run code on a schedule, and interrupts connect the real world to tasks, with ISRs kept short and real work deferred to tasks. 

- **Pitfalls and scale (Parts 10–12):** deadlock, starvation and priority inversion are the classic ways locking goes wrong, and multi-core adds core affinity and spinlocks. 

A recurring pattern is that each video ends with a hands-on challenge whose answer is published on Maker.io. Doing the challenges on a real board is the intended way to learn the material. 

Introduction to RTOS – explanatory guide  ·  page 2 

## **Part 1 – What is a Real-Time Operating System (RTOS)?** 

Length 11:34  ·  Published Jan 4, 2021  · <u>youtu.be/F321087yYy4</u> 

### **What it covers** 

The opener sets the stage. It explains what any operating system does (schedules work, provides virtual resources such as files and libraries, and manages device drivers), then shows how a real-time OS differs from a general-purpose one: “real-time” does not mean fast, it means the time a task takes can be bounded and predicted before the program runs, so deadlines are met. 



<!-- Start of picture text -->
Super loop: one job at a time<br>Read Update Blink Read<br>sensor display (slow) LED sensor<br>time (the slow job delays everything after it)<br>RTOS: the scheduler interleaves tasks by priority<br>Sensor task<br>Display task<br>LED task<br><!-- End of picture text -->

_Figure 1. A super loop runs jobs one after another; an RTOS interleaves tasks._ 

### **Key ideas** 

- **Super loop (bare metal):** the familiar `setup()` / `loop()` pattern. It is simple, efficient and easy to debug, but it has no concurrency: if one job takes too long, everything else lags or misses data. Interrupts help with external events but are not enough for strict timing needs. 

- **RTOS:** lets several tasks run “at the same time”. On a single core the scheduler timeslices between tasks by priority; on multi-core chips tasks can truly run in parallel. 

- **Vocabulary:** a task is a piece of work, a thread is a unit of CPU utilisation with its own program counter and memory set, and a process is a running program that may contain several threads. FreeRTOS calls its threads “tasks”. 

- **When to use one:** not for small 8/16-bit MCUs with little RAM, but valuable on capable chips (e.g. ESP32), with wireless stacks that need RAM and fast response, and in teams that want to split work into independent tasks (at the cost of harder debugging). 

- **Why FreeRTOS:** cited as the most popular RTOS for IoT in a 2018 Eclipse Foundation survey. 

### **Demo** 

No code demo. The hardware for the whole series is an ESP32 (the Adafruit HUZZAH32 Feather) programmed from the Arduino IDE, chosen because the ESP32 Arduino core already ships a modified FreeRTOS. 

Introduction to RTOS – explanatory guide  ·  page 3 

### **Code example** 

##### **Super loop: one slow job delays everything after it** 

```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);                  // blocks: nothing else can run
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
  readSensor();                // only runs after the blink finishes
}
```

#### **<mark>Challenge</mark>** <mark>None in this video; challenges start in Part 2.</mark> 

Introduction to RTOS – explanatory guide  ·  page 4 

## **Part 2 – Getting Started with FreeRTOS** 

Length 11:46  ·  Published Jan 11, 2021  · <u>youtu.be/JIr7Xm_riRs</u> 

### **What it covers** 

Shows where FreeRTOS comes from, how to set up the ESP32 in the Arduino IDE and how to create a first task that blinks an LED. 



<!-- Start of picture text -->
FreeRTOS on the ESP32 (Arduino core)<br>loopTask toggleLED Idle task<br>(setup + loop) (your task)<br>Tick timer<br>Scheduler: decides every tick which task runs<br>(1 ms)<br><!-- End of picture text -->

_Figure 2. How the pieces fit together in the ESP32 Arduino core._ 

### **Key ideas** 

- **Getting FreeRTOS:** download from freertos.org. A project needs the kernel C and header files, one heap-management file, and a hardware timer assigned as the tick timer. The recommended reading is Mastering the FreeRTOS Real-Time Kernel plus the reference manual. 

- **Library layout:** FreeRTOS itself is essentially the scheduler; FreeRTOS-Plus adds extras such as TCP/UDP networking. The demo folder holds example projects and their config files. 

- **ESP32 specifics:** it uses Espressif’s modified FreeRTOS (ESP-IDF) with symmetric multiprocessing for its two cores. To keep the series simple, tasks are pinned to a single core. 

- **Arduino setup:** add Espressif’s package index URL under “Additional Boards Manager URLs”, then install the ESP32 package in the Boards Manager. `FreeRTOSConfig.h` shows how the port is configured (up to 25 priorities, a minimum task stack of 768 bytes). 

- **Tick timer:** a hardware timer interrupts the CPU at a fixed interval, the “tick”, and the scheduler decides what runs on each tick. The default is 1 ms ( `portTICK_PERIOD_MS` = 1), so delays are given in ticks. 

- **Arduino and tasks:** `setup()` and `loop()` already run inside their own task, and the scheduler is already running, so you never call `vTaskStartScheduler()` ; new tasks start automatically. 

### **Functions and tools** 

- `xTaskCreatePinnedToCore()` – create a task on a chosen core (ESP32 only). 

- `xTaskCreate()` – the vanilla FreeRTOS call; on the ESP32 the scheduler may place the task on either core. 

Introduction to RTOS – explanatory guide  ·  page 5 

- `vTaskDelay()` – block the calling task for a number of ticks. 

### **Demo** 

A “blinky” task toggles an LED about once per second. Task creation takes the function to run, a name, a stack size (minimum 768 bytes), a parameter, a priority (0 is lowest), an optional handle used to manage the task later, and the core. 

### **Code example** 

**First task: blink an LED once per second (ESP32, Arduino IDE)** 

```
// Use only one core so the demos behave predictably
#if CONFIG_FREERTOS_UNICORE
  static const BaseType_t app_cpu = 0;
#else
  static const BaseType_t app_cpu = 1;
#endif
static const int led_pin = LED_BUILTIN;
void toggleLED(void *parameter) {
  while (1) {
    digitalWrite(led_pin, HIGH);
    vTaskDelay(500 / portTICK_PERIOD_MS);   // ticks, not milliseconds
    digitalWrite(led_pin, LOW);
    vTaskDelay(500 / portTICK_PERIOD_MS);
  }
}
void setup() {
  pinMode(led_pin, OUTPUT);
  xTaskCreatePinnedToCore(toggleLED,   // function to run
                          "Toggle LED", // name (for debugging)
                          1024,         // stack size in bytes
                          NULL,         // parameter passed to the task
                          1,            // priority (0 = lowest)
                          NULL,         // task handle (not needed here)
                          app_cpu);     // core to run on
}
void loop() {}   // runs in its own task; nothing needed here
```

**Challenge** Build on the blinky demo using your own tasks; a worked solution is on Maker.io (link in the video description). 

Introduction to RTOS – explanatory guide  ·  page 6 

## **Part 3 – Task Scheduling** 

Length 10:59  ·  Published Jan 18, 2021  · <u>youtu.be/95yUbClyf3E</u> 

### **What it covers** 

Looks inside the scheduler: how it picks which task runs on each tick, how priorities and preemption work, which states a task can be in, and what a context switch is. 



<!-- Start of picture text -->
scheduler picks it<br>Ready Running<br>preempted<br>vTaskSuspend() vTaskResume() vTaskDelay(), waiting<br>for queue / semaphore<br>delay over /<br>resource arrives<br>Suspended Blocked<br><!-- End of picture text -->

_Figure 3. The four task states and the calls that move a task between them._ 

### **Key ideas** 

- **Time slicing and preemption:** the scheduler runs on every tick and chooses the highest-priority task that is ready. Tasks of equal priority share the CPU round-robin. A correction pinned in the description: a higher-priority task that becomes ready preempts immediately; it does not wait for the next tick. 

- **Task states:** Running (only one per core), Ready (could run), Blocked (waiting, for example in `vTaskDelay()` or for a semaphore or serial data) and Suspended (parked until another task resumes it). 

- **Context switching:** the scheduler must save and restore a task’s “context” (RAM contents and CPU registers) when it switches. This costs time, which is why switching is not free. 

- **Interrupts:** hardware interrupts outrank every task unless disabled, so ISRs should stay short. 

### **Functions and tools** 

- `vTaskDelay()` – move the task to Blocked for a number of ticks. 

- `vTaskSuspend()` / `vTaskResume()` – put a task into Suspended and bring it back. 

- `vTaskDelete()` – remove a task entirely. 

### **Demo** 

Two tasks share the serial port. Task 1 (priority 1) prints a sentence one character at a time, then blocks for a second; Task 2 (priority 2) prints an asterisk every 100 ms. A third control task suspends and resumes Task 2. With the baud rate dropped to 300, the asterisks visibly cut into the sentence, showing preemption by the higher-priority task. 

Introduction to RTOS – explanatory guide  ·  page 7 

### **Code example** 

**Preemption, suspend and resume (set the serial monitor to 300 baud)** 

```
static TaskHandle_t stars_task = NULL;
void printMessage(void *p) {          // priority 1
  const char *msg = "Hello from a low-priority task";
  while (1) {
    for (const char *c = msg; *c; c++) Serial.print(*c);
    Serial.println();
    vTaskDelay(1000 / portTICK_PERIOD_MS);   // Blocked for 1 s
  }
}
void printStars(void *p) {            // priority 2: preempts the task above
  while (1) {
    Serial.print('*');
    vTaskDelay(100 / portTICK_PERIOD_MS);
  }
}
void controller(void *p) {
  while (1) {
    vTaskSuspend(stars_task);         // Suspended: cannot run
    vTaskDelay(2000 / portTICK_PERIOD_MS);
    vTaskResume(stars_task);          // Ready again
    vTaskDelay(2000 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(300);
  xTaskCreatePinnedToCore(printMessage, "msg", 1024, NULL, 1, NULL, app_cpu);
  xTaskCreatePinnedToCore(printStars, "stars", 1024, NULL, 2, &stars_task, app_cpu);
  xTaskCreatePinnedToCore(controller, "ctrl", 1024, NULL, 1, NULL, app_cpu);
}
```

**Challenge** Write two tasks: one blinks an LED, the other reads a number from the serial terminal that sets the blink rate, giving you a user interface that runs independently of the hardware control. 

Introduction to RTOS – explanatory guide  ·  page 8 

## **Part 4 – Memory Management** 

Length 10:40  ·  Published Jan 25, 2021  · <u>youtu.be/Qske3yZRW5I</u> 

### **What it covers** 

Explains how tasks consume memory, how to size and monitor stacks and the heap, and what happens when you overrun them. 

### RAM 



<!-- Start of picture text -->
Heap (one pool shared by every task)<br>Static memory<br>globals, constants TCB 1 Stack 1 TCB 2 Stack 2 free<br>Each task = a TCB (state, priority) + its own stack<br>One task's stack: locals, arguments, return addresses<br>used unused (high-water mark shows this)<br><!-- End of picture text -->

_Figure 4. Static memory, the shared heap, and what a task’s TCB and stack are._ 

### **Key ideas** 

- **Three kinds of memory in C:** static (globals, constants, fixed before the program runs), the stack (local variables, grows and shrinks with function calls) and the heap (explicitly allocated and freed, e.g. `malloc()` / `free()` ). Forgetting to free causes leaks and fragmentation. 

- **In FreeRTOS** each task gets a Task Control Block (TCB, holding state and priority) and its own stack, both taken from the heap. Too small a stack overwrites neighbouring memory and leads to undefined behaviour or resets. 

- **Static or dynamic:** newer FreeRTOS versions can allocate tasks and kernel objects statically, useful where leaks would be dangerous. 

- **Heap schemes:** FreeRTOS ships several (heap_1 to heap_5) with different trade-offs in fragmentation handling and thread safety. The ESP32 has several RAM types, so its allocator is more complex. 

- **Stack canary:** a known value at the end of the stack is checked, and if it was changed the processor is reset as a safety measure. 

### **Functions and tools** 

- `pvPortMalloc()` / `vPortFree()` – the thread-safe allocator to use inside FreeRTOS programs; always check for a NULL return. 

- `uxTaskGetStackHighWaterMark()` – how much stack a task has never used; near zero means overflow is imminent. 

- Heap-size queries – compare free heap before and after allocations to spot leaks. 

Introduction to RTOS – explanatory guide  ·  page 9 

### **Demo** 

A task fills an array of 100 integers (400 bytes) inside a 1 KB stack. Because of overhead roughly 1,200 bytes are really needed, so it overflows and resets. Raising the stack to about 1,500 bytes fixes it. A second demo leaks heap memory until allocation fails, then adds NULL checks and `vPortFree()` . 

### **Code example** 

**Watching the stack high-water mark and the free heap** 

```
void testTask(void *p) {
  while (1) {
    int a = 1;
    int b[100];                       // 400 bytes on this task's stack
    for (int i = 0; i < 100; i++) b[i] = a + i;
    Serial.println(b[0]);
    // Smaller number = closer to a stack overflow
    Serial.print("Stack never used (bytes): ");
    Serial.println(uxTaskGetStackHighWaterMark(NULL));
    Serial.print("Free heap before: ");
    Serial.println(xPortGetFreeHeapSize());
    int *ptr = (int *)pvPortMalloc(1024 * sizeof(int));   // 4 KB from heap
    if (ptr == NULL) {
      Serial.println("Not enough heap");        // always check for NULL
    } else {
      for (int i = 0; i < 1024; i++) ptr[i] = 3;
      vPortFree(ptr);                           // forget this and you leak
    }
    vTaskDelay(100 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(115200);
  // 1024 bytes of stack would overflow here; ~1500 leaves headroom
  xTaskCreatePinnedToCore(testTask, "Test", 1500, NULL, 1, NULL, app_cpu);
}
```

**Challenge** Create a serial-echo program with two tasks. One reads input and, on a newline, allocates heap memory for the message; the other prints the message and frees the memory. 

Introduction to RTOS – explanatory guide  ·  page 10 

## **Part 5 – Queue** 

Length 12:01  ·  Published Feb 8, 2021  · <u>youtu.be/pHJ3lxOoWeI</u> 

### **What it covers** 

Starts with why shared global variables are dangerous and then introduces queues as the safe way to send data between tasks. 



<!-- Start of picture text -->
Queue (FIFO, copies items by value)<br>xQueueSend<br>Task A Task B<br>1 2 3<br>(sender) (receiver)<br>xQueueReceive<br>oldest item (1) leaves first · writes and reads are atomic<br><!-- End of picture text -->

_Figure 5. A queue passes copies of items from a sender to a receiver, oldest first._ 

### **Key ideas** 

- **Problems with globals:** one task can overwrite a value before another reads it; a 64bit value on a 32-bit CPU needs two writes, so a reader can see half-updated garbage; interrupted writes to a struct can leave it corrupted. 

- **Fixes:** atomic operations, or kernel objects such as mutexes, semaphores and queues. 

- **Queue:** a first-in, first-out buffer. Writes and reads are atomic and data is copied by value, like passing notes in class. Queues are type-independent as long as the item size is given. 

- **Blocking:** a task can wait with a timeout when reading an empty queue or writing to a full one, which gives natural flow control. 

### **Functions and tools** 

- `xQueueCreate()` – create a queue with a length and an item size. 

- `xQueueSend()` – copy an item in, with a timeout in ticks. 

- `xQueueReceive()` – take the oldest item out, with a timeout (0 returns immediately). 

### **Demo** 

A queue of 5 integers: the loop sends an incrementing counter once a second and a second task prints what it receives. Cutting the delay to 500 ms makes the queue fill, so errors appear; the receiver is then adjusted to poll more often than items arrive. 

### **Code example** 

**Sending an integer from loop() to a task through a queue** 

```
static const uint8_t msg_queue_len = 5;
static QueueHandle_t msg_queue;
void printMessages(void *p) {
  int item;
  while (1) {
    // Timeout 0: return immediately if the queue is empty
```

Introduction to RTOS – explanatory guide  ·  page 11 

```
    if (xQueueReceive(msg_queue, (void *)&item, 0) == pdTRUE) {
      Serial.println(item);
    }
    vTaskDelay(1000 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(115200);
  msg_queue = xQueueCreate(msg_queue_len, sizeof(int));   // 5 ints
  xTaskCreatePinnedToCore(printMessages, "Print", 1024, NULL, 1, NULL, app_cpu);
}
void loop() {
  static int num = 0;
  // Wait up to 10 ticks for a free slot
  if (xQueueSend(msg_queue, (void *)&num, 10) != pdTRUE) {
    Serial.println("Queue full");
  }
  num++;
  vTaskDelay(500 / portTICK_PERIOD_MS);   // faster than the reader: it fills up
}
```

**Challenge** Two tasks and two queues. Task A reads serial input, echoes it and sends a delay value via Queue 1; Task B blinks the LED at that rate and, after 100 blinks, sends a message via Queue 2 for Task A to print. Mind newline settings in your serial terminal. 

Introduction to RTOS – explanatory guide  ·  page 12 

## **Part 6 – Mutex** 

Length 13:44  ·  Published Feb 15, 2021  · <u>youtu.be/I55auRpbiTs</u> 

### **What it covers** 

Shows how race conditions arise when tasks update shared data and introduces the mutex, a lock that lets only one task inside a critical section at a time. 



<!-- Start of picture text -->
time<br>shared = 5<br>Task A read 5 preempted write 6<br>Task B read 5 write 6<br><!-- End of picture text -->

### Two increments, final value 6 instead of 7: one update was lost 

_Figure 6. A race condition: both tasks read 5, so one increment is lost._ 

### **Key ideas** 

- **Race condition:** the outcome depends on the timing of events you do not control. Two tasks incrementing one global each read it, add one and write it back; if one is preempted in the middle, an increment is lost. 

- **Critical section:** code that touches shared data and must finish before another task enters. **Mutual exclusion** is the rule that only one task may be in it. 

- **Mutex:** a lock whose value is 1 when free. Taking it atomically decrements it to 0 and giving it back restores 1; a second task that tries to take it must wait. The video uses a restroom key as the analogy. 

- **Implementation:** FreeRTOS builds mutexes and semaphores on queues, and take/give are atomic. Do not call the normal take/give from an ISR; use the ISR-safe versions. 

### **Functions and tools** 

- `xSemaphoreCreateMutex()` – create the mutex (global, so every task can reach it). 

- `xSemaphoreTake()` – acquire it, with a timeout. 

- `xSemaphoreGive()` – release it. 

### **Demo** 

Two tasks increment a shared variable with random delays in between. Without a lock the final values are inconsistent; wrapping the increment in take/give makes them consistent. 

Introduction to RTOS – explanatory guide  ·  page 13 

### **Code example** 

##### **Protecting a shared counter with a mutex** 

```
static int shared_var = 0;
static SemaphoreHandle_t mutex;
void incTask(void *p) {
  int local;
  while (1) {
    xSemaphoreTake(mutex, portMAX_DELAY);   // enter critical section
    local = shared_var;
    local++;
    vTaskDelay(random(100, 500) / portTICK_PERIOD_MS);  // invites a race
    shared_var = local;
    xSemaphoreGive(mutex);                  // leave critical section
    Serial.println(shared_var);
    vTaskDelay(10 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(115200);
  mutex = xSemaphoreCreateMutex();
  xTaskCreatePinnedToCore(incTask, "Inc A", 1024, NULL, 1, NULL, app_cpu);
  xTaskCreatePinnedToCore(incTask, "Inc B", 1024, NULL, 1, NULL, app_cpu);
  // Remove the Take/Give calls and the printed values will skip numbers
}
```

**Challenge** Pass a parameter to a new task safely. A local (stack) variable can go out of scope before the task reads it, so the value arrives as 0. Use a mutex to hold `setup()` until the task has copied the value (the video says openly this is a hack, and Part 7 shows the cleaner way). 

Introduction to RTOS – explanatory guide  ·  page 14 

## **Part 7 – Semaphore** 

Length 12:07  ·  Published Feb 22, 2021  · <u>youtu.be/5JcMtbA9QEE</u> 

### **What it covers** 

Extends the lock idea to semaphores, which can count above one, and shows they are mostly used to signal between tasks rather than to protect data. 



<!-- Start of picture text -->
give: count + 1 take: count – 1 (blocks at 0)<br>Producer 1<br>Consumer 1<br>Buffer<br>Producer 2 + counting<br>semaphore<br>(count = items) Consumer 2<br>Producer 3<br><!-- End of picture text -->

_Figure 7. Producers give a counting semaphore; consumers take it and block at zero._ 

### **Key ideas** 

- **Counting:** a semaphore set to 3 lets three tasks in at once; each take decrements, each give increments, and a task blocks at 0. Letting several tasks touch the same data is rarely wanted, so semaphores are mainly a signalling tool. 

- **Producer–consumer:** producers add data to a buffer and give the semaphore; consumers take it before reading and block when it is 0 (nothing to read). 

- **Mutex vs. semaphore:** a mutex implies ownership (the task that takes it releases it) and, in FreeRTOS, supports priority inheritance; a semaphore does not imply ownership. A binary semaphore is therefore not the same thing as a mutex, and binary semaphores are the right choice for signalling from an ISR. 

- **Naming:** other systems use different words (POSIX uses “post” and “wait”), so check the documentation. 

### **Functions and tools** 

- Binary semaphore (count of 0 or 1) – signalling between tasks or from an ISR. 

- Counting semaphore with a maximum – tracks how many events or items are available. 

- `xSemaphoreTake()` / `xSemaphoreGive()` – same calls as for the mutex. 

### **Demo** 

The Part 6 parameter hack is redone with a binary semaphore initialised to 0: `setup()` blocks on take until the task has copied its parameter and gives. A counting semaphore with a maximum of 5 then tracks five tasks that each copy a message struct, give, print and delete themselves; `setup()` takes five times to be sure all have finished. Without a mutex around the serial port, their output overlaps. 

Introduction to RTOS – explanatory guide  ·  page 15 

### **Code example** 

##### **Binary semaphore: keep a local variable alive until the task has copied it** 

```
static SemaphoreHandle_t done_sem;
void blinkLED(void *parameters) {
  int period = *(int *)parameters;     // copy before setup() returns
  xSemaphoreGive(done_sem);            // "I have my copy"
  pinMode(LED_BUILTIN, OUTPUT);
  while (1) {
    digitalWrite(LED_BUILTIN, HIGH);
    vTaskDelay(period / portTICK_PERIOD_MS);
    digitalWrite(LED_BUILTIN, LOW);
    vTaskDelay(period / portTICK_PERIOD_MS);
  }
}
void setup() {
  int delay_arg = 500;                 // local: gone when setup() ends
  done_sem = xSemaphoreCreateBinary(); // starts at 0 (nothing available)
  xTaskCreatePinnedToCore(blinkLED, "Blink", 1024, (void *)&delay_arg, 1,
                          NULL, app_cpu);
  xSemaphoreTake(done_sem, portMAX_DELAY);   // wait for the signal
}
```

##### **Counting semaphore as a producer-consumer signal** 

```
static SemaphoreHandle_t items = xSemaphoreCreateCounting(10, 0); // max 10, start 0
// Producer: after writing into the buffer
xSemaphoreGive(items);                       // count + 1
// Consumer: blocks while the count is 0
xSemaphoreTake(items, portMAX_DELAY);        // count - 1
// ...now it is safe to read one item from the buffer
```

**Challenge** A circular buffer with five producer tasks that each write their task number three times and two consumer tasks that print what they find. Protect the buffer with a mix of semaphores and mutexes to avoid races. 

Introduction to RTOS – explanatory guide  ·  page 16 

## **Part 8 – Software Timer** 

Length 12:59  ·  Published Mar 8, 2021  · <u>youtu.be/b1f1Iex0Tso</u> 

### **What it covers** 

Timers delay a call to a function, call it periodically or drive a peripheral without CPU intervention. FreeRTOS offers software timers managed by a background service task. 

##### xTimerStart() at t = 0; callbacks run in the timer service task 

||||callback runs once, then stops||
|---|---|---|---|---|
|One-shot<br>(period 2 s)|||||
||||callback runs every period||
|Auto-reload<br>|||||
|(period 1 s)|||||
||0 s|1<br>1 s|I<br>2 s|I<br>3 s|



_Figure 8. A one-shot timer fires once; an auto-reload timer keeps firing._ 

### **Key ideas** 

- **Why not a task per job:** polling a sensor every 220 ms with its own task wastes memory and switching overhead. You can instead compare `xTaskGetTickCount()` values inside an existing task, or use a software timer. 

- **Resolution:** software timers are tied to the tick, so with a 1 ms tick you cannot go below 1 ms; finer timing needs hardware timers, which are scarce and less portable. 

- **Timer service (daemon) task:** created automatically when timers are enabled. Callbacks run in its context at its priority (default 1 on the ESP32 Arduino package), so they must be short and must never block or call delays. 

- **Commands:** timer API calls send commands to the service task through a queue (default length 10). From an ISR use the “FromISR” variants. 

- **Configuration:** make sure `configUSE_TIMERS` is 1 in `FreeRTOSConfig.h` ; vanilla FreeRTOS also needs `timers.h` . 

- **One-shot vs. auto-reload:** a one-shot timer fires once; an auto-reload timer fires repeatedly at its period. 

### **Functions and tools** 

- `xTimerCreate()` – name, period in ticks, auto-reload flag, timer ID and callback. 

- `xTimerStart()` – start it, with a time to wait if the command queue is full. 

- `pvTimerGetTimerID()` – let one callback tell which timer called it. 

### **Demo** 

Two timers share one callback and are told apart by their IDs. The auto-reload timer (1,000 ms) fires first and keeps repeating, while the one-shot timer fires only once. 

Introduction to RTOS – explanatory guide  ·  page 17 

### **Code example** 

**One-shot and auto-reload timers sharing one callback** 

```
static TimerHandle_t one_shot_timer = NULL;
static TimerHandle_t auto_reload_timer = NULL;
void timerCallback(TimerHandle_t xTimer) {     // keep this short, never block
  uint32_t id = (uint32_t)pvTimerGetTimerID(xTimer);
  if (id == 0) Serial.println("One-shot timer expired");
  if (id == 1) Serial.println("Auto-reload timer expired");
}
void setup() {
  Serial.begin(115200);
  one_shot_timer = xTimerCreate("One-shot",
                                2000 / portTICK_PERIOD_MS,   // period in ticks
                                pdFALSE,                     // fire only once
                                (void *)0,                   // timer ID
                                timerCallback);
  auto_reload_timer = xTimerCreate("Auto-reload",
                                   1000 / portTICK_PERIOD_MS,
                                   pdTRUE,                   // repeat
                                   (void *)1,
                                   timerCallback);
  if (one_shot_timer == NULL || auto_reload_timer == NULL) {
    Serial.println("Could not create a timer");
  } else {
    xTimerStart(one_shot_timer, portMAX_DELAY);   // wait if the command queue is full
    xTimerStart(auto_reload_timer, portMAX_DELAY);
  }
}
```

**Challenge** Build an automatic LED “backlight” dimmer: the light stays on while the user types in the serial terminal and a software timer dims it after a period of inactivity. 

Introduction to RTOS – explanatory guide  ·  page 18 

## **Part 9 – Hardware Interrupts** 

Length 15:10  ·  Published Mar 15, 2021  · <u>youtu.be/qsflCf6ahXU</u> 

### **What it covers** 

Shows how to combine asynchronous hardware interrupts with FreeRTOS safely, keeping ISRs short and handing the real work to a task. 



<!-- Start of picture text -->
hardware event<br>ISR ISR<br>ISR gives semaphore → B unblocks<br>Task B (high) processes data<br>blocked, waiting on semaphore<br>Task A (low) running resumes<br><!-- End of picture text -->

_Figure 9. Deferred interrupt handling: the ISR only signals; a task does the work._ 

### **Key ideas** 

- **Priority:** in FreeRTOS a hardware interrupt outranks every task, whatever its priority. After the ISR the CPU may return to a different task than the one that was interrupted. 

- **ISR rules:** never block; use only kernel calls ending in `FromISR` ; keep the ISR as short as possible; declare globals changed in an ISR as `volatile` . 

- **ESP32 timers:** four hardware timers with 16-bit prescalers and 64-bit counters running from an 80 MHz clock; a prescaler of 80 gives a 1 MHz count. ISRs are placed in internal RAM for speed. 

- **Critical sections:** where a mutex cannot be used, enter a critical section guarded by a spinlock; this disables interrupts on the current core. Keep it tiny and do not call other API functions inside it. An interrupt that fires meanwhile is not lost, it runs once the section ends. 

- **Deferred interrupt handling:** the ISR gives a binary semaphore, a waiting higherpriority task unblocks and does the heavy work (for example an FFT). Queues and direct-to-task notifications (faster, for a single known task) work too. 

- **Buffers:** use a double or circular buffer so the ISR can fill one part while the task reads another, and watch for overruns. 

### **Functions and tools** 

- `xSemaphoreGiveFromISR()` – signal a task from inside an ISR. 

- ESP32 hardware timer API – set prescaler, attach an ISR, set the alarm. 

- Critical-section enter/exit calls with a spinlock. 

Introduction to RTOS – explanatory guide  ·  page 19 

### **Demo** 

Three steps: a timer ISR toggles an LED every second; an ISR increments a counter that a task decrements inside a critical section; and an ISR samples the ADC each second and signals a task with a binary semaphore that prints the value. 

### **Code example** 

**Hardware timer ISR that defers the work to a task (Arduino-ESP32 core 2.x timer API)** 

```
static hw_timer_t *timer = NULL;
static SemaphoreHandle_t bin_sem = NULL;
static volatile uint16_t adc_val;          // changed in an ISR: volatile
void IRAM_ATTR onTimer() {                 // keep ISRs short, never block
  BaseType_t task_woken = pdFALSE;
  adc_val = analogRead(A0);
  xSemaphoreGiveFromISR(bin_sem, &task_woken);   // only "FromISR" calls here
  if (task_woken) portYIELD_FROM_ISR();    // newer cores: portYIELD_FROM_ISR(task_woken)
}
void printValue(void *p) {
  while (1) {
    xSemaphoreTake(bin_sem, portMAX_DELAY);      // sleeps until the ISR signals
    Serial.println(adc_val);                     // the slow work happens here
  }
}
void setup() {
  Serial.begin(115200);
  bin_sem = xSemaphoreCreateBinary();
  xTaskCreatePinnedToCore(printValue, "Print", 1024, NULL, 2, NULL, app_cpu);
  timer = timerBegin(0, 80, true);         // 80 MHz / 80 = 1 MHz tick
  timerAttachInterrupt(timer, &onTimer, true);
  timerAlarmWrite(timer, 1000000, true);   // every 1,000,000 ticks = 1 s
  timerAlarmEnable(timer);
}
```

##### **Short critical section shared by a task and an ISR** 

```
static portMUX_TYPE spinlock = portMUX_INITIALIZER_UNLOCKED;
static volatile int counter = 0;
// In the ISR:
portENTER_CRITICAL_ISR(&spinlock);
counter++;
portEXIT_CRITICAL_ISR(&spinlock);
// In a task (keep it tiny and call no other API inside):
portENTER_CRITICAL(&spinlock);
counter--;
portEXIT_CRITICAL(&spinlock);
```

**Challenge** Sample the ADC ten times per second in an ISR. After ten samples (one second) the ISR wakes Task A, which computes the average. Task B echoes serial input and prints the latest average when the user types “avg”. Use a buffer that avoids overruns. 

Introduction to RTOS – explanatory guide  ·  page 20 

## **Part 10 – Deadlock and Starvation** 

Length 12:18  ·  Published Mar 22, 2021  · <u>youtu.be/hRsWi4HIENc</u> 

### **What it covers** 

Uses the classic dining philosophers puzzle (five philosophers, five chopsticks, each needs two to eat) as a metaphor for tasks competing for shared resources. 



<!-- Start of picture text -->
lock 0 lock 4<br>PO<br>P1 P4<br>shared<br>resource<br>lock 1 lock 3<br>P2 P3<br>lock 2<br><!-- End of picture text -->

_Figure 10. Dining philosophers: five tasks, five locks, one shared resource._ 

### **Key ideas** 

- **Analogy:** philosophers are tasks, chopsticks are mutexes or semaphores, the bowl of noodles is the shared resource (a global, a serial port). 

- **Starvation:** a task never gets the CPU or resource because others hog it. Remedies: high-priority tasks yield and release resources periodically, spread them across cores or trigger them by events, and use aging, which gradually raises the priority of a longwaiting task and lowers it again after it has run. 

- **Deadlock:** if every philosopher picks up the left chopstick, nobody can pick up the right one and the system freezes. It can bring the whole system down and must be avoided. 

- **Timeouts:** give up the mutexes if one cannot be taken in time and retry after a delay. This helps but can cause livelock, where tasks keep retrying in lockstep without progress. 

- **Dijkstra’s hierarchy:** number the resources and always take the lower number first (and release in reverse order). In code, every task acquires mutexes in the same order. 

- **Arbitrator:** a “waiter” mutex permits only certain tasks to try for the resources at once. It prevents deadlock but serialises access, reducing parallelism. 

### **Demo** 

Two tasks take two mutexes in opposite order with a deliberate delay between takes, which forces a deadlock. Fixing the order and adding timeouts shows how to avoid it. 

Introduction to RTOS – explanatory guide  ·  page 21 

### **Code example** 

##### **Dining philosophers with lock ordering (the hierarchy solution)** 

```
static SemaphoreHandle_t chopstick[5];
void philosopher(void *p) {
  int num = (int)(intptr_t)p;              // passed by value, no scope problem
  int left = num;
  int right = (num + 1) % 5;
  int first = min(left, right);            // always take the lower number first
  int second = max(left, right);
  while (1) {
    xSemaphoreTake(chopstick[first], portMAX_DELAY);
    vTaskDelay(1);                         // makes a wrong order deadlock fast
    xSemaphoreTake(chopstick[second], portMAX_DELAY);
    Serial.printf("Philosopher %d is eating\n", num);
    vTaskDelay(100 / portTICK_PERIOD_MS);
    xSemaphoreGive(chopstick[second]);     // release in reverse order
    xSemaphoreGive(chopstick[first]);
    vTaskDelay(10 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(115200);
  for (int i = 0; i < 5; i++) chopstick[i] = xSemaphoreCreateMutex();
  for (int i = 0; i < 5; i++)
    xTaskCreatePinnedToCore(philosopher, "Phil", 2048, (void *)(intptr_t)i, 1,
                            NULL, app_cpu);
}
```

**Challenge** Complete an Arduino sketch of five philosophers and implement both solutions, hierarchical resource allocation and the arbitrator, so that all philosophers eat without deadlock. 

Introduction to RTOS – explanatory guide  ·  page 22 

## **Part 11 – Priority Inversion** 

Length 12:35  ·  Published Mar 29, 2021  · <u>youtu.be/C2xKhxROmhA</u> 

### **What it covers** 

Priority inversion is a nasty concurrency bug in which a low-priority task effectively prevents a high-priority task from running, so the priority order is “inverted”. 



<!-- Start of picture text -->
High High is ready but blocked on the lock runs<br>unbounded: High waits as long as Medium keeps running<br>Medium Medium runs, preempting Low<br>Low takes lock in section gives<br><!-- End of picture text -->

Priority inheritance lifts Low while it holds the lock, so Medium cannot preempt it 

_Figure 11. Unbounded priority inversion: Medium keeps High waiting for Low’s lock._ 

### **Key ideas** 

- **Bounded inversion:** a low-priority task holds a lock the high-priority task needs, so the high-priority task waits. The delay is bounded by how long the low-priority task stays in its critical section. 

- **Unbounded inversion:** a medium-priority task preempts the low-priority lock holder, so the lock is not released and the high-priority task stays blocked for as long as the medium task runs. The delay has no fixed upper limit. 

- **Priority inheritance:** the lock holder is temporarily raised to the priority of the highestpriority task waiting, so medium tasks cannot preempt it. FreeRTOS mutexes implement this; binary semaphores do not. 

- **Priority ceiling:** each lock has a ceiling priority that any holder is raised to. Both techniques need priorities to change at run time, and neither removes bounded inversion. 

- **Designing around it:** limit or avoid critical sections, or create one task that owns the shared resource and let all others talk to it through queues. 

### **Demo** 

The challenge code starts with a low, a medium and a high-priority task sharing a lock, which exhibits unbounded priority inversion on the ESP32. 

Introduction to RTOS – explanatory guide  ·  page 23 

### **Code example** 

##### **Mutex versus binary semaphore: only the mutex inherits priority** 

```
static SemaphoreHandle_t lock;
void setup() {
  lock = xSemaphoreCreateMutex();      // priority inheritance: Low is boosted
  // lock = xSemaphoreCreateBinary();  // no inheritance: unbounded inversion
  // xSemaphoreGive(lock);             // (a binary semaphore must be given once first)
  // ... create the three tasks below at priorities 1, 2 and 3 ...
}
void lowTask(void *p) {                // priority 1
  while (1) {
    xSemaphoreTake(lock, portMAX_DELAY);
    busyWork(250);                     // hold the lock for ~250 ms
    xSemaphoreGive(lock);
    vTaskDelay(100 / portTICK_PERIOD_MS);
  }
}
void mediumTask(void *p) {             // priority 2: CPU hog, never takes the lock
  while (1) {
    busyWork(5000);
    vTaskDelay(1000 / portTICK_PERIOD_MS);
  }
}
void highTask(void *p) {               // priority 3: needs the lock
  while (1) {
    xSemaphoreTake(lock, portMAX_DELAY);   // can be stuck behind Medium
    busyWork(20);
    xSemaphoreGive(lock);
    vTaskDelay(500 / portTICK_PERIOD_MS);
  }
}
void busyWork(uint32_t ms) {           // burn CPU without yielding
  uint32_t start = millis();
  while (millis() - start < ms) { }
}
```

**Challenge** Modify the code to remove the unbounded priority inversion (for example by using priority inheritance); a solution is linked from the video description. 

Introduction to RTOS – explanatory guide  ·  page 24 

## **Part 12 – Multicore Systems** 

Length 16:27  ·  Published Apr 5, 2021  · <u>youtu.be/LPSHUcH5aQc</u> 

### **What it covers** 

The final video moves from one core to two. It explains multi-core programming models and what changes in the ESP-IDF port of FreeRTOS for the ESP32’s dual cores. 

Task with "no affinity" can be scheduled on either core 



<!-- Start of picture text -->
Core 0 (protocol CPU) Core 1 (application CPU)<br>Own scheduler + tick Own scheduler + tick<br>Wi-Fi / BT Task A Task B loop()<br>(pinned) (pinned 0) (pinned 1) (Arduino)<br>Shared RAM: queues, mutexes, semaphores work across cores<br><!-- End of picture text -->

_Figure 12. Each ESP32 core has its own scheduler; kernel objects live in shared RAM._ 

### **Key ideas** 

- **AMP vs. SMP:** in asymmetric multiprocessing one core runs the OS and hands out work to the others, which may have their own OS; in symmetric multiprocessing all cores share a single OS and a common task list. ESP-IDF supports SMP. 

- **ESP32 layout:** a protocol core (CPU0, Wi-Fi/Bluetooth) and an application core (CPU1). Each has its own cache but they share instruction RAM, which affects determinism. Wi-Fi and Bluetooth tasks are pinned to core 0. 

- **Separate schedulers:** each core has its own scheduler and tick, so tasks on different cores do not run in lockstep. 

- **Pinned vs. no affinity:** pinned tasks keep their cache warm, make interrupt locations known and make timing predictable (important for medical or space systems). “No affinity” is easier and balances load, but it is hard to predict when tasks run. 

- **Kernel objects work across cores** unchanged, because the cores share memory. 

- **Critical sections** on a multi-core chip use spinlocks, so the other core spins while it waits. Long critical sections disturb timing and can force the system to compensate for lost ticks, so keep them short or avoid them. 

### **Functions and tools** 

- `xTaskCreatePinnedToCore()` – pick core 0, core 1 or no affinity. 

- Critical-section enter/exit calls with a spinlock. 

- Binary semaphores – used to synchronise tasks on different cores. 

Introduction to RTOS – explanatory guide  ·  page 25 

### **Demo** 

A low-priority and a high-priority task both created on core 0 never yield, so one monopolises the CPU until a watchdog resets it; spreading them over both cores or using “no affinity” fixes it. A later demo shows a long critical section on one core disturbing the other. 

### **Code example** 

**Choosing a core, and a short critical section on a two-core system** 

```
static portMUX_TYPE spinlock = portMUX_INITIALIZER_UNLOCKED;
static volatile uint32_t counter = 0;
void worker(void *p) {
  while (1) {
    portENTER_CRITICAL(&spinlock);     // the other core spins while we hold this
    counter++;
    portEXIT_CRITICAL(&spinlock);
    Serial.printf("core %d, counter %u\n", xPortGetCoreID(), (unsigned)counter);
    vTaskDelay(500 / portTICK_PERIOD_MS);
  }
}
void setup() {
  Serial.begin(115200);
  xTaskCreatePinnedToCore(worker, "A", 2048, NULL, 1, NULL, 0);               // core 0
  xTaskCreatePinnedToCore(worker, "B", 2048, NULL, 1, NULL, 1);               // core 1
  xTaskCreatePinnedToCore(worker, "C", 2048, NULL, 1, NULL, tskNO_AFFINITY);  // either
}
```

**Challenge** Convert the Part 9 project to use both cores: averaging samples runs on core 0 and the serial echo on core 1, with unchanged behaviour. Little more than kernel objects for synchronisation should be needed. 

Introduction to RTOS – explanatory guide  ·  page 26 

## **Quick reference: FreeRTOS calls used in the series** 

|**Function**|**Purpose**|**Part**|
|---|---|---|
|`xTaskCreatePinnedToCore()`|Create a task on a specific ESP32 core (or no<br>affinity)|2, 12|
|`xTaskCreate()`|Create a task (vanilla FreeRTOS)|2|
|`vTaskDelay()`|Block the calling task for a number of ticks|2, 3|
|`vTaskSuspend()`/`vTaskResume()`|Park a task and bring it back|3|
|`vTaskDelete()`|Remove a task|3|
|`pvPortMalloc()`/`vPortFree()`|Thread-safe heap allocation and release|4|
|`uxTaskGetStackHighWaterMark()`|Minimum free stack a task has had|4|
|`xQueueCreate()`/`xQueueSend()`/<br>`xQueueReceive()`|Create a queue and pass items through it|5|
|`xSemaphoreCreateMutex()`|Create a mutex|6|
|`xSemaphoreTake()`/<br>`xSemaphoreGive()`|Acquire and release a mutex or semaphore|6, 7|
|`xTimerCreate()`/`xTimerStart()`|Create and start a software timer|8|
|`xSemaphoreGiveFromISR()`|Signal a task from an interrupt service routine|9|
|`xTaskGetTickCount()`|Read the current tick count|8|



Introduction to RTOS – explanatory guide  ·  page 27 

## **Glossary** 

|**Term**|**Meaning**|
|---|---|
|RTOS|An OS that runs multi-threaded programs and can meet real-time deadlines<br>(predictable timing, not simply “fast”).|
|Super loop|Bare-metal structure: set up once, then loop forever doing each job in turn.|
|Task / thread|A unit of CPU utilisation with its own stack and program counter. FreeRTOS<br>calls it a task.|
|Tick|The periodic timer interrupt the scheduler uses to make decisions; 1 ms by<br>default here.|
|Preemption|A higher-priority ready task taking the CPU from a lower-priority one.|
|Context switch|Saving one task’s state and restoring another’s when the scheduler changes<br>tasks.|
|TCB|Task Control Block: the kernel’s record for a task (state, priority and more).|
|Race condition|A bug where the result depends on the timing of tasks sharing data.|
|Critical section|Code that touches shared data and must not be interleaved with another task’s<br>access.|
|Mutex|A lock that gives one task at a time exclusive access to a resource.|
|Semaphore|A counter used to signal events or count available items or resources.|
|ISR|Interrupt service routine; runs ahead of all tasks and must be short and non-<br>blocking.|
|Deadlock|Tasks waiting on each other’s locks forever.|
|Starvation|A task never gets the CPU or resource it needs.|
|Priority inversion|A low-priority task indirectly blocks a high-priority one.|
|AMP / SMP|Asymmetric vs. symmetric multiprocessing models for multi-core chips.|
|Core affinity|Whether a task is pinned to one core or free to run on any.|



Introduction to RTOS – explanatory guide  ·  page 28 

## **About this document** 

The explanations are based on the video descriptions published by DigiKey and on summaries of each video’s content, cross-checked against the DigiKey Maker.io companion pages where available. I did not watch the videos themselves, so fine details such as exact parameter values in the demos may differ slightly from what is shown on screen. The automatic summary available for Part 11 was unreliable, so that chapter is based on the official video description instead and is the briefest. The code examples are illustrative sketches written for this guide and have not been compiled on hardware (the timer API in Part 9 is for Arduino-ESP32 core 2.x). Challenge descriptions follow the video content; the full task statements and solutions are on Maker.io (links are in each video’s description). 

Playlist: youtube.com/playlist?list=PLEBQazB0HUyQ4hAPU1cJED6t3DU0h34bz 

Introduction to RTOS – explanatory guide  ·  page 29 

