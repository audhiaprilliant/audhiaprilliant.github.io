---
layout: post
title:  "pandas, Polars or DuckDB for Data Preprocessing?"
subtitle: "The same pipeline, the same data, three tools: time, memory, and what I would choose"
author: audhi
categories: [ article ]
tags: [ python, data engineering, benchmark ]
---
A cleaning script that took half a minute last year now takes much longer, because the data grew. A colleague says: "just use Polars." Another one says: "DuckDB, it is only SQL." You have been using pandas for years, and it works.

I did not want to choose by opinion. So I wrote one realistic preprocessing pipeline, ran it with all three tools on simulated data, and measured the **running time** and the **memory**. I also checked that all tools give the **same answer**, because a fast wrong result is useless.

The short version: Polars was the fastest, DuckDB came second (and it is very good as one SQL script), and pandas was the slowest, by a lot at two million rows. But the details are more interesting than the ranking, so let me show them. The code is in one project folder (a simulator, a runner and three notebooks), so the whole test can be repeated.

### The three tools

| | pandas | Polars | DuckDB |
|---|---|---|---|
| Version tested | 2.3.3 | 1.36.1 | 1.4.3 |
| Style | DataFrame methods | DataFrame expressions, eager or **lazy** | **SQL** |
| Runs on | mostly one core | all cores | all cores |
| Python dependencies | NumPy and a few more | none | none |

*Lazy* in Polars means that you describe the whole job first, and Polars optimises the plan before it runs anything. DuckDB works in a similar way when you give it one SQL query.

### The data: messy on purpose

Real preprocessing is about dirty data, so I simulated a dirty *orders* table (with a fixed seed, so it is the same every time), and a small *customers* table:

| Problem in the data | How it is simulated |
|---|---|
| Inconsistent text | 20 categories written in 120 different ways: `books`, `Books`, ` BOOKS `, ... |
| Missing values | 2% of quantities, 1% of prices, 5% of discounts |
| Duplicate rows | 1% of the rows are exact copies |
| Outliers | some zero prices, extreme prices and extreme quantities |
| Dates as text | `2022-04-06 03:55:01` as a string |

I made four sizes: **100,000, 500,000, 1 million and 2 million rows**, each saved as CSV and as Parquet. The 2-million-row CSV is 139 MB, and the Parquet file is about 3.4 times smaller.

Why stop at two million? My computer has 15.7 GB of RAM, but only about 2.4 GB was free during the test (other programs were open). Going bigger would push the memory to the disk and spoil the measurements. Keep this in mind when you read the results: this is a **medium-size data** test, not a big-data test.

### The pipeline: 11 steps

Every tool does exactly the same work:

1. **read** the orders and the customers
2. **clean_text**: trim spaces and fix the case of three text columns
3. **parse_dates**: text to timestamp
4. **dedupe**: drop exact duplicate rows
5. **fill_missing**: quantity gets 1, discount gets 0, price gets the *median of its category*
6. **filter_outliers**: keep realistic quantities and prices, remove cancelled orders
7. **features**: revenue, year, month, day of week, hour, weekend flag
8. **join** with the customers table
9. **window**: the rank of each order and the running total of revenue *for each customer*
10. **aggregate**: orders, revenue and distinct products by customer and month
11. **write** both result tables as Parquet

To show you how different the code looks, here are three of the steps in each tool.

**Clean the text of a column**

```python
# pandas
df["category"] = df["category"].str.strip().str.lower()

# Polars
df = df.with_columns(pl.col("category").str.strip_chars().str.to_lowercase())
```
```sql
-- DuckDB
SELECT * REPLACE (lower(trim(category)) AS category) FROM orders
```

**Fill missing prices with the median of the category**

```python
# pandas
d["unit_price"].fillna(d.groupby("category")["unit_price"].transform("median"))

# Polars
pl.col("unit_price").fill_null(pl.col("unit_price").median().over("category"))
```
```sql
-- DuckDB
coalesce(unit_price, median(unit_price) OVER (PARTITION BY category))
```

**Running total of revenue for each customer**

```python
# pandas
x = f.sort_values(["customer_id", "order_ts", "order_id"])
x["cum_revenue"] = x.groupby("customer_id")["revenue"].cumsum()

# Polars
f.sort(["customer_id", "order_ts", "order_id"]).with_columns(
    pl.col("revenue").cum_sum().over("customer_id").alias("cum_revenue"))
```
```sql
-- DuckDB
sum(revenue) OVER (PARTITION BY customer_id ORDER BY order_ts, order_id
                   ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cum_revenue
```

Polars and DuckDB make "do this *for each group*" very natural (`over` and `OVER`). In pandas, it often needs a sort and a `groupby` first.

I tested five variants: pandas, **Polars eager**, **Polars lazy** (one query plan), **DuckDB step by step** (one SQL statement and one table for each step), and **DuckDB as one SQL script**.

### How the test was done

A benchmark is easy to do badly, so these are the rules:

- **A fresh Python process for every run.** Then the memory of one run cannot help the next one, and the peak memory belongs to one tool only.
- **Library imports are not counted** in the time. (I measure them separately at the end.)
- **One warm-up run** for every setting, which I throw away, so that reading the file from the disk for the first time does not count.
- **Mixed order.** The runs go repeat by repeat, tool by tool. If the computer gets busy for a minute, it hits all tools.
- **Five measured runs** per setting (three at 2 million rows, because they are slow). In total, 200 runs, of which 162 were measured and 38 were warm-ups.
- **Memory** is the peak of the process, minus what it already used after the imports (about 21 MB for every tool).
- **Correctness first.** All tools must give the same number of rows and the same totals.

And the correctness result: **zero problems**. For every size and for both file formats, all five variants produced the same rows (for example, 1,834,450 clean rows and 1,281,900 customer-month rows from the 2-million-row file) and the same revenue totals, down to the last digits of floating-point rounding.

One more thing about noise. My computer was not quiet. The same pandas run at 2 million rows took between **15.7 and 31.5 seconds**. So in the charts, I show the **median** as a line, the **fastest to slowest run** as a band, and I use the **fastest run** for the speed-up numbers (the same idea as Python's `timeit`, which suggests to look at the minimum, because noise only makes things slower).

### Result 1: total time

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-total-time.png" alt="Line chart with log scales of the total pipeline time for pandas, Polars eager and lazy, and DuckDB step by step and as one SQL script, for 100 thousand to 2 million rows" />
  <figcaption>Figure 1: Total time of the pipeline (log scales). The line is the median and the band goes from the fastest to the slowest run.</figcaption>
</figure>

At 2 million rows (CSV input), in seconds:

| | Median | Fastest run | Slowest run | Rows per second (fastest) |
|---|---|---|---|---|
| pandas | 29.2 | 15.7 | 31.5 | 0.13 million |
| Polars (eager) | 2.8 | 2.2 | 3.4 | 0.91 million |
| Polars (lazy) | 2.8 | **1.9** | 2.8 | **1.05 million** |
| DuckDB (step by step) | 8.5 | 6.5 | 10.4 | 0.31 million |
| DuckDB (one SQL script) | 5.3 | 3.3 | 6.2 | 0.62 million |

The order is the same at every size: Polars, then DuckDB as one script, then DuckDB step by step, then pandas. How big is the gap?

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-speedup.png" alt="Grouped bar chart of how many times faster than pandas each variant is, for four data sizes. At 2 million rows Polars is 7.2 and 8.3 times faster, DuckDB 2.4 and 4.8 times" />
  <figcaption>Figure 2: How many times faster than pandas (fastest runs).</figcaption>
</figure>

At 2 million rows, Polars is **7 to 8 times faster** than pandas, DuckDB is **2.4 times** (step by step) or **4.8 times** (one script) faster. With the medians, the gaps are even larger (Polars is about 10 times faster), but I prefer to quote the cautious numbers.

Look also at the left side of the chart. At **100,000 rows**, the whole pandas pipeline takes 1.6 seconds at best, and Polars lazy takes 0.4. Polars is 3.8 times faster, but nobody waits for 1.2 seconds. **For small data, speed is not a reason to change tools.** The gap grows with the data.

### Result 2: memory

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-memory.png" alt="Line chart of extra peak memory in MB against rows. All five variants grow in a straight line from about 150 MB at 100 thousand rows to between 1,250 and 1,470 MB at 2 million rows" />
  <figcaption>Figure 3: Extra peak memory (in MB). It grows in a straight line with the number of rows, and the five variants are close.</figcaption>
</figure>

This was a surprise for me: **memory is almost the same for all of them**. At 2 million rows, the peak is between 1,256 MB (DuckDB, one script) and 1,470 MB (Polars eager). That is about **9 to 10.6 times the size of the CSV file**, whatever the tool. Polars uses a bit more, and pandas is not the worst (I did not investigate why).

My guess is simple: this pipeline keeps the full table in memory in all tools, and the table is large because of the text columns. The tools that are better with memory have a different trick (DuckDB can work with data larger than the memory by writing temporary files, and Polars has a streaming mode), but I did not test those here. What I *can* say is that for data that fits in memory, **you do not save memory by changing the tool**. You save *time*.

### Result 3: where does the time go?

The step-by-step versions record the time of each step. Here is the time profile of each tool, for the fastest run at 2 million rows:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-steps-stacked.png" alt="Stacked horizontal bars showing the time of 11 steps for pandas (14.5 seconds), Polars eager (1.7 seconds) and DuckDB step by step (6.2 seconds)" />
  <figcaption>Figure 4: Time of each step in the fastest run at 2 million rows.</figcaption>
</figure>

In pandas, three things take most of the time: the **window step** (sorting and the running total, 4.1 s), **writing** the Parquet files (2.6 s) and **reading** the CSV (2.1 s). Then come cleaning the text (1.3 s) and removing duplicates (1.4 s). Which steps are better in which tool?

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-step-speedup.png" alt="Heatmap table with the speed-up of Polars and DuckDB compared with pandas for each of 11 steps. Polars is faster in all steps, up to 36 times for parse dates. DuckDB is slower than pandas in fill missing and filter outliers" style="max-width: 460px" />
  <figcaption>Figure 5: Speed-up compared with pandas, step by step. Above 1× the tool is faster than pandas. The orange cells are the steps where pandas wins.</figcaption>
</figure>

- **Polars wins every step**, and the biggest wins are in the text and date steps: `parse_dates` is 36 times faster, and `clean_text` is 24 times faster. These are string operations, which pandas does slowly (it stores text as Python objects).
- **DuckDB is faster in most steps, but not all.** pandas is faster than step-by-step DuckDB in `fill_missing` (DuckDB is 0.5×) and in `filter_outliers` (0.3×). These steps are small and cheap in pandas, while my step-by-step DuckDB has to build a whole new table after every step. (This is my explanation, I did not profile it.) It is probably also why the **one-script version** of DuckDB is so much faster (3.3 s against 6.5 s): it does not need to build a table after every step, and DuckDB can plan the whole thing at once.

The lesson for DuckDB is: **write the pipeline as one query, not as a chain of tables**.

### Result 4: is it only the number of cores?

Fair question. pandas runs on one core for most of its work, and the other tools use all 16 threads of my CPU. So I also ran Polars and DuckDB with **one thread**:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-threads.png" alt="Bar chart comparing one thread and all cores for Polars and DuckDB, with a dashed line for pandas at 15.7 seconds" />
  <figcaption>Figure 6: Fastest run at 2 million rows, with one thread and with all cores. The dashed line is pandas.</figcaption>
</figure>

Using all cores makes Polars about **4 times** faster, and DuckDB 2.4 to 3.2 times. That is a big part of the story. But even with one thread:

- **Polars is still 1.7 to 2.1 times faster than pandas.** So it is not only the cores. My guess is the engine itself: faster string handling (no Python objects for text) and a smarter plan, but I did not test each part.
- DuckDB as one script is 1.5 times faster than pandas.
- DuckDB step by step, on one thread, is about as fast as pandas (1.0×).

So the gap is partly "more cores" and partly "better engine". On a small cloud machine with one or two cores, expect a smaller advantage.

### Result 5: does Parquet change the winner?

In real projects, the raw data is often CSV, and Parquet comes later. I ran the same pipeline with Parquet input:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bench-csv-vs-parquet.png" alt="Grouped bars of the fastest time with CSV input and with Parquet input for five variants. The pairs are almost equal" />
  <figcaption>Figure 7: Fastest run at 2 million rows, with CSV input and with Parquet input.</figcaption>
</figure>

**Almost no change.** The order of the tools is the same, and the best times with CSV and with Parquet are within about 10% of each other. The reason is that reading the file is only a small part of the pipeline (in pandas, 2.1 s out of 14.5 s). If you want a faster pipeline, do not expect to find it in the file format alone. (Parquet is still a good idea for storage: the file is 3.4 times smaller, and it keeps the data types.)

One small thing: pandas needed **more memory with Parquet** (1,764 MB against 1,277 MB with CSV). The other tools changed much less.

### Something else: import time

For a small script, or a function that starts often, the time to import counts too. Median of five fresh starts on my computer: DuckDB 0.24 s, Polars 0.73 s, pandas 1.21 s (the computer was busy, so treat it as a rough number). pandas also brings NumPy and a few other packages, while Polars and DuckDB have no Python dependencies at all.

### So, which one should you choose?

Here is how I read the numbers. First the facts from the test, then my opinion.

| | pandas | Polars | DuckDB |
|---|---|---|---|
| Speed at 2M rows (fastest run) | 15.7 s | **1.9 to 2.2 s** | 3.3 s (one script), 6.5 s (step by step) |
| Extra memory at 2M rows | 1,277 MB | 1,448 to 1,470 MB | **1,256 to 1,356 MB** |
| Result is correct | yes | yes | yes |
| Gain from many cores | none | **4×** | 2.4 to 3.2× |
| Still faster with 1 thread? | (reference) | **yes, 1.7 to 2.1×** | one script yes (1.5×), step by step no |

And the parts that I did **not** measure, which are my own opinion:

- **pandas** has the biggest ecosystem. scikit-learn, statsmodels, most plotting libraries and most tutorials expect a pandas DataFrame, and everyone in the team probably knows it.
- **Polars** has expressions that are easy to read once you learn them, and a lazy mode that gives you an optimiser for free. The API changed quickly over the last years, so check the version in your code.
- **DuckDB** is the best choice if your team thinks in SQL, if the data is a pile of Parquet or CSV files, or if the data is bigger than your memory. It can also query a pandas or a Polars DataFrame directly, so you can mix the tools.

**My choice for the preprocessing step of a data pipeline:** **Polars with the lazy API** as the default, and **DuckDB** when the logic is easier to write (or to share with colleagues) in SQL. Keep **pandas** for the "last mile": exploration on small data, and the moment when you hand the cleaned data to a library that wants a pandas DataFrame (`.to_pandas()` is one line). In my test, the first two finished in 2 to 5 seconds a job that costs pandas 15 to 30 seconds. On data that will keep growing, that gap only gets bigger.

If your data is **small** (a few hundred thousand rows or less) and your code works, I would not rewrite it. The saving is seconds, and the cost is your time.

### What this test does not tell you

- **The data is simulated.** Real data has other shapes: very wide tables, many long strings, skewed groups. The ranking could change.
- **One computer, one operating system (Windows), and a noisy one.** The memory was almost full and other programs were open. This is why I show ranges and use the fastest run. A quiet server may give different numbers, but I expect the same order.
- **Only up to 2 million rows.** I could not go bigger without swapping. For 50 million rows or more, memory limits start to matter, and the tools differ in what they do then.
- **One pipeline.** Other jobs (for example, many joins, or sorting only) can show a different pattern.
- **Default settings.** Nothing was tuned. pandas can be faster with the `pyarrow` engine or with `category` types, for example, and DuckDB has settings for threads and memory. I did not test those.
- **Memory is the peak working set of the process.** On a computer with little free RAM, the operating system can move memory to the disk, and this changes the picture a little.

**References**
- [pandas](https://pandas.pydata.org/), [Polars](https://pola.rs/) and [DuckDB](https://duckdb.org/) documentation.
- Python documentation for [`timeit`](https://docs.python.org/3/library/timeit.html), which explains why the fastest run is the most useful number for noisy timings.
