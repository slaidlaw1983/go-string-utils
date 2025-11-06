# Go String Utils

A collection of string utility functions for Go.

## Functions

### ReverseString

`ReverseString` takes a string and returns its reverse. It properly handles UTF-8 encoded strings, including multi-byte characters.

```go
func ReverseString(s string) string
```

Example:
```go
result := utils.ReverseString("Hello, 世界")
// Returns: "界世 ,olleH"
```

### ReplaceSpacesWithUnderscores

`ReplaceSpacesWithUnderscores` converts spaces in a string to underscores, useful for creating valid identifiers.

```go
func ReplaceSpacesWithUnderscores(s string) string
```

Example:
```go
result := utils.ReplaceSpacesWithUnderscores("hello world")
// Returns: "hello_world"
```

## Installation

```bash
go get github.com/stevenlaidlaw/go-string-utils
```

## Usage

```go
import "github.com/stevenlaidlaw/go-string-utils/utils"

func main() {
    reversed := utils.ReverseString("Hello, World!")
    underscored := utils.ReplaceSpacesWithUnderscores("Hello World")
}
```

## Testing

Run the tests using:

```bash
go test ./...
```

## License

MIT License