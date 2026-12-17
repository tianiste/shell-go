# shell-go

A small POSIX-style shell written in Go: a REPL with builtins, external commands, pipelines, I/O redirection, persistent history and tab completion.

Built while working through the CodeCrafters "Build your own Shell" challenge.

## What's interesting

- **Pipelines that mix builtins and external commands.** Stages are connected with `os.Pipe()`. External commands start concurrently and are waited on at the end; a builtin inside a pipeline has its stdin/stdout swapped to the pipe ends.
- **Hand-written tokenizer** for single quotes, double quotes and backslash escapes, with an error on unclosed quotes.
- **Redirection:** `>`, `1>`, `2>`, `>>`, `1>>`, `2>>`.
- **Tab completion** (via `chzyer/readline`) for builtins, executables on `PATH`, and file and directory names. Ambiguous matches complete to the longest common prefix; a second Tab lists the options.
- **History:** `history`, `history <n>`, `history -r <file>`, `history -w <file>`, `history -a <file>`. If `HISTFILE` is set, history is loaded from it on start and new entries are saved to it.

## Builtins

`echo`, `type`, `pwd`, `cd` (including `cd ~`), `history`, `help`, `man`, `exit`

## Run

Requires Go 1.25+. Intended for Linux and macOS.

```sh
go run ./app
```

Or build a binary:

```sh
go build -o shell ./app
./shell
```

## Example

```text
$ echo 'hello   world' "say \"hi\""
hello   world say "hi"
$ type cd
cd is a shell builtin
$ ls | grep go
go.mod
go.sum
$ echo saved > out.txt
$ history 2
    4  echo saved > out.txt
    5  history 2
```

## Layout

| File | Purpose |
| --- | --- |
| `app/main.go` | REPL loop and command dispatch |
| `app/parser.go` | Tokenizer (quotes, escapes) |
| `app/builtins.go` | Builtin commands and history |
| `app/pipeline.go` | Pipeline execution |
| `app/redirect.go` | Output redirection |
| `app/external.go` | Running programs from `PATH` |
| `app/completion.go` | Tab completion |
| `app/manual.go` | Text for `help` and `man` |
