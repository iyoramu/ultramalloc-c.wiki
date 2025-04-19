# 🖥️ Windows Porting Guide

## Core Compatibility Layer

### Memory Operations
```c
// ultra_win32.h
#if defined(_WIN32)
#define UM_VIRTUAL_ALLOC(size) VirtualAlloc(NULL, size, MEM_COMMIT|MEM_RESERVE, PAGE_READWRITE)
#define UM_VIRTUAL_FREE(ptr) VirtualFree(ptr, 0, MEM_RELEASE)
#define UM_PAGE_SIZE() SYSTEM_INFO si; GetSystemInfo(&si); return si.dwPageSize;
#endif
```

### Thread Local Storage
```c
__declspec(thread) static ThreadCache* tls_cache;

void um_init_thread_cache() {
    if (!tls_cache) {
        tls_cache = create_thread_cache();
    }
}
```

## Key Porting Challenges

| Unix Feature | Windows Equivalent | Notes |
|-------------|--------------------|-------|
| `mmap` | `VirtualAlloc` | Requires different flags |
| `munmap` | `VirtualFree` | Release semantics differ |
| `pthread` | `SRWLOCK` | Slim reader/writer locks |
| `sbrk` | Not available | Use VirtualAlloc exclusively |

## Implementation Checklist

1. **Memory Management**
   - [ ] Replace all `mmap/munmap` calls
   - [ ] Implement guard pages using `PAGE_NOACCESS`
   - [ ] Add `__try/__except` for memory access faults

2. **Threading**
   - [ ] Convert pthread mutexes to `SRWLOCK`
   - [ ] Implement TLS using `__declspec(thread)`
   - [ ] Add `FlushProcessWriteBuffers()` where needed

3. **Debugging**
   ```c
   #if _DEBUG
   _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
   #endif
   ```

## Testing Matrix

| Test Case | Status | Notes |
|-----------|--------|-------|
| Basic allocation | ✅ | 16B-1MB working |
| Thread contention | ⚠️ | Needs more stress testing |
| Large (>1MB) allocs | ✅ | VirtualAlloc works |
| Alignment | ❌ | Pending AVX-512 fixes |

## Performance Considerations

1. **Locking Strategy**
   ```c
   // Prefer SRWLOCK over CRITICAL_SECTION for allocator
   SRWLOCK g_heap_lock;
   InitializeSRWLock(&g_heap_lock);
   ```

2. **NUMA Awareness**
   ```c
   VirtualAllocExNuma(GetCurrentProcess(), ...);
   ```

3. **API Hooking Protection**
   ```c
   BOOL IsLegitPointer(LPVOID ptr) {
       MEMORY_BASIC_INFORMATION mbi;
       return (VirtualQuery(ptr, &mbi, sizeof(mbi)) && 
              (mbi.Protect & (PAGE_READWRITE|PAGE_EXECUTE_READWRITE)));
   }
   ```

[Back to Wiki Home](Home)