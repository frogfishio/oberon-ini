# Limits

What a user can set, and what it is for, is in the README under "Limits". This page gives the reason for each number that stands in
the code.

A call with a name, such as `GetText`, reads that name to its end each time. That is no matter for names that a program knows. With
names from a file it can be: 2,000 calls with a name of 12,000 characters read 24 million characters. A walk does not do that, it
finds a section once.

## defaults
- Value: 4194304, 100000
- Why: `Defaults` protects a program that reads files from strangers. A file that a person writes has some kilobytes. Without
  `entries` a file of 4 MiB could hold more than 600,000 keys. 100,000 keys take about 70 MB of memory while they are read.
- At the limit: `Parse`, `LoadFile` and the others give `TooLarge`, and `Explain` says which limit it was. `Set` gives it too. The
  calls `...With` take your own numbers.

## one-gibibyte
- Value: 1073741824, 10000000
- Why: a document keeps the places of its names and lines in fields of four bytes, which is half the memory of fields of eight.
  Such a field ends at 4 GiB, and 1 GiB leaves room for what `Set` adds before it looks at the limit. Ten million entries take
  440 MB in this form.
- At the limit: a higher `bytes` or `entries` gives `InvalidRange`.

## layout-of-a-node
- Value: 44, 32, 4, 256
- Why: one section or key has eleven fields of four bytes, the last ones from byte 32 on, and a byte has 256 values. One of the fields is
  a number that is made of all bytes of the name, to search by. It is kept below 2,147,483,647, so it fits and does not overflow while it is
  made. Different names can have the same number, and a stranger can make many of them. Those are compared byte by byte, in a
  balanced tree, so one of 8,192 is found with at most 26 comparisons.
- At the limit: nothing happens.

## blocks-for-copying
- Value: 256, 512
- Why: bytes are gathered in an array and added to a value of type BYTES or STRING a block at a time, because adding them one by
  one copies the whole value each time.
- At the limit: nothing happens. The block is handed over and the next one begins.

## length-of-a-name
- Value: 200
- Why: `Explain` puts names of files, sections and keys into its sentence, and those can come from a stranger. Without this a log
  could get a line of a megabyte.
- At the limit: the name is cut after 200 characters and `...` follows. The Error itself has the whole name.

## ways-to-write-a-value
- Value: 3
- Why: `Set` tries a value without quotes, in double quotes and in single quotes, and takes the first that reads back as the same
  value. The dialect has no other way to write one.
- At the limit: a value that none of them gives back is `Unsupported`, and the document stays as it was.

## fixed-by-the-standard
- Value: 3, 4, 10, 13, 32, 127, 160
- Why: UTF-8 and ASCII fix them: the bytes of a byte order mark and of one character, the line ends, and the control characters
  that a message must not have.
- At the limit: input that is not UTF-8 gives `InvalidUTF8`.
