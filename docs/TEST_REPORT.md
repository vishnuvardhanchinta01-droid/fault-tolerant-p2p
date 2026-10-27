# Test Report

**Environment:** Ubuntu 24.04 (x86-64), g++ 13.3, OpenSSL 3.0.13, Python 3. Everything runs on one machine over loopback, with each client on its own `127.0.0.x` address. The code also builds on macOS (see the README); macOS is supported but these results were produced on Linux.

In the repo: `make test` (unit) and `make integration` (download and failover suites). The other rows were run during development with scripts that are not included.

## Results

| Suite | Checks | Result | What it covers |
|---|---|---|---|
| Unit (`make test`) | 62 | 62 passed | Frames: normal, split byte-by-byte, two merged in one read, binary data with `\0`, a full 512 KB piece, an oversized body, a 4 GB length claim, an unknown frame type, zero length, a close mid-frame, a timeout. Name, password, number and address validation. Piece arithmetic up to 4 GiB. SHA-1/SHA-256 test vectors. Salting. |
| Tracker commands (dev script) | 65 | 65 passed | Every command and every error code. The permission matrix (anonymous user, non-member, member, owner). Case-insensitive group names. Upload validation (non-numeric size, hash count, >4 GiB, bad hex). Same name with different content. F17 case 2. Leaving a group, logging out and disconnecting all stop sharing. Token resume; the most recent login wins. No passwords or tokens in logs. 300 malformed or random messages: the tracker stays up and keeps answering. |
| Downloads (`test_download.py`) | 99 | 99 passed | 17 files (empty, 1 B, exactly 512 KB, 512 KB + 1, 10 MB, 100 MB, 3 × 150 MB, text, MP4, WAV, MP3, PNG, JPG, tar.gz, an executable), each downloaded by two clients at once and compared byte-for-byte. Extra downloads wait as `[Q]` (3 active at most). No `.part` files left over. 3-seeder split of 73/64/63. The downloaded executable runs. A corrupt seeder (`--corrupt`) is caught. A seeder killed mid-download does not stop the download. A non-member's download is refused. |
| Failover (`test_failover.py`) | 28 | 28 passed | Roles at startup. `NOT_PRIMARY` redirect. The primary killed mid-download: promotion, the download completes, the client keeps its session. A restarted tracker recovers as backup. Roles swap back. A freeze (SIGSTOP) is detected by heartbeat. Split-brain resolved, with the losing side's change discarded. `IN SYNC` everywhere. Clean `quit`. |
| Chaos, 20 rounds (dev script) | 44 | 44 passed | Random kills of the primary, freezes of the primary, kills of the backup, and kills of seeders, all during concurrent downloads. 38 downloads byte-exact, 0 hung; the 2 `[F]` were on clients the test itself killed. Trackers `IN SYNC` at the end. Thread and file-descriptor counts back to their starting levels. |
| Large file (dev script) | 4 | 4 passed | 2.5 GB (5,120 pieces, past `INT32_MAX`). Upload and hashing took 7.4 s; the download took 11.3 s (about 227 MB/s). SHA-1 matches. Peak memory: downloader 13.7 MB, uploader 16.9 MB. |
| Leaks, valgrind (dev script) | 24 | 24 passed | Both trackers and two clients run under valgrind through a full scenario: 0 bytes definitely lost, 0 errors. Every process exits on `quit` with all its threads joined. |
| ThreadSanitizer (separate build) | the tracker, download and failover suites | 0 races | Found one race, the link descriptor (see the technical report), which is fixed. Clean after the fix. |
| Repeatability | all suites × 10 | 10 / 10 passed | Unit, tracker, download, failover and chaos (8 rounds) suites, run 10 times back to back. |

## Bugs found by testing

| Found by | Bug | Fix |
|---|---|---|
| Freeze test | A client kept retrying the frozen tracker first, waiting 10 s on each attempt | The tracker that just failed is moved to the end of the retry order |
| Freeze test | Abandoned connections on the resumed tracker ended a session that was live on the other tracker | A disconnect now only stops sharing; it no longer ends the session |
| ThreadSanitizer | A send could go out on a closed (and possibly reused) link descriptor | One mutex now guards the descriptor and every send on it |
| Download test | Ties always went to the first seeder (split 101/60/39) | Ties now go to the seeder that has served the fewest pieces |
| Queue test (flaky) | The test checked too early, before the download threads had picked up their jobs | Test fix only: bigger files and a short wait. The code was correct. |

