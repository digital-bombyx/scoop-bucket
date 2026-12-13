# scoop-bucket

[Scoop](https://scoop.sh) bucket for [smoky](https://github.com/digital-bombyx/smoky), an open-source on-demand antivirus and incident triage tool for Windows.

```powershell
scoop bucket add smoky https://github.com/digital-bombyx/scoop-bucket
scoop install smoky/smoky
```

- `smoky` in the Start menu opens the app; `smoky-cli` works in any terminal.
- Reports, quarantine and the signature databases are kept in `%LOCALAPPDATA%\smoky`, so `scoop update smoky` keeps them.
- Run the system check (triage) as administrator to see everything.

The manifest follows smoky releases on its own: a GitHub Action checks for new versions every 4 hours and takes the hash from the release's `SHA256SUMS.txt`.

Scoop installs the portable build. For the installer (Program Files, Explorer menu entry, the strongest protection of the check itself) see the [releases](https://github.com/digital-bombyx/smoky/releases).
