# Five profile parser checks

These exercises cover [parser-1kb](../../parser-1kb/README.md) only. Download [the offline editor](index.html) and choose a preset. Compare its prediction with [the C program](../../parser-1kb/src/parser.c) compiled from your checkout using `make -B -C parser-1kb build`.

The editor accepts printable ASCII and up to 254 characters per line. This keeps the line plus its newline inside the native read buffer. The parser reads the standard input stream without an interactive prompt. Use invented records for these exercises.

## 1. Check a fresh build

Select **Sample**, then run `parser-1kb/build/parser < parser-1kb/samples/sample1.txt`. The output should be `Alice (Engineer) has 3 skills.`. Run `bash parser-1kb/tests/test_parser.sh` to check the example and print the binary size. A passing sample does not imply a binary smaller than 1 KiB.

## 2. Accept an additional column

Select **Extra fields**. A producer has added a team line. The parser only recognizes three lowercase field names at the beginning of a line.

```sh
printf '%s\n' 'name: Rin' 'team: Demo' 'role: Editor' 'skills: Writing, Proofreading' | parser-1kb/build/parser
```

Look for `Rin (Editor) has 2 skills.` and one ignored line in the editor. Rename `team` to `role` and move it below the previous role to see why ordering matters.

## 3. Handle an empty optional field

Select **Empty list**. A profile has no skills yet.

```sh
printf '%s\n' 'name: Jo' 'role: Designer' 'skills: ' | parser-1kb/build/parser
```

Expect `Jo (Designer) has 0 skills.`. Remove the skills line entirely and check that the summary stays the same.

## 4. Diagnose a repeated key

Select **Repeated key**. A profile generator wrote two different roles and a final blank value.

```sh
printf '%s\n' 'name: Lee' 'role: Writer' 'role: Editor' 'role: ' 'skills: Copy, Research' | parser-1kb/build/parser
```

Expect `Lee (Editor) has 2 skills.`. A successful scan replaces the earlier value. A blank scan leaves the previous value in place.

## 5. Count empty positions in a list

Select **Adjacent commas**. A list includes a blank middle entry and a trailing delimiter.

```sh
printf '%s\n' 'name: Sam' 'role: Developer' 'skills: C,,SQL,' | parser-1kb/build/parser
```

Expect `Sam (Developer) has 4 skills.`. A nonempty string counts one plus its commas. Replace `C,,SQL,` with `C,SQL` to get two. Decide whether the upstream producer should remove empty positions.
