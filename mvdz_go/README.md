# mvdz_go

> MVDZ encoder and decoder in Go, standard library only

The encoder writes the same bytes as the Rust one. The format is
[FORMAT.md](../FORMAT.md).

## Example

`hello.mvd` to `hello.mvdz` and back:

```go
package main

import (
	"io"
	"log"
	"os"

	mvdz "github.com/vikpe/mvdz/mvdz_go"
)

func main() {
	// hello.mvd -> hello.mvdz
	demo, err := os.Open("hello.mvd")
	check(err)
	file, err := os.Create("hello.mvdz")
	check(err)
	check(mvdz.Encoder{}.Encode(file, demo))
	check(file.Close())

	// hello.mvdz -> hello.mvd
	file, err = os.Open("hello.mvdz")
	check(err)
	reader, err := mvdz.NewReader(file)
	check(err)
	output, err := os.Create("hello.mvd")
	check(err)
	_, err = io.Copy(output, reader)
	check(err)
	check(output.Close())
}

func check(err error) {
	if err != nil {
		log.Fatal(err)
	}
}
```

## API

```go
import mvdz "github.com/vikpe/mvdz/mvdz_go"

// one pass over any bytes, with a decode check per segment
type Encoder struct{}
func (encoder Encoder) Encode(output io.Writer, input io.Reader) error

// streaming: implements io.Reader
type Reader struct{ /* unexported fields */ }
func NewReader(input io.Reader) (*Reader, error) // reads the header
func (reader *Reader) Read(buffer []byte) (int, error)

// the segment headers and the trailer, without decoding
func ReadInfo(input io.ReadSeeker) (Info, error)
type Info struct {
    Size       uint64            // the sum of the segments' raw lengths
    DurationMs uint64            // the sum of the segments' durations: claims, not checked
    CRC32      uint32            // checked by decoding
    SHA256     [sha256.Size]byte // a claim: not checked by decoding
}

var (
    ErrNotMVDZ, ErrUnsupportedVersion, ErrCorrupt error // decoding
    ErrInternal                                   error // encoding
)
```

## Notes

- **Corrupt input**: `Reader` delivers a segment only after its CRC-32 is checked, and
  `io.EOF` only after the demo CRC-32 is. Match errors with `errors.Is`.
- **Memory**: `GOMAXPROCS` threads, each holding one segment of at most 256 KiB and its
  models.

## Tests

```
gofmt -l .
go vet ./...
go test ./...
```

- **Real demos**: `MVDZ_TEST_DATA=<directory>` adds round trips of its `sample/*.mvd`.
- **Same bytes**: `MVDZ_REFERENCE_CLI=<the Rust mvdz>` compares the files of every
  vector demo, damaged variants of them and every sample demo;
  `MVDZ_C_BENCH=<mvdz_c/mvdz_bench>` adds the C encoder.
