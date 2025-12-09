# 🚀 Parallel Merge Sort in C++

A high‑performance **multithreaded Merge Sort** implementation in C++ using `std::thread`, designed to showcase parallel computing, algorithm optimization, and structured software development.

This project compares:

* **Standard Merge Sort (Single-threaded)**
* **Parallel Merge Sort (Multithreaded)**

and demonstrates how multithreading significantly improves sorting performance on modern multi‑core CPUs.

---

## 📌 Features

* Fully implemented **Merge Sort** algorithm
* **Parallelized version** using `std::thread`
* Automatic switching to sequential sort when subproblem < threshold
* Clean class-based design (`MergeSort` & `ParallelMergeSort`)
* Benchmarked using real-world data (10 million integers)
* Portable C++17 code

---

## 📊 Performance Benchmark

All tests were performed on 10,000,000 random integers.

| System            | MergeSort (Single Thread) | ParallelMergeSort |
| ----------------- | ------------------------- | ----------------- |
| 4 threads / cores | ~27.6 sec                 | ~4.96 sec         |
| 8 threads / cores | ~23.7 sec                 | ~1.42 sec         |

🔥 Parallel Merge Sort achieved **6–18× speed improvement** depending on CPU core count.

---

## 🧠 Project Structure

```
src/
├── main.cpp
├── sorting/
│   ├── mergeSort.cpp
│   ├── mergeSort.hpp
│   ├── parallelMergeSort.cpp
│   └── parallelMergeSort.hpp
```

---

## 🛠️ Build & Run Instructions

Use `g++` with threading support:

```bash
g++ -std=c++17 -pthread main.cpp sorting/mergeSort.cpp sorting/parallelMergeSort.cpp -o sort_test

```

Run the program:

```bash
./sort_test
```

---

## 🧩 How It Works

### 🔸 Sequential Merge Sort

* Recursively splits array
* Merges sorted halves
* Classic O(N log N) sorting

### 🔸 Parallel Merge Sort

* Splits the array similar to merge sort
* Each half is sorted in a **separate thread**
* Threads are joined before merging
* Uses threshold (e.g., 5000) to avoid thread overhead on small subproblems

---

## 📝 Sample Output

```
MergeSort time taken: 27.7122 seconds
ParallelMergeSort time taken: 4.59428 seconds
```

---

## 🎯 Why This Project Is Resume‑Ready

This project demonstrates:

* Strong understanding of **C++ algorithms**
* Real-world **multithreading & concurrency**
* **Performance engineering** (benchmarks, optimization)
* Good **software architecture** (clean OOP structure)
* Ability to work with **large datasets (10M integers)**

💼 **Perfect for final-year engineering projects or system-level developer roles.**

---

## 📚 Topics Covered (Useful for Interviews)

* Thread creation, joining, lambda capture
* Race-condition-free merging
* Cache-friendly vector operations
* Divide-and-Conquer algorithm design
* CPU parallelism & workload balancing

---

## 🔮 Possible Improvements

* Dynamic thread pool
* Using `std::async` / task-based parallelism
* SIMD optimizations
* File-based input/output for even larger datasets

---

## 📄 License

This project is open-source under the MIT License.

---

## 🤝 Contributing

Pull requests and improvements are welcome!

---

## ⭐ If you use this project, consider giving it a star on GitHub!
