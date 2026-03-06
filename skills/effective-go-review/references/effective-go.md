# Effective Go - Complete Reference

Source: https://go.dev/doc/effective_go

## Formatting

- **Use `gofmt`** for all code formatting - no debates about style
- Tabs for indentation, no line length limit
- Opening braces on same line as control structure (mandatory - semicolon insertion)
- Fewer parentheses than C/Java - control structures don't require them

## Commentary

- Line comments (`//`) are the norm
- Doc comments appear before top-level declarations with no intervening blank line
- Every exported name should have a doc comment
- Package comments: one per package, can be in any file; for multi-file packages use a dedicated `doc.go`

## Names

### Package Names
- Single-word, lowercase, no underscores or mixedCaps
- Package name is base of source directory (`encoding/base64` -> `base64`)
- Avoid stuttering: `bufio.Reader` not `bufio.BufReader`; `ring.New()` not `ring.NewRing()`

### Getters/Setters
- No `Get` prefix: field `owner` -> method `Owner()`, not `GetOwner()`
- Setters use `Set` prefix: `SetOwner()`

### Interface Names
- One-method interfaces: method name + `-er` suffix (`Reader`, `Writer`, `Formatter`, `CloseNotifier`)
- Honor canonical names: `Read`, `Write`, `Close`, `Flush`, `String` - don't reuse unless same signature and meaning
- Use `String()` not `ToString()`

### MixedCaps
- Always `MixedCaps` or `mixedCaps`, never underscores

### Acronyms
- All caps for acronyms: `URL`, `HTTP`, `ID` (not `Url`, `Http`, `Id`)
- When unexported: `urlParser`, `httpClient`

## Control Structures

### If
- Mandatory braces; initialization statement common:
  ```go
  if err := file.Chmod(0664); err != nil {
      return err
  }
  ```
- Omit `else` when if-body ends in `break`, `continue`, `goto`, or `return`
- Happy path flows down the page; errors handled first (guard clauses)

### For
- Three forms: `for init; cond; post {}`, `for cond {}`, `for {}`
- `range` for iteration: `for key, value := range collection {}`
- Blank identifier `_` to discard: `for _, v := range slice {}`
- String ranges iterate by Unicode code points (runes), not bytes

### Switch
- No automatic fall-through (unlike C)
- Cases can be comma-separated: `case ' ', '?', '&':`
- Expression-less switch (`switch {}`) replaces if-else chains
- Type switch: `switch v := val.(type) { case string: ... }`
- Use labeled breaks to exit enclosing loops from within switch

## Functions

### Multiple Return Values
- Return value AND error: `func Write(b []byte) (n int, err error)`
- Eliminates in-band error signaling and pointer-for-return-value patterns

### Named Results
- Named return parameters are initialized to zero, enable bare `return`
- Use for documentation when multiple returns of same type

### Defer
- Schedules call immediately before enclosing function returns
- Arguments evaluated at defer time, executed LIFO
- Place `defer Close()` right after `Open()` for clarity
- Guarantees cleanup regardless of return path

## Data

### new vs make
- `new(T)` allocates zeroed storage, returns `*T`
- `make(T, args)` initializes slices, maps, channels only; returns `T` (not pointer)
- Design types so zero value is useful (e.g., `sync.Mutex`, `bytes.Buffer`)

### Composite Literals
- `&File{fd: fd, name: name}` - field-labeled, any order, missing fields get zero
- `&File{}` equivalent to `new(File)`

### Slices
- Reference to underlying array; length + capacity
- Must reassign after append: `slice = append(slice, elems...)`
- Append slice to slice: `x = append(x, y...)`

### Maps
- Reference type; key must support `==`
- Comma-ok idiom: `val, ok := m[key]`
- `delete(m, key)` safe even if key absent
- Zero value for missing key; use `map[T]bool` for sets

### Arrays
- Values (not references); size is part of type
- Prefer slices over arrays in most cases

## Initialization

### Constants
- Compile-time only; numbers, characters, strings, booleans
- `iota` enumerator for sequential constants

### Variables
- Can use runtime expressions: `var home = os.Getenv("HOME")`

### init()
- Multiple per file allowed; runs after imports and var declarations
- Use for state verification, not complex logic

## Methods

### Pointer vs Value Receivers
- Value receivers: method works on copy; callable on both values and pointers
- Pointer receivers: can modify receiver; callable only on pointers (compiler auto-inserts `&` for addressable values)
- Consistency: if one method has pointer receiver, all should

## Interfaces

### Design
- Implicit satisfaction - no `implements` keyword
- Accept interfaces, return structs
- Keep interfaces small; one-method interfaces are idiomatic
- If a type only exists to implement an interface, export only the interface

### Type Assertions
- `val.(string)` panics if wrong type
- `val, ok := val.(string)` safe form with comma-ok
- Use type switch for multiple type checks

### Embedding
- Interface embedding: `type ReadWriter interface { Reader; Writer }`
- Struct embedding: `type Job struct { Command string; *log.Logger }`
- Embedded methods promoted; receiver is the inner type
- Outer field/method shadows inner at same name

## Concurrency

### Philosophy
- "Do not communicate by sharing memory; share memory by communicating"
- Channels for synchronization and data passing

### Goroutines
- `go func()` - lightweight, multiplexed onto OS threads
- Function literals are closures; captured variables survive

### Channels
- Unbuffered: synchronous send/receive (rendezvous)
- Buffered: `make(chan T, size)` - async up to buffer capacity
- Receiver blocks until data available
- Use as semaphores for rate limiting
- Prefer fixed worker pool reading from channel over unbounded goroutine spawning

### Patterns
- Signal completion: `c <- 1` / `<-c`
- Channels of channels for request-response
- `select` for multiplexing channel operations
- `select` with `default` for non-blocking operations

### Parallelization
- Break work into independent pieces across `runtime.NumCPU()` goroutines
- Concurrency (structure) != Parallelism (simultaneous execution)

## Errors

### Conventions
- `error` is a built-in interface: `Error() string`
- Return error as last return value
- Error strings: lowercase, no punctuation, identify origin with prefix (`"image: unknown format"`)
- Check errors explicitly; never ignore with `_`

### Custom Errors
- Implement `error` interface with additional context:
  ```go
  type PathError struct {
      Op   string
      Path string
      Err  error
  }
  ```
- Use `errors.Is()` and `errors.As()` for error inspection (Go 1.13+)
- Wrap errors with `fmt.Errorf("context: %w", err)`

### Panic and Recover
- `panic` for truly unrecoverable situations only
- Libraries should avoid panicking; return errors instead
- `recover` only works in deferred functions
- Pattern: internal panic/recover for deep call stack unwinding, convert to error at API boundary

## The Blank Identifier

- Discard values: `_, err := os.Stat(path)`
- Import for side effects: `import _ "net/http/pprof"`
- Compile-time interface check: `var _ json.Marshaler = (*MyType)(nil)`
- Silence unused imports during development (temporary only)

## Printing

- `%v` default format; `%+v` with field names; `%#v` Go syntax
- `%T` prints type
- Define `String() string` for custom formatting
- Avoid infinite recursion in `String()`: convert to base type before formatting
