# Design for ≤256B Allocations

## Size Classes
16, 32, 64, 128, 256 bytes

## Per-Thread Cache
```c
struct ThreadCache {
    SizeClass* classes[5];
    uint32_t counts[5];
};
```

[Back to Wiki Home](Home)