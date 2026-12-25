# Scoop bucket: scoop-progdvb

Scoop manifests for [ProgDVB](https://www.progdvb.com/progdvb.html), published by the vendor (Prog).

## Install

```powershell
scoop bucket add progdvb https://github.com/Prog1245/scoop-progdvb
scoop install progdvb
```

## Packages

| Manifest | Version | Edition | Package |
|----------|---------|---------|---------|
| [`progdvb`](bucket/progdvb.json) | 7.80.5 | ProgDVB Free (64-bit) | `ProgDVB-7.80.5-x64.zip` |

The package is a portable build repackaged from the official ProgDVB NSIS
installer. The installer payload is extracted with 7-Zip, `Installation.ini`
is written for portable mode (settings and channel data go to the `data`
folder, which Scoop persists across updates), and the result is attached to
a GitHub release. The manifest points to that release asset; the Excavator
workflow updates it automatically when a new version is published.

## Layout

- `bucket/progdvb.json` - Scoop manifest
- `.github/workflows/ci.yml` - manifest lint and Pester tests
- `.github/workflows/excavator.yml` - automatic version updates
- `bin/` - helper scripts (`checkver`, `checkurls`, `checkhashes`, `formatjson`)
- `.gitignore`, `.gitattributes` - line ending and ignore rules
