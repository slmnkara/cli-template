# C++ CLI Template

A simple, extensible C++ Command Line Interface (CLI) template. It provides a working prototype with user/admin modes and secure OpenSSL-based password authentication.

## Features
- **User Management**: Dual modes (Standard/Admin) with OpenSSL-hashed secure passwords.
- **Interactive CLI**: Built-in commands (`help`, `clear`, `exit`, `enable`, `disable`, `password`).

## Requirements
- C++17 Compiler (GCC/Clang/MSVC)
- CMake (3.10+)
- OpenSSL Development Library (`libssl-dev`, `openssl`, etc.)

## Build

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

## Usage

Starts in `user` mode by default.
- `help`: Show available commands.
- `enable`: Switch to admin mode (requires password, or skips if none is set).
- `password <new_password>`: Set admin password (admin mode only).
- `disable`: Return to user mode.
- `clear`: Clear screen.
- `quit` / `exit` / `q`: Exit application.

## License
Open-source. Free to use and extend.
