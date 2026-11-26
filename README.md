# scoop-c4mp

[Scoop](https://scoop.sh) bucket for [c4mp](https://github.com/tgsoon2002/c4mp): a zoomable C4 architecture map you
and your AI agents share (plan, code and board). The manifest installs the prebuilt Windows x64 binary from
[c4mp-releases](https://github.com/tgsoon2002/c4mp-releases).

## Install

```powershell
scoop bucket add c4mp https://github.com/tgsoon2002/scoop-c4mp
scoop install c4mp
c4mp --version
```

## Upgrade

```powershell
scoop update
scoop update c4mp
```

The Windows build is new in 0.11.0 and built on macOS; please open an issue in
[tgsoon2002/c4mp](https://github.com/tgsoon2002/c4mp/issues) if anything goes wrong on Windows.
