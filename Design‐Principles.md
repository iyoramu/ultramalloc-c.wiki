# 🎯 UltraMalloc Design Principles

## Core Philosophy

### 1. **Performance First**
```mermaid
pie
    title Optimization Focus Areas
    "Allocation Speed" : 40
    "Memory Efficiency" : 30
    "Thread Scalability" : 20
    "Debug Features" : 10
```

### 2. **Diagnosability**
- Built-in instrumentation with <5% overhead
- Runtime-configurable tracing:
  ```c
  setenv("ULTRAMALLOC_TRACE", "blocks,fragmentation", 1);
  ```

### 3. **Security by Default**
- Guard pages between allocations
- Free-list poisoning pattern: `0xBADF00D`
- Allocation canary values

## Key Design Decisions

| Component | Implementation Choice | Rationale |
|-----------|-----------------------|-----------|
| **Small Allocations** | Per-thread cache + size classes | Reduce lock contention |
| **Large Allocations** | Direct mmap with guard pages | Isolate big chunks |
| **Free Operations** | Delayed coalescing | Balance perf/fragmentation |
| **Alignment** | 16-byte boundary | SSE/AVX compatibility |

## Constraints & Guarantees

✅ **Must Support**
- Allocation sizes: 16B to 1GB
- Thread-safe operations
- Zero initialization option

❌ **Will Not Support**
- Allocations >1GB (use direct mmap)
- Non-power-of-2 alignments
- Legacy systems without virtual memory

## Evolution Principles

1. **Backward Compatibility**
   - API versioning with `ULTRAMALLOC_V2` macros
   - Deprecation warnings for old features

2. **Portability Layer**
   ```c
   #if defined(_WIN32)
   #define OS_ALLOC(size) VirtualAlloc(...)
   #else
   #define OS_ALLOC(size) mmap(...)
   #endif
   ```

3. **Tunable Parameters**
   ```bash
   # Runtime configuration
   export ULTRAMALLOC_CACHE_SIZE=16384
   export ULTRAMALLOC_MMAP_THRESHOLD=131072
   ```

[Back to Wiki Home](Home.md) | [View Architecture](Architecture)