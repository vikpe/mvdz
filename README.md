# mvdz

> Lossless compression of QuakeWorld MVD demos

**Release candidate: the format is not frozen. Keep the original `.mvd` files.**

## Features

- **Small**: a fifth of the raw demo, a third of its gzip.
- **Lossless**: the exact original bytes, checked by a CRC-32 per segment.
- **Streaming**: decodes in order as the file arrives, segments in parallel.
- **Self-describing**: size, duration and SHA-256 without decoding.
- **Low memory**: never holds the whole demo.
- **Specified**: [FORMAT.md](FORMAT.md), with test vectors in `vectors/`.
- **Implementations**: [Rust](mvdz_rust/README.md), [Go](mvdz_go/README.md)
  and [C](mvdz_c/README.md), writing identical bytes.

## Usage

```sh
cargo install --path mvdz_rust/mvdz_cli

mvdz compress game.mvd       # writes game.mvdz
mvdz decompress game.mvdz    # writes game.mvd
mvdz info game.mvdz          # size, duration, CRC-32 and SHA-256 as JSON
mvdz verify game.mvdz        # every check, including the SHA-256
```

Static Linux binaries are on the
[releases page](https://github.com/galfthan/mvdz/releases).

## Benchmarks

44 sample demos (170.7 MB), the Rust tool, one process per demo; memory is the
largest decode peak ([BENCHMARKS.md](BENCHMARKS.md)):

| format       | size / raw | decode   | memory |
| ------------ | ---------- | -------- | ------ |
| mvdz, `-j 1` | 0.21       | 23 MB/s  | 6 MiB  |
| mvdz, `-j 4` | 0.21       | 41 MB/s  | 13 MiB |
| gzip -9      | 0.59       | 81 MB/s  | 2 MiB  |
| xz -9        | 0.44       | 29 MB/s  | 36 MiB |
| zstd -19     | 0.52       | 105 MB/s | 12 MiB |

mvdz files are about 2.5 times smaller than `zstd -19` and 2.1 times smaller
than `xz -9`.

## How it works

A general-purpose compressor sees bytes; mvdz parses the demo.

1. Cut the demo into segments of whole frames, at most 256 KiB.
2. Walk each segment command by command, in demo order.
3. Replace positions and angles by their difference from a prediction.
4. Code every byte with one adaptive range coder: under its context, else
   its field, else as eight bits. The models start empty in each segment.
5. Store what does not parse, or does not shrink, as it is.

## Status

The format may change before 1.0, and 1.0 may not read the files of a release
candidate. It has no extension points and a reader refuses any version but its
own, so the goal is that 1.0 does not change.

## Contributing

Issues and pull requests are welcome on
[GitHub](https://github.com/galfthan/mvdz/issues), for the release and the
format alike. Run the checks of the implementation you change (its README; CI
runs them). Format changes go through FORMAT.md first. Pull requests from
automated agents without a human author who reviews and answers for them are
closed. Releases are in [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE). Every dependency is permissive (MIT, Apache-2.0 or
BSD), and MIT code links into GPL programs such as the GPL-2 QuakeWorld engines
and servers.
