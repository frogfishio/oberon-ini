# @oberon/ini

Reads INI files into one plain value, and changes them without touching anything else. Settings are read by section and key.
There is nothing to close and no storage to provide.

```oberon
(* Read settings with defaults, list everything, and change a file without
   touching the rest of it. *)
MODULE Main;
IMPORT INI, Console := IO.Console, Text;

CONST Service = """
  ; Settings of the demo.
  name = demo

  [server]
  host = localhost
  port = 9000
  secure = yes
  # Percent signs, quotes and # stay as they are.
  greeting = "100% #1"

  [limits]
  timeout = 2.5
  """;

PROCEDURE Say(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = 0) END Say;

PROCEDURE List(doc: INI.Document);
VAR w: INI.Walker;
BEGIN
  INI.Walk(doc, w);
  WHILE INI.Next(w) DO Say("line " + Text.FromInt(w.line) + ": [" + w.section + "] " + w.key + " is " + w.value) END
END List;

PROCEDURE main(): INTEGER;
VAR doc: INI.Document; err: INI.Error; options: INI.Options; name: STRING; port, retries: INTEGER; timeout: REAL; secure: BOOLEAN;
BEGIN
  IF INI.Parse(Service, doc, err) # INI.Ok THEN Say(INI.Explain(err)) END;

  ASSERT(INI.GetText(doc, "", "name", name) = INI.Ok);          (* before the first section *)
  ASSERT(INI.GetInt(doc, "server", "port", port) = INI.Ok);
  ASSERT(INI.GetBool(doc, "server", "secure", secure) = INI.Ok);
  ASSERT(INI.GetReal(doc, "limits", "timeout", timeout) = INI.Ok);
  ASSERT((name = "demo") & (port = 9000) & secure & (timeout = 2.5));
  retries := 5;                                                 (* the default *)
  ASSERT(INI.GetInt(doc, "server", "retries", retries) = INI.Missing);
  ASSERT(retries = 5);
  ASSERT(INI.GetInt(doc, "server", "host", port) = INI.WrongType);
  List(doc);

  (* Comments, blank lines and order stay. *)
  ASSERT(INI.Set(doc, "server", "port", "8080") = INI.Ok);
  ASSERT(INI.Set(doc, "log", "level", "debug") = INI.Ok);       (* a new section *)
  ASSERT(INI.Remove(doc, "server", "secure") = INI.Ok);
  Say(INI.Format(doc));

  (* A mistake is one sentence, and doc stays as it was. *)
  ASSERT(INI.Parse("[server]\nport = 9000\nport = 9001\n", doc, err) = INI.Duplicate);
  ASSERT(INI.Explain(err) = "line 3, column 1: the key port in [server] is already defined on line 2");

  (* A file for a program with other habits. *)
  INI.Defaults(options); options.colon := TRUE; options.inlineComments := TRUE;
  ASSERT(INI.ParseWith("[server]\nport: 9001 ; for tests\n", options, doc, err) = INI.Ok);
  ASSERT((INI.GetInt(doc, "server", "port", port) = INI.Ok) & (port = 9001))
RETURN 0
END main;
END Main.
```

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/ini 1.0.1
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## The dialect

INI has no standard. Without options, this is all there is:

| Line | Rule |
|---|---|
| `[section]` | The name is what is between `[` and the first `]`, without the blanks at its ends. Nothing may follow. A repeated section is an error |
| `key = value` | Split at the first `=`. A repeated key in a section is an error. The value may be empty, the key may not |
| `; note`, `# note` | A comment, only when `;` or `#` is the first character of the line that is not a blank |
| An empty line | Ignored, like one of blanks only |
| Anything else | An error |

- Blanks are spaces and tabs. They are removed around names and values, and at the start of a line.
- **Values are literal.** Quotes, `;`, `#`, `=`, `%` and `\` stay. There are no escapes, no interpolation, no includes and no
  continued lines.
- Names are compared exactly. `Port` and `port` are two keys.
- Keys before the first header are in the section `""`.
- The text is UTF-8. Lines end in LF or CR LF, and the last one may have no end. A zero byte, or a carriage return without
  a line feed, is an error. A byte order mark at the start is skipped.

## Parsing

```oberon
PROCEDURE Parse*(text: STRING; VAR doc: Document; VAR err: Error): INTEGER;
PROCEDURE ParseBytes*(data: BYTES; VAR doc: Document; VAR err: Error): INTEGER;
PROCEDURE LoadFile*(path: STRING; VAR doc: Document; VAR err: Error): INTEGER;
```

Each gives `Ok` or the status of the first error. `doc` changes only on `Ok`, so a reload into the same variable is safe.
`err` is always set anew. A `Document` is a plain value: assign it, keep it, forget it. A new one is an empty file.

## Reading

```oberon
PROCEDURE GetText*(doc: Document; section, key: STRING; VAR value: STRING): INTEGER;
PROCEDURE GetInt*(doc: Document; section, key: STRING; VAR value: INTEGER): INTEGER;
PROCEDURE GetReal*(doc: Document; section, key: STRING; VAR value: REAL): INTEGER;
PROCEDURE GetBool*(doc: Document; section, key: STRING; VAR value: BOOLEAN): INTEGER;
PROCEDURE Line*(doc: Document; section, key: STRING): INTEGER;
```

| Status | Meaning |
|---|---|
| `Ok` | `value` is set |
| `Missing` | There is no such section or key |
| `WrongType` | The key is there, but its value is not written as that type |

Only `Ok` changes the result, so put a default in it first. Check for `WrongType` as well: it means the file has the setting,
and has it wrong. `Line` then says where: `INI.Line(doc, "server", "port")`. With an empty key it is the line of the
`[section]`. It is 0 when there is none.

**The section comes first, then the key.** Both are of type `STRING`, so the compiler cannot tell if they are the wrong way round.
The result is then `Missing`, and your default stays.

| Call | Takes |
|---|---|
| `GetInt` | Decimal digits, with or without a sign, that fit in 64 bits |
| `GetReal` | `42`, `-2.5`, `1e6`. Digits are needed on both sides of a point. Not `inf`, `nan` or a number too large for a `REAL` |
| `GetBool` | `true`, `yes`, `on`, `1` and `false`, `no`, `off`, `0`, in capitals or not. Nothing else |

## Walking

```oberon
PROCEDURE Walk*(doc: Document; VAR w: Walker);
PROCEDURE WalkSection*(doc: Document; section: STRING; VAR w: Walker);
PROCEDURE WalkKey*(doc: Document; section, key: STRING; VAR w: Walker);
PROCEDURE Next*(VAR w: Walker): BOOLEAN;
PROCEDURE NextSection*(doc: Document; VAR index: INTEGER; VAR section: STRING): BOOLEAN;
```

`Walk` goes through all settings, `WalkSection` through those of one section:

```oberon
INI.Walk(doc, w);
WHILE INI.Next(w) DO Say(w.section + " " + w.key + " = " + w.value) END
```

`w.section`, `w.key`, `w.value` and `w.line` are those of the setting that `Next` came to. They come section by section, in the order
of the file, and the section `""` first. `Next` gives `FALSE` when there are no more. A walk stays with the document as it was at the
start, so `Set` and `Remove` in the loop do not disturb it.

`NextSection` gives the names of the sections alone, also of those without a key. Start with `index` 0.

A key has one value, unless the option `lastWins` allows it to be repeated. Then a walk gives each of its lines, across merged
sections too, one after the other. The last one counts, and `w.replaced` is `TRUE` for those before it. `WalkKey` gives the lines of
one key.

## Changing a file

```oberon
PROCEDURE Set*(VAR doc: Document; section, key, value: STRING): INTEGER;
PROCEDURE Remove*(VAR doc: Document; section, key: STRING): INTEGER;
PROCEDURE Format*(doc: Document): STRING;
```

`Format` is the file as it is now. **Every byte that is not part of the change is as it was read**: comments, blank lines,
order, spacing, line ends and a byte order mark. To save it, let `IO.Files` replace the file in one step:

```oberon
IF INI.Set(doc, "server", "port", "8080") = INI.Ok THEN
  status := Files.WriteText("service.ini", INI.Format(doc), report)
END
```

- `Set` puts a new value in the line of the key. Setting the value that is there changes nothing.
- A new key gets a line after the last key of its section. A new section goes to the end of the file, after an empty line.
  A first key before all sections goes to the very start.
- New lines end as the first line of the file does. They are written `key = value`, or `key=value` if the first key of the
  file is, even if a later line replaces that one. If the last line has no end and lines are added after it, the new last line has none.
- `Remove` takes the line away, or gives `Missing`. The `[section]` and all comments stay.
- **`Unsupported` means the file would not give the name or value back the same**, so nothing can put a second line in. Such
  a value has a line end, a zero byte or blanks at its ends. Such a name is also one that is empty, holds `=` (a key) or `]`
  (a section), or starts as a comment or a header. `Remove` gives it in one case: the next line would start the file, and
  starts with U+FEFF.
- `TooLarge` means over a limit. On every failure `doc` stays as it was.

`Set` and `Remove` read the whole file again. That is fine for a few changes, and slow for thousands in a large file.

## Files of other programs

```oberon
PROCEDURE Defaults*(VAR options: Options);
PROCEDURE ParseWith*(text: STRING; options: Options; VAR doc: Document; VAR err: Error): INTEGER;
PROCEDURE ParseBytesWith*(data: BYTES; options: Options; VAR doc: Document; VAR err: Error): INTEGER;
PROCEDURE LoadFileWith*(path: STRING; options: Options; VAR doc: Document; VAR err: Error): INTEGER;
```

Call `Defaults` first, then change a field. The options stay with the document, so `Set` writes what they can read. All of
these are off by default:

| Field | Effect | Needed for, as an example |
|---|---|---|
| `ignoreKeyCase` | `Port` and `PORT` are one key. Only for A to Z, and not for sections | `setup.cfg`, `pip.conf` |
| `mergeSections` | A repeated section goes on with the first one | systemd units |
| `lastWins` | A repeated key replaces the value before it. A walk still gives the earlier values | `my.cnf`, `php.ini`, systemd units, `pacman.conf` |
| `colon` | `:` separates too. The first `=` or `:` counts | `setup.cfg` |
| `inlineComments` | A blank and then `;` or `#` starts a comment, in any line | `supervisord.conf` |
| `unquote` | `"value"` and `'value'` lose their quotes | `php.ini`, `my.cnf` |
| `bareKeys` | A line without a separator is a key with an empty value | `my.cnf`, `pacman.conf` |

The programs are examples to help you choose. None of them was run here.

- With `lastWins` the key keeps its first place in a walk, and has the spelling and `Line` of its last. `Set` changes the last
  one. `Remove` takes all of them away.
- With `unquote` the quotes come off only when the value has one of the same kind at each end and none between. There are no
  escapes. `Set` keeps the quotes of a line, and adds them where a value needs them, such as one with blanks at its ends.
- With both `unquote` and `inlineComments`, `;` and `#` inside the quotes are part of the value. A comment after the quotes
  still needs a blank before it.

## Errors

`INI.Explain(err)` is one sentence:

```text
service.ini, line 3, column 1: the key port in [server] is already defined on line 2
line 7, column 1: expected key = value, a [section] or a comment
```

**An error never repeats a value from the file, since it could be a secret.** It names a section and a key only when they are
defined twice, up to 200 characters of each. So a secret that somebody has put into the name of a key can appear in a message.
Characters that could break a line of a log become `?`.

`Error` has `code`, `name` (the file), `line`, `column`, `offset` (in bytes of UTF-8 from 0, or -1), and for `Duplicate`
also `section`, `key`, `firstLine` and `firstColumn`. Lines and columns count from 1, columns in characters.
`INI.Describe(status)` says what a status means.

| Status | Meaning |
|---|---|
| `Syntax` | A line that the dialect does not have |
| `Duplicate` | A section or a key is defined twice |
| `InvalidUTF8` | The input is not UTF-8 |
| `TooLarge` | Over a limit |
| `InvalidRange` | The limits themselves are out of range |
| `FileMissing`, `CannotRead` | There is no such file, or it cannot be read |
| `NoSpace` | Out of memory. Memory that runs out for text stops the program instead |

## Limits

They are fields of `Options` too:

| Field | Default | Highest | Counts |
|---|---|---|---|
| `bytes` | 4 MiB | 1 GiB | The input |
| `entries` | 100,000 | 10,000,000 | Sections and lines with a key, and the section `""` if it has keys |

A limit of 0 allows none. The time to read a file, and to walk through it, grows with its size, whatever it holds. On an Apple M1
100,000 short keys took about half a second to read and 0.2 seconds to walk through, and the slowest file found within the default
limits about 3 seconds. Lower the limits for input from strangers. A call with a name, such as `GetText`, reads the whole name each
time, so use a walk for names that come from a file. [LIMITS.md](LIMITS.md) has the reasons for the numbers.

## Not supported

Removing a section: which comments belong to it is a guess, and a wrong one deletes somebody's notes. Renaming a section, values over several lines, escapes, nested sections, and the files
of `git config`, which are another language.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-ini.git
cd oberon-ini
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Checking

It was compared with Python 3.14's `configparser` on 200,000 seeded files, about a third of them invalid, with every
option alone and in random combinations. Both refused the same files at the same line, and gave the same names, values and
order. `Set` and `Remove` gave byte for byte what a line-by-line model in Python gave. `configparser` was set up for this dialect:
no interpolation, strict, `=` only, whole-line comments only, `empty_lines_in_values` off. These differences are on purpose:

| Input | `configparser` | This library |
|---|---|---|
| An indented line after a key | More of the value above | A line of its own |
| White space other than spaces and tabs | Trimmed | Part of the name or value |
| `[ a ]` | The name has blanks | The name is `a` |
| `[a]b]`, `[a] b` | The name is `a]b`; the ` b` is dropped | An error |
| `[a = 1`, `[] = 1` | A key | An error |
| A zero byte, a lone carriage return | Accepted | An error |
| A byte order mark | Part of the first line | Skipped |
| A key without letter case | For all letters | For A to Z |
| Repeated sections and keys | One switch, `strict`. Only the last value is kept | Two switches. A walk gives all values |
| Quotes around a value | Always kept | Removed with `unquote` |

`tests/oracle` compares the library with two others:

- 420 files and 420 changes with the answers of `configparser` from Python 3.14, and of the line-by-line model for the changes. The
  answers are stored in `tests/oracle/src/Cases.ob`.
- `tests/oracle/src/Reference.ob`, a second reader and a model of `Set` and `Remove`. It is short and slow, was written in Oberon
  from this README, and shares no code with the library. It gives all the stored answers too. Each run compares it with the library
  on 2000 files made from a seed. The program takes another seed and count, `main 7 20000`. Seeds 1 to 4 with
  20,000 files each gave no difference either.

The tests were run on macOS arm64 and Linux x86-64 with Oberon 1.2.0, and on Linux with 1.3.0.

MIT licensed. Depends only on `@oberon/stdlib` 1.0.0 or any later 1.x.
