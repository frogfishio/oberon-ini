# INI · phase 7

Reserved package. Define a small documented dialect with predictable duplicate handling. Keep it independent of TOML and application configuration. There is no implied system search path, environment expansion or file inclusion.

## Dialect and client

- [ ] Accept UTF-8 lines terminated by LF or CRLF and a final unterminated line. Ignore blank lines and full-line comments beginning with `;` or `#` after horizontal space. Split assignments on the first equals. Trim surrounding ASCII space and tab, then preserve everything else in the value, including quotes, equals, percent signs and inline comment characters. Reject NUL, malformed UTF-8, a lone CR and missing equals.
- [ ] Start in the empty global section. Section names inside brackets and keys are nonempty after trimming. Require a closing bracket and no trailing content except horizontal whitespace. Compare names by exact UTF-8 bytes. Reject duplicate section declarations and duplicate keys within a section by default. Keys may repeat across different sections. Record both declaration lines.

```oberon
PROCEDURE Load*(VAR doc: Document; VAR pool: Arena.Handle;
                src: ARRAY OF BYTE; part: Bytes.Range;
                limits: Limits; VAR report: Report): INTEGER;
PROCEDURE Lookup*(doc: Document; pool: Arena.Handle; section, key: STRING;
                  VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
```

```oberon
I.Defaults(limits);
status := I.Load(doc, pool, input, live, limits, report);
IF status = I.Ok THEN
  status := I.Lookup(doc, pool, "server", "port", digits, n)
END
```

## Ownership and recovery

- [ ] Defaults of 64 KiB input, 2,048 line bytes, 32 sections and 128 assignments. Use IO.Lines and Text.UTF8.Validate. Build a fixed entry index with checked Arena.Block references. Require a dedicated empty arena and a fresh candidate document. Keep normalized section names once and retain keys and values before scratch reuse. Reset only the candidate arena on a failed load. Stage a separate arena for reload to preserve the active configuration.
- [ ] Report one-based physical line and byte column, absolute zero-based input position, duplicate origin and named cause. Distinguish Missing, Expired, NoSpace and empty success on lookup. Preserve output on failure. Allow retry after a short destination. Provide a byte-range key path for clients avoiding managed string conversions before managed STRING convenience, with exact case comparison and no hidden normalization.

## Gates

Run both builds with `a=1` in the global section, `[server]`, `a=` and `url=x=y#z`. Verify empty success, literal inline comment, distinct section keys and failed lookup preservation. Add a duplicate after scratch overwrite and check both line numbers. Exercise malformed brackets, invalid UTF-8, stale blocks after reset and an exhausted arena. Defer multiline values, quoting rules, overlays, case-insensitive policies and typed schema conversion.

## 076 · ini · legacy settings importer

Round-trip a legacy configuration with documented duplicate policy.

Export the loaded document through a caller-owned byte buffer using a proposed Write operation. Reparse [server] with url=x=y#z and an empty value and compare logical fields. Refuse duplicate keys before replacing the live document. Retry short output without a partial key. Catch splitting on every equals sign. Exclude comment and whitespace preservation.

**Oberon Patterns.** Assess preflight and commit with this consumer. Use caller-selected limits for growth and separate portable fixture checks from provider and platform checks.
