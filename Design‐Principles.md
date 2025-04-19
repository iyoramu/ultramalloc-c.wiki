# Core Design Philosophy

## Guiding Principles
1. **Zero-overhead for releases**
2. **Diagnosability without recompilation**
3. **Secure-by-default**

## Key Decisions
| Component | Choice | Rationale |
|-----------|--------|-----------|
| Alignment | 16-byte | SIMD friendly |
| Header | 8 bytes | Minimal overhead |
| Threading | Fine-grained locks | Balanced contention |

## Constraints
- Minimum allocation: 16 bytes
- Maximum single alloc: 1GB
- No initialization required

[Back to Wiki Home](Home)