# get\_next\_line

## Project Overview

`get_next_line` wraps `read(2)` with a persistent buffer to deliver one line per call. It handles partial reads, long lines, and EOF without leaking memory. The bonus adds concurrent reading from multiple file descriptors.

**Key Learning Topics**: low-level I/O, buffered reads, static storage, edge-case parsing, and strict memory ownership.

---

## Features

- Returns one line per call; includes `\n` if it exists
- Works with any `BUFFER_SIZE > 0`
- Handles arbitrarily long lines by accumulating chunks
- EOF-safe: returns `NULL` when no more data
- Robust against files without a final newline
- Bonus: independent state per file descriptor (multiple FDs at once)

---

## Manual

```c
char *get_next_line(int fd);
```

**Parameters**: `fd` is an open file descriptor (file, pipe, stdin, socket).

**Returns**:

- Pointer to a heap-allocated string containing the next line (caller must `free`)
- `NULL` on EOF or error

---

## Build

```bash
# change CFLAGS as required by your subject/Norm
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1024 get_next_line.c get_next_line_utils.c -o gnl_test
```

Set `BUFFER_SIZE` at compile time with `-D BUFFER_SIZE=...`.

---

## Usage

```bash
./gnl_test file.txt
# or
cat file.txt | ./gnl_test
```

---

## 👤 Author

Mohamed El hammouchi //G1iTch//

42 Login: mel-hamm
