# Benchmarks

mvdz at commit 63a332b (FORMAT.md of 560 lines) against general-purpose compressors,
with the Rust tool; then the Rust, Go and C implementations side by side; then earlier
formats.

- Ratio: compressed size / raw `.mvd` size.
- Speed: MB/s of raw demo, MB = 10^6 bytes.
- Memory: peak resident memory, MiB (`/usr/bin/time -f %M`).

## Setup

| | |
|---|---|
| CPU | Intel Xeon (Skylake), shared virtual machine, 4 vCPUs |
| Memory | 7.6 GB |
| OS | Linux 7.0 |
| Build | Rust 1.100, `cargo build --release`, baseline `x86-64`; Go 1.27.4; C: gcc 15.2 `-O2` |
| Pinning | none |
| Date | 2026-12-23 |

One process per file, files on tmpfs. Every timed block ran alone, after the 1-minute
load average had dropped below 0.5, and 3 times; tables give the median. Peak memory is
the largest of all runs. Not measured: other hardware, 32-bit targets, other compilers.

## Data

44 demos, 170.7 MB raw, 25.5 kB to 35.5 MB (median 1.9 MB): all 8 of sample8, 11 more
of sample40 and 25 demos that are in no list here. The set is the development sample of
this format; it cannot be fetched as a whole. The lists of the published samples are in
[`benchmarks/samples/`](benchmarks/samples); `scripts/fetch_samples.sh <set> <dir>`
downloads a set and checks every SHA-256.

Two more sets, for the cases the format has special rules for: 4 demos that record
player inputs (usercmd blocks, 144.3 MB) and 3 with float coordinates (7.6 MB). These
files are not in the repository or in a sample list.

## Ratio

The 44 demos:

| format | bytes | size / raw | per demo, min to max (median) |
|---|---|---|---|
| **mvdz** | **35,882,920** | **0.210** | 0.081 to 0.318 (0.241) |
| gzip -9 | 100,116,849 | 0.587 | 0.266 to 0.708 (0.598) |
| xz -9 | 74,729,732 | 0.438 | 0.158 to 0.567 (0.474) |
| zstd -19 | 89,548,214 | 0.525 | 0.204 to 0.640 (0.546) |

Per demo, mvdz is 0.40 to 0.95 of the xz -9 size (median 0.51); the worst case is the
smallest demo. The archive's own gzip files and `xz -9e` were not measured here.

Player inputs and float coordinates:

| set | demos | raw | mvdz | xz -9 | gzip -9 |
|---|---|---|---|---|---|
| usercmd blocks | 4 | 144.3 MB | 0.118 | 0.298 | 0.397 |
| float coordinates | 3 | 7.6 MB | 0.416 | 0.615 | 0.720 |

## Speed

Decoding against general-purpose tools (`scripts/bench_cli.sh`, median of 3; batch: 4
processes at once, one thread each):

| decoder | size / raw | 1 process | batch of 4 |
|---|---|---|---|
| mvdz, `-j 1` | 0.210 | 22.9 | 88.9 |
| mvdz, `-j 4` | 0.210 | 40.8 | 85.0 |
| gzip -9 | 0.587 | 80.6 | 320.2 |
| xz -9 | 0.438 | 29.3 | 117.8 |
| zstd -19 | 0.525 | 104.6 | 369.1 |

The Rust tool, compress then decompress, one process per demo (`scripts/bench_tool.sh`):

| | seconds | MB/s |
|---|---|---|
| compress, `-j 1` | 14.24 | 12.0 |
| compress, `-j 4` | 7.86 | 21.7 |
| decompress, `-j 1` | 7.08 | 24.1 |
| decompress, `-j 4` | 3.69 | 46.3 |

Every segment is decoded and compared before it is written, so compression includes a
decode. Small demos gain little from threads: a demo below 256 KiB is one segment.

## Memory

The largest peak of any of the 44 demos (the largest demo, 35.5 MB):

| | MiB |
|---|---|
| compress, `-j 1` | 6.4 |
| compress, `-j 4` | 14.3 |
| decompress, `-j 1` | 5.8 |
| decompress, `-j 4` | 13.4 |

The tool holds one segment of at most 256 KiB and its models per thread, not the demo.
Decoding that demo with the general-purpose tools peaks at 1.8 MiB (gzip -9), 36.4 MiB
(xz -9) and 11.6 MiB (zstd -19).

## Threads

A thread codes one segment at a time; a batch is one segment per thread. With 4
threads compression takes 0.55 of the one-thread time and decompression 0.52, for about
2.3 times the memory (the tables above).

## Implementations

Rust (`mvdz`), Go (`Encoder`, `Reader`, file to file through a small harness that is
not in the repository) and C (`mvdz_bench`, file to file, one thread). The three
encoders write the same bytes: identical files for the 44 demos, 19 more (12
validation demos and the 7 above) and the test vectors.

The 44 demos, one process per demo (`scripts/bench_tool.sh`), seconds and MB/s:

| | Rust | Go | C |
|---|---|---|---|
| compress, 1 thread | 14.24, 12.0 | 20.86, 8.2 | 17.62, 9.7 |
| compress, 4 threads | 7.86, 21.7 | 9.35, 18.3 | - |
| decompress, 1 thread | 7.08, 24.1 | 10.25, 16.7 | 8.33, 20.5 |
| decompress, 4 threads | 3.69, 46.3 | 5.10, 33.5 | - |

Peak memory, MiB:

| | Rust | Go | C |
|---|---|---|---|
| compress, 1 thread | 6.4 | 11.5 | 3.8 |
| compress, 4 threads | 14.3 | 26.5 | - |
| decompress, 1 thread | 5.8 | 11.5 | 3.3 |
| decompress, 4 threads | 13.4 | 25.9 | - |

## Against earlier formats

The 44 demos. rc.4 and master (d17dd1b) were measured earlier on the same machine and
not rebuilt for this document; this format's row is measured as above.

| | rc.4 | master | **this format** |
|---|---|---|---|
| FORMAT.md lines | 2,246 | 1,507 | **560** |
| bytes, 44 demos | 31,817,279 | 31,972,879 | **35,882,920** |
| compress MB/s, `-j 1` / `-j 4` | 8.0 / 10.0 | 10.5 / 15.7 | **12.0 / 21.7** |
| decompress MB/s, `-j 1` / `-j 4` | 25.3 / 39.8 | 32.0 / 48.3 | **24.1 / 46.3** |
| compress peak MiB, `-j 1` / `-j 4` | 227.9 / 237.1 | 15.5 / 22.1 | **6.4 / 14.3** |
| decompress peak MiB, `-j 1` / `-j 4` | 44.6 / 46.3 | 7.2 / 9.4 | **5.8 / 13.4** |

This format is larger: 12.2 % over master and 12.8 % over rc.4. It was accepted for a
simpler format. The specification has 560 lines against 1,507. The three libraries
have 5,532 lines without tests against 11,029 on master, about half, and the C library
now encodes too. One thread decodes about as fast as rc.4 and slower than master.

## Reproducing

```
scripts/fetch_samples.sh sample8 demos/sample8
ls demos/sample8/*.mvd > demos/sample8.list
cargo build --release --manifest-path mvdz_rust/Cargo.toml
make -C mvdz_c mvdz_bench

# ratio and decode speed against gzip, xz and zstd
scripts/bench_cli.sh demos/cli-bench demos/sample8.list

# compress and decompress speed and memory, Rust at 1 and 4 threads, then C
scripts/bench_tool.sh demos/tool demos/sample8.list mvdz_rust/target/release/mvdz -j 1
scripts/bench_tool.sh demos/tool demos/sample8.list mvdz_rust/target/release/mvdz -j 4
scripts/bench_tool.sh demos/tool demos/sample8.list mvdz_c/mvdz_bench

# every check, including the trailer's SHA-256
mvdz_rust/target/release/mvdz verify demos/cli-bench/mvdz/*.mvdz

# round trips of every demo
cargo run --manifest-path mvdz_rust/Cargo.toml --release --example sweep -- demos/sample8/*.mvd
```
