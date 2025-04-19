# UltraMalloc Architecture

## Core Components
```mermaid
graph LR
    A[Frontend] --> B[Thread Caches]
    A --> C[Size Classes]
    D[Middleware] --> E[Block Management]
    D --> F[Free Lists]
    G[Backend] --> H[OS Memory]
    G --> I[Guard Pages]
```

### Allocation Path
1. **Fast Path** (Thread cache)
2. **Medium Path** (Size class buckets)
3. **Slow Path** (OS requests)

### Data Structures
```c
typedef struct {
    size_t size;
    uint32_t flags;
    void* next;
} BlockHeader;

typedef struct {
    BlockHeader** free_lists;
    size_t class_count;
} SizeClassAllocator;
```

[Back to Wiki Home](Home)
```