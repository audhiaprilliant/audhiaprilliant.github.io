---
layout: post
title:  "Concurrency, Parallelism and Threads"
subtitle: "Three words that people mix up, and a small Python test to see the difference"
author: audhi
categories: [ article ]
tags: [ programming, python ]
math: true
---
For a long time I used these three words as if they meant the same thing. "Let's make it parallel" meant "let's add threads", and "concurrent" sounded like a fancy word for "fast". Then one day I added threads to a slow Python script that did a lot of calculation. It did not get faster. It got a little slower.

That was when I sat down and learned the difference properly. In this post I explain the three ideas with a simple picture, then I run a small test on my laptop to show what really happens in Python.

### A coffee shop analogy

Imagine a small coffee shop.

- **Concurrency** is one barista with three orders. While the milk is steaming for order A, the barista grinds the beans for order B. Nothing happens at the exact same moment, but all three orders keep moving. The barista **switches** between tasks so that no time is wasted.
- **Parallelism** is three baristas, each making one order at the same time. The work really happens **at the same moment**.
- **Threads** are not a third idea at the same level. They are a **tool**. A thread is like a barista who works inside one shop and shares the same coffee machine, the same fridge and the same cups with the other baristas in that shop.

So concurrency and parallelism are about **how** work is organised in time. Threads (and processes) are **the things** that do the work.

| Word | Short meaning | Coffee shop |
|---|---|---|
| **Concurrency** | Many tasks in progress, switching between them | One barista, many orders |
| **Parallelism** | Many tasks running at the same moment | Many baristas, many orders |
| **Thread** | A worker inside a program that shares memory with other threads | A barista sharing the shop's equipment |
| **Process** | A running program with its own memory | A separate coffee shop |

Rob Pike, one of the people who made the Go language, said it in a nice way: concurrency is about **dealing with** many things at once, parallelism is about **doing** many things at once.

### The picture that made it click for me

Let's take three tasks, A, B and C. Each task works for 1 time unit, then **waits** for 1 unit (for example, waiting for a file or a web server), then works for 1 more unit. So one task takes:

$$1 + 1 + 1 = 3 \text{ units}$$

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/concurrency-timeline.png" alt="Timeline of three tasks. Sequential on one core finishes at 9 units. Concurrent on one core, switching during waits, finishes at 6 units. Parallel on three cores finishes at 3 units." />
  <figcaption>Figure 1: The same three tasks done in three ways. Solid blocks are work, hatched blocks are waiting.</figcaption>
</figure>

- **Sequential**: one task after another. Total time is $$3 \times 3 = 9$$ units. During the hatched parts, the CPU does nothing.
- **Concurrent on one core**: when A starts waiting, the CPU switches to B, then to C. The waiting times overlap with other work. The three first work parts and the three last work parts still run one by one, so the total time is $$3 \times 1 + 3 \times 1 = 6$$ units. Same single core, 33% less time.
- **Parallel on three cores**: each task gets its own core. Total time is just 3 units, the length of one task.

The key point: **concurrency helps when tasks wait. Parallelism helps when tasks work.** If there is no waiting at all, switching on one core gives you nothing.

### Processes and threads

When you run `python app.py`, the operating system starts a **process**. A process has its own memory: its variables, its data, its open files. Inside the process there is at least one **thread**, the thing that actually runs your code line by line. A process can have many threads.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/concurrency-process-thread.png" alt="Diagram of two processes. Each has its own memory and three threads that all read and write that same memory. The two processes do not share memory." />
  <figcaption>Figure 2: Threads in one process share memory. Two processes do not.</figcaption>
</figure>

This sharing is good and bad at the same time.

It is good because threads can talk to each other easily. They read the same variables. Starting a thread is also cheap.

It is bad because two threads can change the same data at the same time. This is called a **race condition**. A simple example with a bank balance of 100:

1. Thread 1 reads the balance: 100.
2. Thread 2 reads the balance: 100.
3. Thread 1 adds 50 and writes 150.
4. Thread 2 adds 50 and writes 150.

Two deposits of 50, so the answer should be 100 + 50 + 50 = 200. But the final balance is 150. One deposit is lost. The usual fix is a **lock**, so only one thread can touch the balance at a time:

```python
import threading

balance = 100
lock = threading.Lock()

def deposit(amount):
    global balance
    with lock:              # only one thread inside this block
        balance = balance + amount
```

Processes do not have this problem in the same way, because each one has its own memory. But that also means they cannot just share a variable. Python has to copy data between them, which costs time.

### The Python catch: the GIL

Here is the reason my script did not get faster. The normal Python (CPython) has a **Global Interpreter Lock**, or GIL. It allows only **one thread to run Python code at a time**, inside one process.

So in standard Python:

- Threads give you **concurrency**, but not parallelism for Python code.
- When a thread waits (for a file, a network call, `time.sleep`), it releases the GIL and another thread can run. So threads are still great for waiting.
- To get real **parallelism** for heavy calculations, you use several **processes**. Each process has its own Python and its own GIL.

This was much easier to believe after I measured it.

### My test

I wrote two kinds of tasks:

```python
import time

def cpu_task(n=20_000_000):      # heavy calculation, no waiting
    total = 0
    for i in range(n):
        total += i * i
    return total

def io_task(seconds=0.5):        # only waiting, like calling a slow server
    time.sleep(seconds)
    return seconds
```

Then I ran each task 8 times in four ways: one by one, with 8 threads, with 8 processes, and (for the waiting task) with `asyncio`. Threads and processes come from the standard library:

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

with ThreadPoolExecutor(8) as ex:
    results = list(ex.map(lambda _: cpu_task(), range(8)))

with ProcessPoolExecutor(8) as ex:
    futures = [ex.submit(cpu_task) for _ in range(8)]
    results = [f.result() for f in futures]
```

One small trap on Windows: the process version must be inside `if __name__ == "__main__":`, or you get an error. Each new process runs your script again from the top, and without that line it would try to start new processes too.

My laptop has an Intel i7-12650H (6 fast cores, 4 slower cores, 16 hardware threads), with Python 3.12 on Windows 11. I ran every test three times and kept the fastest run, because a laptop is a noisy place: other apps and heat can slow a run down a lot.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/concurrency-benchmark.png" alt="Two bar charts. CPU-bound: one by one 7.88 seconds, 8 threads 8.46 seconds, 8 processes 1.80 seconds. I/O-bound: one by one 4.00 seconds, 8 threads 0.50, 8 processes 0.84, asyncio 0.51." />
  <figcaption>Figure 3: Time to finish 8 tasks on my laptop, best of three runs.</figcaption>
</figure>

What I see here:

- **CPU-bound, threads**: 8.46 s, a bit **slower** than one by one (7.88 s). Because of the GIL, only one thread calculates at a time, and switching between them adds some cost. This is exactly what happened to my old script.
- **CPU-bound, processes**: 1.80 s. That is $$7.88 / 1.80 \approx 4.4$$ times faster. Real parallelism.
- **I/O-bound, one by one**: $$8 \times 0.5 = 4.0$$ s. No surprise.
- **I/O-bound, threads and asyncio**: about 0.5 s, so all 8 waits happen together. That is $$4.0 / 0.5 = 8$$ times faster. The GIL does not matter here, because nobody is using the CPU while they wait.
- **I/O-bound, processes**: 0.84 s. It works, but starting 8 new Python processes costs about $$0.84 - 0.50 = 0.34$$ s extra. For waiting tasks, processes are a heavy tool.

`asyncio` is another way to do concurrency. It uses **one thread** and switches between tasks every time one of them says `await`. It is the same idea as Figure 1: work while others wait.

### Why 8 processes did not give 8 times the speed

I expected 8 processes to be 8 times faster. I got 4.4. So I ran one more test: 16 heavy tasks, with 1, 2, 4, up to 16 processes.

The **speedup** is simple to calculate:

$$\text{speedup} = \frac{\text{time with 1 process}}{\text{time with } n \text{ processes}}$$

With 1 process it took 17.17 s. With 4 processes it took 4.52 s, so the speedup is $$17.17 / 4.52 \approx 3.8$$.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/concurrency-speedup.png" alt="Line chart of speedup against number of processes. It follows the perfect line up to 4 processes (3.8x), then flattens: 4.3x at 6, 5.0x at 10, 6.2x at 16, far below the perfect 16x." />
  <figcaption>Figure 4: Speedup for 16 heavy tasks on my laptop. The dashed line is the perfect case.</figcaption>
</figure>

Up to 4 processes, the line is almost perfect. After that it bends. With 16 processes I only got 6.2x, not 16x. A few reasons:

- **Not all cores are equal.** My laptop has 6 fast cores and 4 slower ones. The "16" in "16 hardware threads" comes from the fast cores running two threads each, but those two threads share one core.
- **The laptop slows down when it is busy.** One core alone runs at a higher speed than all cores together. More heat, lower speed.
- **Starting processes and collecting results costs time.** This part does not get faster with more workers.

The last point has a famous formula, called **Amdahl's law**. If a fraction $$p$$ of the work can run in parallel and the rest cannot, the best speedup with $$n$$ workers is:

$$\text{speedup} = \frac{1}{(1 - p) + \frac{p}{n}}$$

Let's try $$p = 0.9$$ (90% of the work can be split) and $$n = 8$$ workers:

$$\frac{1}{0.1 + \frac{0.9}{8}} = \frac{1}{0.1 + 0.1125} = \frac{1}{0.2125} \approx 4.7$$

So even with 90% parallel work, 8 workers give less than 5x. And with infinite workers, the limit is $$1 / 0.1 = 10$$. The 10% that cannot be split decides the ceiling. I find this formula very useful before I start "making things parallel": first I ask which part must stay sequential.

### So which one should I use?

This is the simple guide I use now, for Python:

| Your task spends most of its time... | Use | Why |
|---|---|---|
| Waiting for network, disk, database | `asyncio` or threads | Waiting overlaps, the GIL is not a problem |
| Calculating in pure Python | Processes (`ProcessPoolExecutor`, `multiprocessing`) | Each process has its own GIL, so real parallelism |
| Calculating with NumPy, Polars, DuckDB | Usually nothing extra | These libraries already run in parallel in C or Rust, outside the GIL |
| A bit of both | Processes for the heavy part, threads or `asyncio` for the waiting part | Pick the tool per part |

The third row surprised me when I wrote my [Pandas, Polars and DuckDB benchmark]({{ site.baseurl }}{% post_url 2026-05-18-pandas-polars-duckdb-benchmark %}). Polars and DuckDB used all my cores without me writing a single line of multiprocessing code. Polars got about 4 times faster from the extra cores, close to the 4.4x I got here with processes.

One more thing to know: the GIL is slowly going away. Python 3.13 added an experimental **free-threaded** build without the GIL, and Python 3.14 made that build officially supported. It is not the default yet, and many libraries are still catching up. But in a few years, "threads can't do parallel work in Python" may stop being true.

### Mistakes I made

- **Adding threads to a calculation-heavy script.** It became slower, as you saw in Figure 3. Check first if your task is waiting or working.
- **Starting more processes than cores.** More workers is not always better. On my laptop, the gain after 6 or 8 processes was small.
- **Sending big data to processes.** Every argument is copied to the other process. If you send a 2 GB DataFrame to 8 processes, you copy it 8 times. Send a file path instead and let each process read its own part.
- **Forgetting about shared data in threads.** Lists and dictionaries shared between threads need care. A lock or a queue (`queue.Queue`) keeps them safe.

### Final thoughts

If I had to say it in one line: **concurrency is about switching, parallelism is about doing things at the same time, and threads and processes are the workers you use for both.**

The best lesson for me was to measure instead of guess. A five-minute test like the one above tells you more than any discussion about which one is "faster". Your task will tell you what it needs, as long as you ask if it is working or waiting.

**References**
- Pike, R. (2012). [Concurrency is not Parallelism](https://go.dev/blog/waza-talk). Talk at Heroku Waza.
- Python Software Foundation. [concurrent.futures: Launching parallel tasks](https://docs.python.org/3/library/concurrent.futures.html).
- Python Software Foundation. [asyncio: Asynchronous I/O](https://docs.python.org/3/library/asyncio.html).
- Gross, S. (2023). [PEP 703: Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-0703/).
- Amdahl, G. M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. *AFIPS Conference Proceedings*.
