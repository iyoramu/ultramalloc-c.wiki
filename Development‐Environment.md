# Setup Guide

## Requirements
- GCC 10+ or Clang 12+
- CMake 3.20+
- Linux kernel 5.4+

## Debug Build
```bash
cmake -DDEBUG=ON -DSANITIZE=ON ..
```

## Profiling
```bash
perf record ./benchmarks/throughput
```

[Back to Wiki Home](Home)