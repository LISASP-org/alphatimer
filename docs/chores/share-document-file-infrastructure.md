# Lift the project-file safety parts into a shared library

## Finding

AlphaTiming solved the file-level safety of a single-document desktop tool carefully: `LockFile` (OS lock with token,
works on Linux and macOS), the save protocol of `TimingFileWriter` (temp file, `-previous` copy, directory flush),
`AutoSaver` with pause/resume, `LogFileCleanup`. JAuswertung has older versions of the same things (jutils
`FileLock`, filed as not a lock on Unix; two autosave threads; `AtomicFileWriter` without a previous copy). The
dependency runs alphatimer → jutils, so AlphaTiming's solutions cannot be reused there, and every fix is written twice.

Found by the overall architecture review of 2026-12-19.

## Decide

Which parts do not depend on SQLite or Hibernate and are worth sharing (lock first, then the save protocol, then
autosave), and where the shared artifact lives (beside filechooser, released on its own). Compare the save protocol
with JAuswertung's `.wk` save before starting; the review did not do that line by line.
