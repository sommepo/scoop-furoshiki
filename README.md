# Furoshiki for Scoop

A [Scoop](https://scoop.sh) bucket for [Furoshiki](https://github.com/sommepo/furoshiki) on Windows.

## Install

```powershell
scoop bucket add furoshiki https://github.com/sommepo/scoop-furoshiki
scoop install furoshiki/furoshiki
```

Furoshiki then appears in the Start menu under Scoop Apps.

## Update

```powershell
scoop update furoshiki
```

This replaces the program's files with the new release's, so nothing from an old version is left
behind. Settings, dictionaries, saves and downloaded cores are kept in `%LOCALAPPDATA%\Furoshiki`,
outside Scoop's folder, so updating or uninstalling keeps them.

The manifest follows each new release on GitHub by itself: a workflow checks every few hours and
updates the version and checksum.
