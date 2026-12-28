## 2026-12-28 — spaces/ holds only declared public spaces, and a test keeps it so

- `spaces/` keeps the declared public spaces. Three folders that are not public spaces leave it.
- `spaces/layers.test.mjs`: every folder under `spaces/` is a declared public space, or is named there with the reason it is
  public. It fails on any other folder.
- `scripts/space/combine-pages.test.mjs` read a page out of one of those folders. It now writes its own small page and checks
  the same thing: every asset named whole is seen, an address built in pieces is not.
- Wording tidied in older notes, two comments and one test title; two notes got new file names (`sessions-baseline.txt` follows).
- Nothing on the site changes: neither server image copies these folders.
