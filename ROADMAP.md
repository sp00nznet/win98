# Roadmap

Every planned stage is done ([docs/survey.md](docs/survey.md), Status). What
is left are its known gaps, all cosmetic.

## Next
- **Favorites > Links**: the "(Empty)" item draws no text. Traced as far as
  shell32's FileMenu item-text getter; no ExtTextOut with that string is made.
- **Folder icons** in a folder view alternate gray and yellow by position, so
  check_mycomp passes only with four folders in C:\ and fails on a fresh
  `work\root`.
- **Internet Explorer's desktop icon** is the generic one: Win98 registers no
  DefaultIcon for it, and the shdocvw folder code that supplies it is not
  followed yet.

## Later
- **TDB+54** for a Win16 task whose load fails before CreateTask still reads
  0; which value real Win98 puts there needs a check on real Win98.
- **The far-call miss at 0A2F:1C63**, seen once (Session 36) and not in 13
  runs since.
- Favorites' Channels, Media and Software Updates, which IE's own setup code
  makes.

## Out of scope
- Sound, network, printing and real devices: the guest is muted and has no
  devices, by design.
- Shipping Windows 98's files, or anything generated from them (lifted C,
  disassembly, catalogs, symbol maps): you build from your own CD.
