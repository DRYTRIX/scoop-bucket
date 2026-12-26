# PatternSoft Scoop bucket

[![Tests](https://github.com/DRYTRIX/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/DRYTRIX/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/DRYTRIX/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/DRYTRIX/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [PatternSoft](https://github.com/DRYTRIX/PatternSoft), a free,
open-source app for drafting sewing patterns from your own measurements.

## Install

```pwsh
scoop bucket add drytrix https://github.com/DRYTRIX/scoop-bucket
scoop install drytrix/patternsoft
```

Update it with `scoop update patternsoft`. Scoop installs the portable build, so nothing is written
outside your Scoop folder except your patterns, which live in
`%APPDATA%\com.patternsoft.patternsoft`.

PatternSoft isn't code-signed yet, so Windows may show a SmartScreen warning the first time. Choose
**More info → Run anyway**.

## Updates

The Excavator workflow checks for a new PatternSoft release once a day and updates the manifest
by itself, with the hash taken from the release's checksum file.

## Problems

Report problems with the app at
[DRYTRIX/PatternSoft](https://github.com/DRYTRIX/PatternSoft/issues), and problems with installing
it through Scoop here.
