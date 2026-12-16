# Buffer Cache Management System

A C-based implementation of a Buffer Cache Management System using Hash Tables, Circular Doubly Linked Lists, and an LRU (Least Recently Used) replacement policy.

## 📚 Documentation

**[Click here to view the Doxygen Documentation](Docs/html/index.html)**

## 📌 Project Overview

The Buffer Cache Management System manages file blocks in memory to reduce repeated access to simulated disk storage.

It maintains a collection of buffers, allowing frequently accessed blocks to remain in memory. When the cache becomes full, the system uses an LRU replacement policy to select an available buffer for reuse.

## ✨ Features

- Buffer cache initialization and destruction.
- Reading blocks from simulated disk storage.
- Hash table-based block lookup.
- LRU-based buffer replacement.
- Buffer pinning and releasing.
- Dirty buffer management.
- Individual buffer flushing.
- Flushing all dirty buffers.
- Circular doubly linked list for buffer management.
- Doxygen source-code documentation.

## 📁 Project Structure

```text
Buffer-Cache/
│
├── Buffer_Cache/
│   ├── buffer_cache.c
│   ├── buffer_cache.h
│   ├── buffer_cache_internals.h
│   ├── buffer_cache_types.h
│   └── Doxyfile
│
├── Docs/
│   └── html/
│       └── index.html
│
└── README.md
```

## ⚙️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | C |
| Documentation Tool | Doxygen |
| Data Structures | Hash Table |
| Data Structures | Circular Doubly Linked List |
| Replacement Policy | LRU |

## 🏗️ System Components

### 1. Buffer Cache

Manages available buffers and coordinates block lookup, allocation, replacement, and flushing.

### 2. Hash Table

Provides efficient lookup of cached blocks using file identifiers and block identifiers.

### 3. Buffer Header

Stores information about each cached block, including identifiers, state flags, pin count, and data pointer.

### 4. Free List and LRU Management

A circular doubly linked list maintains the ordering of available buffers.

- Front: Least Recently Used (LRU).
- Back: Most Recently Used (MRU).

### 5. Simulated Disk

Provides simulated disk storage for demonstrating block reading and writing without physical disk I/O.

## 🔧 Public API Functions

| Function | Description |
|---|---|
| `buffer_cache_init()` | Initializes the buffer cache. |
| `buffer_cache_destroy()` | Destroys the cache and releases memory. |
| `buffer_read()` | Retrieves a requested block and pins its buffer. |
| `buffer_release()` | Releases a buffer and updates its dirty state. |
| `buffer_flush()` | Flushes an individual dirty buffer. |
| `buffer_flush_all()` | Flushes all dirty buffers. |

## 🔄 General Workflow

1. Initialize the buffer cache.
2. Request a block using `buffer_read()`.
3. Access or modify the buffer data.
4. Release the buffer using `buffer_release()`.
5. Flush modified buffers when necessary.
6. Destroy the buffer cache.

## 📖 Generating Documentation

This project uses Doxygen to generate HTML documentation from source-code comments.

Run:

```bash
doxygen Doxyfile
```

Open the generated `html/index.html` file in a browser.

## 🎯 Project Objectives

- Understand buffer caching concepts.
- Implement efficient block lookup using hash tables.
- Apply LRU replacement using linked lists.
- Manage buffer states, pinning, and dirty buffers.
- Practice dynamic memory management in C.
- Generate structured documentation using Doxygen.

## 📝 Notes

- Disk operations are simulated rather than performed on physical storage.
- The project demonstrates fundamental buffer cache management concepts.

## 👨‍💻 Author

**Deadlad960**

---

*Buffer Cache Management System — Implemented in C.*
