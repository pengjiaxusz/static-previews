# static-previews

Temporary static preview host.

- Previews live under `p/<YYYYMMDD>-<random-hex>/`.
- Entries older than **30 days** are automatically removed weekly (unless the directory contains a `.keep` file).
- Git history is compacted weekly into a single orphan commit to keep clones fast and lightweight.
