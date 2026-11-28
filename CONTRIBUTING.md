# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from Windows goes in the repository.** No CD image and no files
from it (its CABs or anything expanded from them), no lifted C (`src/gen/`),
no catalogs, seeds or other analysis output (`work/`), no disassembly
listings, nothing generated from Windows 98's binaries. The tool ships; its
output is made on each person's machine from their own copy. `.gitignore`
covers the usual paths; check `git status` before you commit anyway.
Screenshots of Windows running are fine.

## Where your code comes from

Write it yourself, from Windows 98's own behavior, Microsoft's documentation
and pcrecomp. Don't bring in code from GPL or LGPL projects (Wine, ReactOS,
DOSBox) or from other emulators, and don't write code with them open.
Permissively licensed code is fine with its notice kept: add a `NOTICE` row
(path, upstream, version, license) and its license text under `LICENSES/`.

## Before a pull request

1. Build from a clean lift: `Setup.cmd -Force`, or the README's "Building by
   hand".
2. Run the gates, one at a time, on the hidden desktop
   (`set HIDDENRUN_DESKTOP=pcrecomp_w98`):
   ```
   sh tools/check_m1.sh
   sh tools/check_explorer.sh
   ```
   and the rest of `tools/check_*.sh`. Each must pass as it did before your
   change ([docs/survey.md](docs/survey.md) lists the known exception). A
   new behavior comes with a gate that shows it.
3. A wall you got past goes in `docs/survey.md`: what it looked like, what it
   was, what moved it.

## Where a fix belongs

- A bug in the lifter, the 16-bit path or the runtime (vxd32, drv16, the
  identity layer) belongs in [pcrecomp](https://github.com/sp00nznet/pcrecomp),
  not here.
- A fix to how Windows 98 is booted or hosted goes in `src/` or `tools/`, with
  a comment that says what it fixes and why.
