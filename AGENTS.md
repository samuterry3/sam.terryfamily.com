# Project Rules

## Always commit and push to main

After completing any task that changes files in this repo:

1. **Always commit the changes and push to `main`** (`git push origin main`).
   Never end a turn with completed work left uncommitted or unpushed.
2. Inspect `git status` / `git diff` first, and stage the intended files
   (never commit secrets, credentials, or unrelated junk files).
3. Use a concise commit message that matches the existing history style
   (e.g. `Snake Blast: fix snake crossing through bodies`).
4. Push to `origin main` and verify the push succeeded before reporting done.

The only exceptions: the user explicitly says not to commit/push for a
specific task, or committing would include secrets. If a push fails
(e.g. rejected or no network), say so explicitly instead of claiming success.
