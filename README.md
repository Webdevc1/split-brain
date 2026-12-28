# Split Brain

Five servers run Raft, usually with one hidden bug. Crash servers, cut the network and send writes until a rule breaks, then name the bug.

**To run it:** double-click `Split-Brain.html`. Nothing to install.

- 7 bugs, plus a healthy version. The first two rounds use the easier bugs.
- Pause first when you want to line up a precise attack. Every server button works while paused.
- Your record is saved in the browser you play in.

## How it is built
Everything is in the one HTML file.

- `tick()` moves time one step: deliver messages, send heartbeats, start elections.
- `receive()` is the heart of Raft: voting, copying writes, replying.
- `advance()` decides when a write is confirmed.
- `lead()` and `apply()` check the safety rules.
- Search for `c.bug` to see exactly where each bug lives.

## Limits
A small teaching model of Raft, without snapshots or membership changes. The healthy version survived 6,000 random chaos runs, which is strong evidence but not a proof.
