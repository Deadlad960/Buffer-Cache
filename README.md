# Buffer Cache Management System

A C-based implementation of a Buffer Cache Management System using Hash Tables, Circular Doubly Linked Lists, and an LRU (Least Recently Used) replacement policy.

## 📌 Project Overview

The Buffer Cache Management System manages file blocks in memory to reduce repeated access to simulated disk storage.

It maintains a collection of buffers, allowing frequently accessed blocks to remain in memory. When the cache becomes full, the system uses an LRU replacement policy to select an available buffer for reuse.

The project demonstrates memory management, caching techniques, buffer replacement, and efficient data organization in C.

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
- Doxygen-based source code documentation.

## 📁 Project Structure

```text
Buffer_Cache/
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

## ⚙️ Technologies and Concepts

| Category | Technology |
|---|---|
| Programming Language | C |
| Documentation | Doxygen |
| Data Structure | Hash Table |
| Data Structure | Circular Doubly Linked List |
| Replacement Policy | LRU |
| Memory Management | Dynamic Memory Allocation |

## 🏗️ System Components

### 1. Buffer Cache

The buffer cache manages the available buffers and coordinates block lookup, allocation, replacement, and flushing.

### 2. Hash Table

The hash table provides efficient lookup of cached blocks using their file identifier and block identifier.

### 3. Buffer Header

Each buffer header maintains information about its corresponding block, including its identifiers, state, pin count, and data pointer.

### 4. Free List and LRU Management

A circular doubly linked list maintains the ordering of available buffers.

- Front: Least Recently Used (LRU).
- Back: Most Recently Used (MRU).

Buffers currently in use are protected through pinning.

### 5. Simulated Disk

The implementation uses simulated disk storage to demonstrate block reading and writing without performing physical disk I/O.

## 🔧 Public API Functions

| Function | Description |
|---|---|
| `buffer_cache_init()` | Initializes the buffer cache. |
| `buffer_cache_destroy()` | Destroys the cache and releases allocated memory. |
| `buffer_read()` | Reads or retrieves a requested block and pins its buffer. |
| `buffer_release()` | Releases a buffer and updates its dirty state. |
| `buffer_flush()` | Writes an individual dirty buffer to simulated disk storage. |
| `buffer_flush_all()` | Flushes all dirty buffers. |

## 🔄 General Workflow

1. Initialize the buffer cache.
2. Request a file block using `buffer_read()`.
3. Access or modify the returned buffer.
4. Release the buffer using `buffer_release()`.
5. Flush modified buffers when necessary.
6. Destroy the buffer cache when finished.

## 📚 Documentation

This project uses **Doxygen** to generate documentation from source-code comments.

The generated HTML documentation is included in the `Docs/html/` directory.

To view the documentation:

1. Open the `Docs` folder.
2. Open `html`.
3. Open `index.html` in a web browser.

### Regenerating Documentation

Make sure Doxygen is installed.

Run the following command from the `Buffer_Cache` source directory:

```bash
doxygen Doxyfile
```

The generated HTML documentation can then be placed in the `Docs/html/` directory.

## 🎯 Project Objectives

- Understand the working principles of buffer caching.
- Implement efficient block lookup using hash tables.
- Apply LRU replacement using linked-list-based management.
- Manage buffer states, pinning, and dirty buffers.
- Practice dynamic memory management in C.
- Generate structured source-code documentation using Doxygen.

## 📝 Notes

- Disk operations are simulated rather than performed on physical storage.
- The cache uses configurable buffer count, hash bucket count, and block size.
- The project focuses on buffer management and caching concepts.

## 👨‍💻 Author

**Deadlad960**

---

*Buffer Cache Management System — Implemented in C.*
