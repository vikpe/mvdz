# mvdz_rust

> MVDZ encoder and decoder in Rust, safe code only

The library is `mvdz`, the CLI is `mvdz_cli` (binary `mvdz`). The format is
[FORMAT.md](../FORMAT.md).

## Example

`hello.mvd` to `hello.mvdz` and back:

```rust
use std::fs::File;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // hello.mvd -> hello.mvdz
    mvdz::Encoder::new().encode(File::open("hello.mvd")?, File::create("hello.mvdz")?)?;

    // hello.mvdz -> hello.mvd
    let mut decoder = mvdz::Decoder::new(File::open("hello.mvdz")?)?;
    std::io::copy(&mut decoder, &mut File::create("hello.mvd")?)?;
    Ok(())
}
```

## API

```rust
// one pass over the input, with a decode check per segment
impl Encoder {
    pub fn new() -> Self
    pub fn max_threads(self, max_threads: u8) -> Self     // 0, the default: one per core
    pub fn encode(&self, input: impl Read, output: impl Write) -> Result<()>
}

// streaming: implements std::io::Read
impl<R: Read> Decoder<R> {
    pub fn new(input: R) -> Result<Self>                  // reads the header
    pub fn max_threads(self, max_threads: u8) -> Self     // 0, the default: one per core
}

// decodes without output; also checks the trailer's SHA-256
pub fn verify(input: impl Read, max_threads: u8) -> Result<()>

// the segment headers and the trailer, without decoding
impl Info {
    pub fn read(input: impl Read + Seek) -> Result<Self>
    pub fn size(&self) -> u64                             // the sum over the segments
    pub fn duration(&self) -> Duration                    // the sum over the segments: claims
    pub fn crc32(&self) -> u32                            // checked by decoding
    pub fn sha256(&self) -> &[u8; 32]                     // a claim: checked by verify only
}

pub enum Error {
    Corrupt(&'static str), Internal(&'static str), Io(io::ErrorKind),
    MemoryLimit(&'static str), NotMvdz, UnsupportedVersion,   // MemoryLimit: out of memory
}
pub type Result<T> = std::result::Result<T, Error>;
```

## Notes

- **Corrupt input**: never panics. `Decoder` yields only bytes whose segment CRC-32 is
  checked, and ends only after the demo CRC-32 is.
- **Downloads**: `WouldBlock` from the input passes through `read`; call it again.
  `Decoder::new` needs the 8-byte header.
- **Memory**: each thread holds one segment of at most 256 KiB and its models.
- **WebAssembly**: builds for `wasm32-unknown-unknown`, single-threaded.
- **Dependencies**: `sha2` and `crc32fast`, pure Rust, MIT/Apache-2.0.

## Command line

```
mvdz compress   [-j threads] [-f] [--rm] files... | in out.mvdz | -o out.mvdz in
mvdz decompress [-j threads] [-f] [--rm] files... | in.mvdz out | -o out in.mvdz
mvdz info       file.mvdz...                 size, duration, CRC-32 and SHA-256 as JSON
mvdz verify     [-j threads] file.mvdz...    decompress checks, plus the SHA-256
```

`verify` exits 1 if any file fails. `decompress` does not check the SHA-256: it is a
claim (FORMAT.md 8). Build with `cargo build --release` or
`cargo install --path mvdz_cli`.

## Tests

```
cargo fmt
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run
cargo test --doc              # nextest skips doctests
```

- **Real demos**: `MVDZ_TEST_DATA=<directory>` adds tests on its `sample/*.mvd`
  (`scripts/fetch_samples.sh sample8 testdata/sample`).
- **Vectors**: `MVDZ_WRITE_VECTORS=1` regenerates them; it needs sample8's `3fe477dc...`
  and stratified's `03fc8ec2...` in `sample/`.
- **Fuzz**: `cargo +nightly fuzz run decode` in `mvdz/`; also `stream_reader`,
  `compress_rt` and `gen_rt`.
- **Speed**: `MVDZ_BENCH_DEMOS=$PWD/demos/sample8 cargo bench --bench codec`.
