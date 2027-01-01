# Contributing to parser-1kb

Keep the change scoped to this exercise. Read [format.md](format.md) and [the implementation](src/parser.c). Start in a fresh checkout and rebuild the source before running the sample.

```sh
make -B -C parser-1kb build
bash parser-1kb/tests/test_parser.sh
wc -c < parser-1kb/build/parser
```

Record the compiler, platform, flags and measured size. The optional `STRICT_SIZE=1 bash parser-1kb/tests/test_parser.sh` gate fails when the executable exceeds 1,024 bytes. The ordinary sample checks its output and reports the size.

For a format change, include one small synthetic input and the exact expected standard output. Check unknown fields, repeated keys and empty skill entries. Compare the [offline predictions](../docs/launch/use-cases.md) with the freshly built executable. Preserve the documented ASCII and line-length boundaries of the example or document a deliberate change.

Use a focused pull request. Stage source and documentation explicitly, keeping regenerated binaries and unconnected experiments out of the diff. The [MIT license](LICENSE) here covers this parser and its accompanying offline guide. It grants no terms for the other experiments.
