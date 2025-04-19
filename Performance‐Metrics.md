# Performance Benchmarks

## Throughput (ops/sec)
| Size | UltraMalloc | System |
|------|------------|--------|
| 16B  | 14.2M      | 9.8M   |
| 1KB  | 9.1M       | 7.3M   |

## Memory Efficiency
- Internal fragmentation: <10%
- External fragmentation: <5%

## Measurement Protocol
1. 10,000 iteration warmup
2. 100,000 sample measurements
3. CPU pinning enabled

[Back to Wiki Home](Home)