# Engineering log

Issues found while building PropAssist, their root causes and the fixes. Newest milestone at the bottom.

## Setup

### Secrets excluded before the first line of code

- **Decision:** `.env` is listed in `.gitignore` in the very first commit.
- **Why:** anything committed stays in git history, even after the file is deleted. A key committed once must be treated as leaked and rotated. Ignoring `.env` from the start means a key can never reach history by accident.

### First commit failed: missing LICENSE

- **Issue:** `git add .gitignore LICENSE` failed with `pathspec 'LICENSE' did not match any files`. The commit then had nothing staged, and `git push` failed with `src refspec main does not match any`.
- **Root cause:** `LICENSE` had not been created. When one path in a `git add` is missing, Git stages none of them. With no commit, the `main` branch did not exist yet, so there was nothing to push.
- **Fix:** created `LICENSE`, re-ran `git add`, committed, then pushed with `git push -u origin main`.
- **Takeaway:** read `git status` before every commit to see exactly what will be included.

### Personal and work GitHub accounts on one machine

- **Issue:** the global Git identity was a work account, and the first SSH test to the personal account returned `Permission denied (publickey)`.
- **Root cause:** GitHub had not accepted the personal key until it was added to the personal account as an authentication key.
- **Fix:** an `includeIf "gitdir/i:..."` rule switches to the personal name and email inside the personal projects folder only; a dedicated `id_ed25519_personal` key with a `github-personal` host alias in `~/.ssh/config` handles pushes. Verified with `ssh -T git@github-personal` and `git config user.email`.
- **Takeaway:** the commit email decides who a commit is attributed to; the SSH key decides which account a push goes to. Both must point to the same account.

## Milestone 1: LLM basics

_Written after running the labs._

- **Tokens and cost:**
- **Temperature:**
- **Large vs small model:**
- **Embeddings:**
- **Unexpected finding:**