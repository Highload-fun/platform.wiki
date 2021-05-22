`STDIN` is a file in RAM. That's why you can use `STDIN_FILENO` to get access to the file.
Now you can create a mapping to this file in the virtual address space of the calling process using the `mmap` function.

C++:
```c++
    char* buffer = (char*)mmap(0,BUFFER_SIZE,PROT_READ,MAP_PRIVATE | MAP_POPULATE,0,0);
```
Go:
```go
    buffer, _ := syscall.Mmap(0, 0, BUFFER_SIZE, syscall.PROT_READ, syscall.MAP_PRIVATE | syscall.MAP_POPULATE)
```
Rust:
```rust
    // ToDo: example
```
Also the Huge Pages feature is available. 