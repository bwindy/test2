# CLAUDE.md

This file provides guidance to AI assistants working with this repository.

## Project Overview

This is a C/Python learning and experimentation project focused on:

- **Network programming**: Multi-threaded TCP socket server/client implementations
- **Database integration**: Oracle Pro*C embedded SQL for customer data management
- **Audio processing**: PCM to WAV file conversion utilities
- **Systems programming**: Byte-order manipulation, file I/O, pthreads
- **Python/C interop**: ctypes-based wrappers around native C libraries

The repository reflects iterative development with multiple versioned subdirectories under `test/proc/`.

## Repository Structure

```
test2/
└── test/
    ├── server.c                    # TCP server implementation
    ├── client.c                    # TCP client (minimal)
    ├── test.c                      # Basic C test/scratchpad
    ├── split_test.c                # Native library with test() entry point
    ├── split_test.so               # Compiled shared library
    ├── getopt_test.c               # Command-line argument parsing demo
    ├── test.py                     # Python ctypes wrapper (cdll)
    ├── test3.py                    # Python ctypes wrapper (CDLL)
    ├── makefile_Server             # Builds server executable
    ├── makefile_Client             # Builds client executable
    ├── proc/                       # Versioned network+database experiments
    │   ├── ver1/                   # Basic TCP chat server/client
    │   ├── ver2/                   # Iterative improvements
    │   ├── ver3/                   # Multi-threaded server
    │   ├── ver4/                   # Enhanced with process insertion
    │   ├── ver4-1/                 # Variant of ver4
    │   ├── ver5/                   # Oracle Pro*C integration begins
    │   ├── ver6/                   # Extended database features
    │   └── ver7/                   # Full customer data + protocol handling
    │       └── makefile            # Pro*C-aware makefile
    ├── pcm-to-wav/                 # PCM → WAV conversion utilities
    │   ├── wave.h                  # WAV header structure definition
    │   ├── wave.c                  # WAV file creation logic
    │   ├── pcm_to_wav.c            # Main conversion utility
    │   └── split_test.c            # Audio splitting/processing
    ├── big-endian-to-little-endian/ # Byte-order conversion utilities
    │   ├── change.c                # Big-endian PCM → little-endian
    │   └── test.c                  # Byte-order test
    └── sample/                     # Sample PCM and WAV audio files
```

## Build System

The project uses **GCC** and **GNU Make**. There is no unified top-level Makefile; each component has its own.

### Common Makefile Targets

| Target | Description |
|--------|-------------|
| `make all` | Build the target executable |
| `make clean` | Remove object files |
| `make full` | Clean then rebuild (`clean` + `all`) |

### Building Server

```sh
cd test/
make -f makefile_Server
```

### Building Client

```sh
cd test/
make -f makefile_Client
```

### Building Pro*C Version (ver7)

Requires Oracle Pro*C compiler (`proc`) in PATH:

```sh
cd test/proc/ver7/
make
```

### Compiler Flags

- `-I.` — include current directory for headers
- `-g3` — full debug information
- `-O` — basic optimization
- `-lnsl -lpthread -lrt` — network, POSIX threads, realtime libraries

## Language and Technology Stack

| Component | Language/Tool |
|-----------|--------------|
| Core implementation | C (C89/C99 style) |
| Build | GNU Make + GCC |
| Database | Oracle Pro*C (embedded SQL) |
| Audio | Custom PCM/WAV handling (no external libs) |
| Python wrappers | Python 3 with `ctypes` |
| Threading | POSIX pthreads |
| Networking | POSIX sockets (AF_INET, SOCK_STREAM) |

## Key Data Structures

### Protocol Header (`community.h`)

```c
typedef struct {
    int seq_num;   /* Sequence number */
    int msg_len;   /* Message payload length */
    int msg_type;  /* 1 = normal, 2 = async */
} COMMUNITY_T;
```

### WAV File Header (`wave.h`)

Standard 44-byte RIFF/WAV header. Audio parameters:
- Format: PCM (uncompressed)
- Channels: Mono (1)
- Sample rate: 16000 Hz
- Bit depth: 16-bit

## Python/C Interop

The Python scripts load `split_test.so` via `ctypes` and call its `test()` function:

```python
from ctypes import cdll
lib = cdll.LoadLibrary('./split_test.so')
lib.test("-pcm=../data/wakeup.pcm  -model=../model/wakeup_ja.fuet  -record".encode("UTF-8"))
```

String arguments must be byte-encoded (`str.encode("UTF-8")`) before passing to C functions.

## Development Conventions

### Coding Style

- C code follows a straightforward procedural style with no enforced formatter
- No external linting tools are configured
- Header guards use `#ifndef / #define / #endif`
- Error handling is done inline with `perror()` and `exit()`

### Versioning Approach

New iterations are placed in numbered subdirectories (`ver1`, `ver2`, ...) rather than using feature branches. Each version directory is self-contained with its own source files.

### Networking Pattern

The server implementations use:
1. `socket()` → `bind()` → `listen()` — setup
2. `accept()` in a loop — connection handling
3. `pthread_create()` — spawn a thread per client
4. `recv()` / `send()` with the `COMMUNITY_T` header prefix — protocol framing

## Dependencies and Environment

### Required for C compilation

- GCC
- POSIX-compatible OS (Linux)
- `libpthread`, `libnsl`, `librt` (standard on Linux)

### Required for Oracle Pro*C versions (ver5–ver7)

- Oracle client libraries
- `proc` compiler (Oracle Pro*C precompiler)
- `ORACLE_HOME` environment variable set

### Required for Python scripts

- Python 3
- Compiled `split_test.so` in the same directory
- Data files at `../data/wakeup.pcm` and model at `../model/wakeup_ja.fuet`

## Testing

There is no formal automated test suite. Testing is done by:

1. Running the server and connecting with the client manually
2. Executing `test.py` or `test3.py` against the compiled `.so` library
3. Running standalone test programs (`test.c`, `getopt_test.c`) directly

## No CI/CD

This repository has no CI/CD pipelines (no `.github/workflows/`, no `.gitlab-ci.yml`, etc.).

## Git Workflow

- The `master` branch holds the original code (2 commits)
- Feature and AI-assisted work branches follow the pattern `claude/<description>`
- Commit messages are short and in English

## Notes for AI Assistants

- All meaningful source code lives under `test/` — the root only contains `test/` and `.git/`
- The `proc/` subdirectory versions are **independent copies**, not a progression via imports
- There are compiled binaries and `.so` files checked in; do not delete them without understanding their purpose
- No environment variable files exist; hard-coded paths in Python scripts reference `../data/` and `../model/` directories that are not in this repository
- When modifying audio processing code, the WAV header must remain exactly 44 bytes and match the PCM parameters (mono, 16-bit, 16000 Hz)
