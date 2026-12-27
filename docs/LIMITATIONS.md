# Known limitations

Current, honest limits of Mountee 0.3.3. None of these are silent: unsupported
operations return `ENOTSUP` rather than a false success.

- **fsync does not flush the drive's own cache.** Writes use the resource's
  direct I/O path, and FSKit offers no cache-flush call for that path, so
  `fsync` and the sync on unmount return success without one. Data a drive is
  still holding in its cache can be lost on power failure; eject before unplugging.
- **Rename cannot refuse `RENAME_SWAP`**: FSKit passes no rename flags (Apple
  bug FB24419773), so a swap request is performed as a destination replace.
- **POSIX permissions are not mapped** from NTFS security descriptors yet;
  uniform mode bits are reported and ownership is ignored (`noowners`).
- **Symlinks, hard links, extended attributes/resource forks**: reported as
  unsupported (`ENOTSUP`). Windows junctions appear as plain entries.
- **Mount location**: via Disk Arbitration the system picks `/Volumes/<name>`;
  when the app falls back to the `mount -F` path it uses
  `~/Library/Mountee/Volumes/<name>`.
- **One volume per resource** (FSKit unary design, matching NTFS semantics).
- **Platform**: built and tested only against the macOS 27 SDK and runtime on
  Apple Silicon. FSKit itself requires macOS 15.4+, but no support is claimed
  for earlier releases.
- **Stale extension processes** can linger after unmounts during development;
  `pkill -9 -f MounteeFSKit.appex` before rebuilding.
