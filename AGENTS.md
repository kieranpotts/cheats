# Cheats

This repository is a collection of personal cheat sheets and study notes for
various tools, technologies, and languages.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **AsciiDoc** files in a directory structure.

## Project structure

- **`src/`** — Source files. One subdirectory per topic.

- **`template/`**. Template files for new cheats.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST write in American English.

- MUST follow the template structure.

- MUST write valid AsciiDoc syntax.

- Text files MUST have `.adoc` file extension.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
