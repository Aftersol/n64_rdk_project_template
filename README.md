# Your N64 Project Name

Description of a project

## Requirements

- [Reality Development Kit Preview branch](https://github.com/n64brew/realitydevkit/tree/preview)
- MIPS64 C/C++ compiler
- Make

## How to Build
This tutorial assumes you have your N64 Toolchain set up including GCC for MIPS64.
[Make sure you are on the preview branch of Reality Development Kit.](https://github.com/n64brew/realitydevkit/tree/preview)

Clone this repository with `--recurse-submodules` or if you haven't run:

```bash

git submodule update --init
```
---
Initialize Reality Development Kit Preview:
```bash
realitydevkit init
```
Then run make to build this project:

```bash
realitydevkit make
```

---

## Tools

- tool0
- tool1
- tool2
- tool3

## License

Pick your license
