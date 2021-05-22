`STDIN` is a file in RAM. That's why you can use `STDIN_FILENO` to get access to the file.
Now you can create a mapping this file in the virtual address space of the calling process using the `mmap` function.
```c++
    // ToDo: example
```
```go
    // ToDo: example
```
Also the Huge Pages feature is available. 