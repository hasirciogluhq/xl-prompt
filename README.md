# xl-prompt

Questions in the terminal for [xlang](https://github.com/hasirciogluhq/xlang): text, passwords, yes or no, and lists.

[![ci](https://github.com/hasirciogluhq/xl-prompt/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-prompt/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-prompt
xl pkg install
```

## Usage

```xlang
from "std" import Option, println
from "github.com/hasirciogluhq/xl-prompt" import confirm, input, select

fn ask() -> Option<bool> {
    local name = input("Project name", "my-app")?
    local languages = ["xlang", "C", "Rust"]
    local language = select("Language", languages[..])?
    local sure = confirm("Create it?", true)?
    println("{} in {}", &name, languages[language])
    return Option.Some(sure)
}

@entry fn main() -> i32 {
    return ask().unwrapOr(false) ? 0 : 1
}
```

```
✔ Project name my-app
? Language (arrows to move, enter to select)
  xlang
❯ C
  Rust
```

| Question | Answer |
|---|---|
| `input(message)`, `input(message, fallback)` | `Option<String>`; the fallback is the answer when nothing is typed |
| `input(message, fallback, check)` | asks again until the check is happy |
| `password(message)`, `password(message, check)` | `Option<String>`; stars stand for what is typed |
| `confirm(message, fallback)` | `Option<bool>` |
| `select(message, choices)` | `Option<usize>`, the index of the choice |
| `multiSelect(message, choices)` | `Option<Vec<usize>>`, the indexes in order |

`choices` is a slice of `str`; `selectFrom` and `multiSelectFrom` take a `*Vec<String>` made at run time.

Every answer is `None` when the user gives up with Ctrl-C, Ctrl-D or Esc. The terminal is back to normal by then, so the program can
clean up and end as it likes.

A check gets the answer and returns what is wrong with it:

```xlang
fn longEnough(text: *String) -> Option<String> {
    if text.length() >= 8 { return Option.None }
    return Option.Some(String("at least 8 characters"))
}
```

### Keys

| | |
|---|---|
| Text | arrows, Home, End, Backspace, Delete, Ctrl-U and Ctrl-K (to the start and the end), Ctrl-W (a word) |
| Lists | arrows, `j` and `k`, Tab, Home, End, Enter; in `multiSelect` Space for one and `a` for all |

### Without a terminal

When the input is a file or a pipe, answers are read as lines, so scripts and tests can give them. A list is answered with numbers
from 1:

```bash
printf 'my-app\n2\ny\n' | ./setup
```

`interactive()` says whether questions are answered key by key. They are shown on standard error when standard output is not a
terminal. Colors come from [xl-color](https://github.com/hasirciogluhq/xl-color) and follow `NO_COLOR`.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # every kind of question
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
