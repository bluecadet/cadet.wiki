Install latest CircleCi config files

## Usage

```
$ cadet ci-update [-i, --installer] [-c, --ci-version] [-t, --incTestConfig] [-V, --version] [-v, --verbose]
```

## Overview

This command updates Circle CI files. Warning: Files will be overwritten.

## Flags

`[-i, --installer]`
- choices: "bc-ci-for-pantheon"
- default: "bc-ci-for-pantheon"
- more choices may be added in future

```
$ cadet ci-update -i=bc-ci-for-pantheon`
```


`[-c, --ci-version]`
- CI version: semver range, or [branch]-latest  
- default: "1.x-latest"

```
$ cadet ci-update -c=1.x-latest`
```


`[-t, --incTestConfig]`
- Include Default Test Config Files. (This will destroy any changes you may have made in them)
- default: false

```
$ cadet ci-update -t=true`
```


`[-V, --version]`
- Show version number

```
$ cadet ci-update -V`
```