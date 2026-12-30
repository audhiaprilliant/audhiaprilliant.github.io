---
layout: post
title:  "Rust and Memory: Stack, Heap and Ownership"
subtitle: "How Rust cleans up memory without a garbage collector"
author: audhi
categories: [ article ]
tags: [ programming, rust ]
math: true
---
Most of my code is Python. I never think about memory in Python. I create a list, I use it, and somewhere in the background the language cleans it up for me. So when I started learning Rust, the part about memory was the hardest one for me, and also the most interesting.

I learned Rust from the [Tutorial Rust Dasar](https://www.youtube.com/watch?v=FkASrE05VY4&list=PL-CtdCApEFH-eZEVNvpvKULzy460jbynw) video by Programmer Zaman Now. It is a long video (more than 10 hours) in Bahasa Indonesia, and the part about memory management, ownership and borrowing really changed how I see programs. In this post I write down what I understood, in my own words. I also ran some small tests on my laptop and compared Rust with Python, because I wanted to see the difference with my own eyes, not only hear about it.

### How other languages handle memory

Every program needs memory to store data. And at some point, that data is not needed anymore, so the memory must be given back. Most languages solve this in one of these ways.

**Garbage collection.** Java, Go, C# and JavaScript work like this. You create as much data as you want. From time to time, a garbage collector looks for data that nobody uses anymore and deletes it. It is easy for the programmer, but the cleaning does not happen right away. Unused data can stay in memory for a while, and the collector itself needs CPU time.

**Reference counting.** This is what Python mostly does. Every object keeps a counter of how many names point to it. When the counter goes down to zero, the object is deleted right away. Python also has a small garbage collector on the side, for objects that point to each other in a circle, because their counter never reaches zero.

**Manual memory management.** C and C++ work like this. You ask for memory yourself, and you must free it yourself. It is fast, but if you forget to free it, the memory leaks. If you free it twice, or use it after freeing, the program can crash or become a security hole.

Rust does none of these. It has no garbage collector, no counter on every object, and you also do not free memory by hand. To understand how this works, we need two words first: **stack** and **heap**.

### The stack and the heap

Rust puts data in one of two places in memory.

The **stack** is like a pile of plates. You can only put a plate on top, and you can only take the plate from the top. Last in, first out. Every value on the stack must have a **fixed size** that Rust knows before the program runs: numbers, booleans, characters, and arrays or tuples made of them.

The **heap** is more like a big warehouse. When you want to store something there, you ask the **memory allocator**. It finds an empty space big enough for your data and gives you back a **pointer**: a small note that says where your data is. The heap is for data whose size can change while the program runs, like a `String` or a `Vec`.

The nice trick is this: the pointer itself has a fixed size, so the pointer lives on the stack, and the real data lives on the heap.

I checked the sizes with `std::mem::size_of` on my 64-bit laptop:

| Type | Size on the stack | Where the data is |
|---|---|---|
| `i32` | 4 bytes | stack |
| `f64` | 8 bytes | stack |
| `bool` | 1 byte | stack |
| `char` | 4 bytes | stack |
| `[i32; 3]` | 12 bytes | stack |
| `(i32, f64)` | 16 bytes | stack |
| `&str` | 16 bytes | pointer and length on the stack, text inside the program |
| `String` | 24 bytes | pointer on the stack, text on the heap |
| `Vec<i32>` | 24 bytes | pointer on the stack, items on the heap |

Why is a `String` always 24 bytes, no matter how long the text is? Because what sits on the stack is only three numbers, each 8 bytes on a 64-bit computer:

$$\underbrace{8}_{\text{pointer}} + \underbrace{8}_{\text{length}} + \underbrace{8}_{\text{capacity}} = 24 \text{ bytes}$$

A `String` with "Eko" and a `String` with a whole book both use 24 bytes on the stack. Only the heap part is different.

### Following one example through memory

The video uses an example like this one. Function `a` creates a number and a string, then calls function `b`, which does the same:

```rust
fn function_a() {
    let a = 10;
    let b = String::from("Kurniawan");
    function_b();
    println!("{} {}", a, b);
} // a and b are dropped here, and the heap memory of b is freed

fn function_b() {
    let a = 10;
    let b = String::from("Eko");
    println!("{} {}", a, b);
} // a and b are dropped here
```

When the program is inside `function_b`, the memory looks like this:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/rust-stack-heap.png" alt="Diagram of the stack and heap. The stack has a frame for function_a with a = 10 and b, a String of 24 bytes pointing to Kurniawan on the heap. On top of it is a frame for function_b with a = 10 and b pointing to Eko on the heap." />
  <figcaption>Figure 1: The stack and the heap while <code>function_b</code> is running. Sizes are from my 64-bit laptop.</figcaption>
</figure>

Each function call gets its own block on the stack, called a **stack frame**. The frame of `function_b` sits on top of the frame of `function_a`. The two `a` values (4 bytes each) live directly in the frames. The two `b` values are small 24-byte records that point to the text on the heap.

Now the important part. When `function_b` ends, its frame is removed from the top of the stack. Its `b` goes out of scope, so Rust calls a special function named `drop`, and the 3 bytes of "Eko" on the heap are freed **at that exact moment**. Then `function_a` ends, and the same happens to "Kurniawan".

No garbage collector had to search for anything. No programmer had to write `free()`. The compiler knows exactly where each variable's scope ends, so it puts the cleanup code there for you.

### Ownership: the rule that makes it work

How does Rust know when heap data can be freed? With **ownership**. The video explains it with three rules:

1. Every value has an **owner** (usually a variable).
2. There can only be **one owner at a time**.
3. When the owner goes out of scope, the value is **dropped**.

The second rule is the surprising one. In Python, two variables can point to the same list, and nobody worries about it. In Rust, if two variables owned the same heap data, Rust would not know which one should free it. Free it twice, and you have a bug. So Rust does not allow it.

For small fixed-size values, this is no problem, because they are simply **copied**:

```rust
let x = 10;
let mut y = x;   // y gets its own copy of 10
y = y + 10;
println!("{} {}", x, y);   // 10 20
```

But for heap data, assigning to a new variable **moves** the ownership:

```rust
let name1 = String::from("Eko");
let name2 = name1;          // ownership moves to name2
println!("{}", name1);      // error!
```

The compiler stops you with a clear message:

```
error[E0382]: borrow of moved value: `name1`
  |     let name1 = String::from("Eko");
  |         ----- move occurs because `name1` has type `String`,
  |               which does not implement the `Copy` trait
  |     let name2 = name1;
  |                 ----- value moved here
  |     println!("{}", name1);
  |                    ^^^^^ value borrowed here after move
help: consider cloning the value if the performance cost is acceptable
```

If you really need two separate strings, you ask for it with `.clone()`:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/rust-move-clone.png" alt="Two diagrams. Move: name1 is crossed out and name2 points to the single Eko on the heap. Clone: name1 and name2 each point to their own copy of Eko on the heap." />
  <figcaption>Figure 2: A move copies only the 24 bytes on the stack. A clone copies the heap data too.</figcaption>
</figure>

This is where the memory saving becomes clear. A move copies only 24 bytes, no matter how big the string is. A clone copies everything. The video gives an example of a 10 MB string, so I tried exactly that. For a 10 MB string:

$$10 \times 1024 \times 1024 = 10{,}485{,}760 \text{ bytes}$$

A move copies 24 of them. A clone copies all of them, about $$10{,}485{,}760 / 24 \approx 437{,}000$$ times more. On my laptop, the clone took about **5.4 milliseconds**. The move was too fast for my timer to measure at all. So Rust's default (move, not copy) is also the cheap one, and the expensive one (clone) must be written on purpose. You can always see in the code where the copying happens.

### Borrowing: using data without owning it

Moving everything around would be annoying. If I pass a `String` to a function, I lose it, unless the function gives it back. The answer is a **reference**, written with `&`. Making a reference is called **borrowing**:

```rust
fn full_name(first: &String, last: &String) -> String {
    format!("{} {}", first, last)
}

let first = String::from("Eko");
let last = String::from("Khannedy");
let name = full_name(&first, &last);
println!("{} ({} and {} are still usable)", name, first, last);
```

The function only borrows the two strings. Nothing is copied, nothing is moved, and when the function ends, nothing is freed, because the function was never the owner. Like borrowing a book from a friend: you can read it, but you must give it back, and by default you cannot write in it. (A reference is read-only unless you ask for `&mut`.)

The compiler also checks that a reference never lives longer than the data it points to. So the classic C bug of "using memory that was already freed" cannot happen in safe Rust. And all these checks happen when you **compile**, not while the program runs. They cost nothing at runtime.

### My test 1: how big is one number?

In Python, everything is an object, even a small number. Each object carries extra information with it: its type, its reference counter, and the value itself. And every object lives on the heap. I checked the sizes with `sys.getsizeof` in Python 3.12 and compared them with Rust:

| Value | Rust | Python |
|---|---|---|
| `10` | 4 bytes (`i32`) | 28 bytes |
| `1.5` | 8 bytes (`f64`) | 24 bytes |
| `True` | 1 byte (`bool`) | 28 bytes |
| `"Eko"` | 24 + 3 = 27 bytes (`String`) | 44 bytes |

For one value, this does not matter. For many values, it does. Let's take one million numbers. A Rust `Vec<i32>` keeps them side by side in one block on the heap:

$$1{,}000{,}000 \times 4 \text{ bytes} = 4{,}000{,}000 \text{ bytes} \approx 4 \text{ MB}$$

A Python list does not keep the numbers themselves. It keeps a pointer (8 bytes) to each number object, and each number object is 28 bytes, which Python's allocator rounds up to 32:

$$1{,}000{,}000 \times (8 + 32) \text{ bytes} = 40{,}000{,}000 \text{ bytes} \approx 40 \text{ MB}$$

I measured it with `tracemalloc`, and it was 40,000,456 bytes. Very close.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/rust-million-integers.png" alt="Bar chart of memory for one million integers: Rust Vec of i32 4.0 MB, NumPy int32 array 4.0 MB, Rust Vec of i64 8.0 MB, Python list 40.0 MB." />
  <figcaption>Figure 3: Memory for one million integers, measured on my laptop (Rust 1.93, Python 3.12).</figcaption>
</figure>

So the same one million numbers take **10 times** more memory in a plain Python list. This also explains something I used for years without thinking: why NumPy is so much better for big data. A NumPy array stores the raw numbers in one block, exactly like Rust does. It is 4 MB too.

### My test 2: memory over time

Next, I wanted to see *when* memory is given back. So I wrote the same small program in Rust and in Python. Each one runs a loop 300 times. In every loop, it creates a new 10 MB buffer on the heap, uses it, and then throws it away.

```rust
for i in 0..300u64 {
    let buf = vec![(i % 200) as u8 + 1; 10 * 1024 * 1024];   // 10 MB on the heap
    total += buf[i as usize * 1000] as u64;
    thread::sleep(Duration::from_millis(5));
}                                                            // buf is dropped here, every loop
```

```python
for i in range(300):
    buf = bytearray([i % 200 + 1]) * (10 * 1024 * 1024)     # 10 MB on the heap
    total += buf[i * 1000]
    time.sleep(0.005)
```

While each program ran, another Python script checked its private memory every few milliseconds:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/rust-memory-over-time.png" alt="Line chart of private memory during 300 loop iterations. Rust stays flat at 10.6 MB, the size of one buffer. Python jumps between 15.7 MB and 25.8 MB the whole time. A zoom on iterations 100 to 110 shows Python switching between one buffer plus the interpreter and two buffers." />
  <figcaption>Figure 4: Memory of the same loop in Rust and Python on my laptop (Rust 1.93, Python 3.12, Windows 11). The right side zooms in on 10 iterations.</figcaption>
</figure>

The Rust line is boring, and that is the point. It stays at **10.6 MB** the whole time, which is just one buffer. Each old buffer is freed at the end of its loop, before the next one is made.

Python surprised me a bit. Thanks to reference counting, it does free every old buffer. Memory does not pile up. But the line is higher, for two reasons.

First, the Python interpreter itself needs about 5.7 MB before my code does anything. The Rust program starts at 0.6 MB.

Second, look at the zoom on the right. Python keeps jumping up to 25.8 MB, which is two buffers. This happens on the line `buf = bytearray(...)`. Python builds the new buffer first, and only then points `buf` to it. During that time, `buf` still points to the old buffer, so its counter is still 1 and it cannot be freed. For a moment, both buffers are in memory. In Rust, `buf` belongs to the loop body. Its scope ends at the end of every loop, so the old buffer is already gone before the new one is created.

Over three runs, Python used on average **21.2 MB** during the loop, and Rust used 10.6 MB:

$$\frac{21.2 \text{ MB}}{10.6 \text{ MB}} = 2 \text{ times more memory}$$

You can also see the same idea at the end of the Python line. After the loop is finished, it stays at 15.7 MB. In Python, a variable created inside a loop still exists after the loop, so the last buffer stays alive until the program ends.

To be fair to Python, I can fix this by hand. When I added `del buf` at the end of the loop, the peak went down from 25.8 MB to 15.8 MB (one buffer plus the interpreter). But that is the difference. In Python I have to remember it. In Rust the scope does it for me. And if my Python objects point to each other in a circle, the counter never reaches zero, and they wait for the garbage collector. I did not test that case, because 300 buffers of 10 MB could fill 3 GB of RAM on my laptop.

### My test 3: why the stack is fast

The heap is flexible, but asking the allocator for space takes time. The stack is just "move the top of the pile up a bit". I measured how long it takes to create and throw away 8 numbers, 10 million times, in a release build:

```rust
let a = [1i64; 8];        // on the stack
let v = vec![1i64; 8];    // on the heap
```

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/rust-stack-vs-heap-speed.png" alt="Bar chart: creating 8 numbers on the stack takes 1.35 nanoseconds, on the heap 87.34 nanoseconds." />
  <figcaption>Figure 5: Time per operation, best of five runs of 10 million each, on my laptop.</figcaption>
</figure>

The same 8 numbers cost **1.35 ns** on the stack and **87.34 ns** on the heap. That is about $$87.34 / 1.35 \approx 65$$ times slower on the heap. One heap allocation is still very fast for a human, but inside a loop that runs millions of times, it adds up. In Python I never get this choice, because every value is an object on the heap. In Rust, the stack is the default. This is one reason Rust likes to keep fixed-size data on the stack by default, and why `Vec` and `String` grow their capacity in big jumps (8, 16, 32, 64...) instead of asking the allocator for one more byte each time. When I pushed 33 characters into an empty `String` one by one, the capacity changed only 4 times, not 33 times.

### So why is Rust so good with memory?

Putting it all together:

- **No garbage collector.** Memory is freed as soon as the owner goes out of scope. No waiting, no extra memory sitting around, no pauses while a collector runs.
- **The stack for fixed-size data.** Numbers, arrays and the small "header" of a `String` or `Vec` live on the stack, which is fast and cleaned up automatically when a function ends.
- **No extra baggage per value.** An `i32` is 4 bytes. In Python the same number is a 28-byte object on the heap.
- **Move instead of copy.** Passing a big `String` or `Vec` to someone else costs 24 bytes, not the whole data. Expensive copies need an explicit `.clone()`.
- **Borrowing.** Functions can use data without copying it or taking it.
- **All checks at compile time.** Ownership and borrowing rules are checked before the program runs, so there is no runtime cost for them.

### What confused me at first

- **Mutable is not the same as growable.** A `let mut x = 10` can change its value, but it is still a fixed-size `i32` on the stack. "Fixed size" is about the type, not about whether you can change it.
- **The compiler fights you in the beginning.** "Value moved here" errors appeared in almost every program I wrote in the first week. After some time I started to see them as help, not as punishment.
- **Clone is not evil.** When I was stuck, I used `.clone()` everywhere just to make the code compile. That is fine while learning. Later you can replace some clones with references.

### Final thoughts

Rust's memory model looks strict at first. One owner, moves, borrows, error messages everywhere. But after comparing it with Python on my own laptop, it made sense to me. Rust gives the speed and low memory use of manual memory management, without asking me to call `free()` myself, and without a garbage collector running in the background.

If you speak Bahasa Indonesia and want to learn Rust, I really recommend the Programmer Zaman Now video. Take the memory and ownership part slowly. Everything else in Rust is built on top of it.

**References**
- Programmer Zaman Now. [Tutorial Rust Dasar (Bahasa Indonesia)](https://www.youtube.com/watch?v=FkASrE05VY4&list=PL-CtdCApEFH-eZEVNvpvKULzy460jbynw). YouTube.
- Klabnik, S., & Nichols, C. [The Rust Programming Language, Chapter 4: Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html).
- Rust documentation. [std::mem::size_of](https://doc.rust-lang.org/std/mem/fn.size_of.html).
- Rust documentation. [The Drop trait](https://doc.rust-lang.org/std/ops/trait.Drop.html).
