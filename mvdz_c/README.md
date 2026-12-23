# mvdz_c

> MVDZ encoder and decoder in C99 for QuakeWorld clients and servers

One thread, no dependencies beyond the C library. Both read their input and write their
output through two callbacks and hold neither. The encoder writes the same files as the
Rust and Go tools. The format is [FORMAT.md](../FORMAT.md).

## Example

`hello.mvdz` to `hello.mvd` (`mvdz_encode` with the same callbacks goes the other way):

```c
#include "mvdz.h"

#include <stdio.h>

static ptrdiff_t read_file(void *context, uint8_t *buffer, size_t len) {
    size_t count = fread(buffer, 1, len, context);
    return ferror(context) ? -1 : (ptrdiff_t)count;
}

static bool write_segment(void *context, const uint8_t *segment, size_t segment_len) {
    return fwrite(segment, 1, segment_len, context) == segment_len;
}

int main(void) {
    FILE *input = fopen("hello.mvdz", "rb");
    FILE *output = fopen("hello.mvd", "wb");
    if (input == NULL || output == NULL) {
        return 1;
    }
    mvdz_error error = mvdz_decode(read_file, input, write_segment, output);
    fclose(input);
    fclose(output);
    if (error.kind != MVDZ_OK) {
        fprintf(stderr, "hello.mvdz: %s\n", error.message);
        remove("hello.mvd"); /* segments written before the error are not a demo */
        return 1;
    }
    return 0;
}
```

Build it with the library: `cc -std=c99 -Imvdz_c hello.c mvdz_c/mvdz.c -o hello`.
`mvdz.c` includes the other `.c` files (unity build) and exports only the names of
`mvdz.h`.

## API

```c
#include "mvdz.h"

/* supplies the input in order: puts up to len bytes in buffer and returns the count,
   0 only at the end, negative on a read error (MVDZ_IO); short counts are read again */
typedef ptrdiff_t (*mvdz_read)(void *context, uint8_t *buffer, size_t len);

/* receives the output in order, a segment at a time; segment is valid during the
   call; returning false stops (MVDZ_STOPPED) */
typedef bool (*mvdz_write)(void *context, const uint8_t *segment, size_t segment_len);

mvdz_error mvdz_decode(mvdz_read read, void *read_context, mvdz_write write,
                       void *write_context);
mvdz_error mvdz_encode(mvdz_read read, void *read_context, mvdz_write write,
                       void *write_context);

typedef struct mvdz_error {
    mvdz_error_kind kind;
    const char *message; /* static; NULL for MVDZ_OK */
} mvdz_error;

typedef enum mvdz_error_kind {
    MVDZ_OK, MVDZ_CORRUPT, MVDZ_INTERNAL, MVDZ_IO, MVDZ_MEMORY_LIMIT, MVDZ_NOT_MVDZ,
    MVDZ_STOPPED, MVDZ_UNSUPPORTED_VERSION
} mvdz_error_kind;
```

## Notes

- **In memory**: `tests/test.c` has a `read` over a buffer and a `write` that appends
  to one (`read_bytes_from`, `collect_segment`).
- **Output**: `write` gets a segment after its CRC-32 is checked. The demo CRC-32 is
  checked last: on an error, discard the segments already written.
- **Errors**: `message` is the rule of FORMAT.md that was broken. `MVDZ_IO` is a bad
  `read` count, `MVDZ_MEMORY_LIMIT` a failed `malloc`.
- **Info**: no function. Size and duration are the sums of `raw_len` and `duration_ms`
  over the segment headers (FORMAT.md 2). The trailer's SHA-256 is not checked.
- **Encoding**: accepts any bytes. Every segment is decoded and compared before it is
  written (`MVDZ_INTERNAL` if not).
- **Threads**: no global state, one thread per call.
- **Memory**: bounded by the segment size on any input. The sample demos need about
  4 MiB from `malloc` and 8 KiB of stack.

## Build and test

```
make mvdz.o               # the library: one compiler call
make test                 # unit tests + ../vectors, warnings as errors
make test SANITIZE=1      # ASan + UBSan
make fuzz                 # clang, libFuzzer: decode, then encode; corpora from ../vectors
MVDZ_TEST_DATA=$PWD/../testdata \
MVDZ_REFERENCE_CLI=$PWD/../mvdz_rust/target/release/mvdz make test-demos
make mvdz_bench           # for scripts/bench_cli.sh: MVDZ=mvdz_c/mvdz_bench
make format-check         # clang-format
```

`make test` also encodes each valid vector's demo and compares the file.
`make test-demos` compares the Rust and C files of each `sample/*.mvd` and decodes
them. `scripts/bench_cli.sh` compresses only the files missing from WORKDIR: fill it
with the Rust tool first.

Without make (MSVC): `cl /W3 tests\test.c /Fe:test.exe`, then `test.exe ..\vectors`.

## Layout

One `.c` per module, the names of `mvdz_rust/mvdz/src/` and `mvdz_go/`,
in dependency order: `error fields math format crc32 sha256 range walker segment protocol
decode encode`. The walk and the range coder run in both directions. `tests/test.c`
includes `mvdz.c` to reach the statics.
