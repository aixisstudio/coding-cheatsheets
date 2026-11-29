# Coding Cheatsheets

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

Printable-reference quality cheatsheets with the actual content - not links to other cheatsheets. Organized by the situation you are in, because that is how panic works.

## Git - the situations that matter

### Undoing things (the most-googled table in programming)

| You did | You want | The command |
|---------|----------|-------------|
| just committed, forgot a file | fold it into the commit | `git add file && git commit --amend --no-edit` |
| committed to the wrong branch | move the commit | `git branch correct-branch && git reset --hard HEAD~1` (on wrong branch) |
| made a mess, not committed | nuke everything back | `git restore . && git clean -fd` (destructive!) |
| committed garbage, pushed nothing | undo commit, keep changes | `git reset --soft HEAD~1` |
| pushed a bad commit publicly | safe undo (no force-push) | `git revert HEAD` |
| deleted a branch with commits | recover it | `git reflog` then `git branch rescued <sha>` |
| want one file from another branch | grab just that file | `git checkout other-branch -- path/to/file` |

### Daily driver commands

```
git log --oneline --graph --all -20     # the only log format worth using
git diff --staged                       # review BEFORE committing - always
git add -p                              # stage hunks interactively, split mixed changes
git stash push -m "wip: what this is"   # named stashes findable later
git stash list && git stash pop
git rebase -i HEAD~3                    # squash the typo commits before pushing
git log --follow -- path/to/file        # history across renames
git blame -L 40,60 file.py              # who wrote these lines and why (read the commits)
git bisect start && git bisect bad && git bisect good v1.2   # binary-search the bug
```

### The mental model that fixes 90% of git confusion

Three areas: working directory -> staging -> repository. `add` copies forward, `restore` copies backward, `commit` snapshots staging. Almost every panic is copying the wrong direction. `git status` is free - run it constantly.

## Bash / shell

```
# Redirection - the table everyone needs once a month:
cmd > out.txt          # stdout to file (overwrite)
cmd >> out.txt         # stdout append
cmd 2> err.txt         # stderr to file
cmd > all.txt 2>&1     # both streams, same file
cmd 2>/dev/null        # silence errors
cmd1 | cmd2            # stdout of cmd1 into stdin of cmd2
cmd <<< "string"       # string as stdin

# Conditionals that actually get used:
[ -f file ] && echo "exists"           # file test
[ -z "$VAR" ] && echo "unset/empty"    # string tests - quote your variables!
[ "$a" -lt "$b" ]                      # integer comparison (-eq -ne -lt -gt)
[[ "$s" == prefix* ]]                  # pattern match (double brackets!)

# Loops that survive real filenames:
for f in *.log; do echo "$f"; done            # globbing - fine
find . -name "*.log" -print0 | while IFS= read -r -d '' f; do echo "$f"; done   # spaces-safe

# xargs without tears:
find . -name "*.tmp" -print0 | xargs -0 rm     # the -print0/-0 pair, always
cat urls.txt | xargs -P4 -I{} curl -s {}       # parallel, 4 at a time

# Exit codes and chaining:
cmd && echo ok          # runs only if cmd succeeded (exit 0)
cmd || echo failed      # runs only if cmd failed
set -euo pipefail       # put this at the top of every script. always.
```

## Regex - with examples that show the behavior

| Pattern | Matches | Does NOT match | Gotcha |
|---------|---------|----------------|--------|
| `a+` | "aaa" in "caaat" | empty string | greedy: grabs the longest run |
| `a+?` | single "a" | - | lazy version - stops early |
| `^ERROR` | line starting ERROR | "an ERROR occurred" | anchor is position, not text |
| `word` | "word" alone | "password", "wordsmith" | boundary is why your match leaks |
| `\d{3}-\d{4}` | "555-1234" | "55-1234" | counted repeats beat stars |
| `(foo\|bar)` | foo or bar, captured | - | group, and remember capture vs (?:...) |
| `[^0-9]` | any non-digit | "5" | negated class - inside brackets ^ means NOT |
| `.*` | everything, then some | - | greedy black hole - the #1 regex bug source |

```
# Real-world extraction patterns:
grep -oE '[0-9]{1,3}(\.[0-9]{1,3}){3}' file        # IPv4 (loose)
grep -oE '[\w.+-]+@[\w-]+\.[\w.]+' file         # email (loose but practical)
grep -oP '(?<=user_id=)\d+' app.log                 # lookbehind: digits after user_id=
sed -E 's/([0-9]{4})-([0-9]{2})/\//'            # backreferences reorder dates
```

## Docker - daily operations

```
docker ps -a                          # including stopped - the -a matters
docker logs -f --tail 100 container   # tail like a normal person
docker exec -it container sh          # get inside (sh works where bash does not)
docker system prune -a                # reclaim your disk - understand before running
docker inspect -f '{{.State.ExitCode}}' container    # why did it die
docker run --rm -it image sh          # --rm: stop leaving corpses everywhere
docker compose up -d && docker compose logs -f      # the dev loop
docker cp container:/path/out.log .   # extraction without volumes

# Debug the image that will not start:
docker run -it --entrypoint sh image      # override entrypoint, look around

# The Dockerfile hygiene that halves image size:
# - multi-stage builds (build in one stage, copy artifacts to a slim final)
# - .dockerignore: .git, node_modules, *.log
# - one RUN with && chains beats five RUN layers for package installs
```

## SQL quick reference

```
-- The joins picture in words:
-- INNER: only rows present in BOTH. LEFT: all left rows, nulls where right is missing.
-- The bug everyone hits once: LEFT JOIN then WHERE on the right table = accidental INNER.

SELECT u.email, COUNT(o.id) AS orders
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2026-01-01'
GROUP BY u.email
HAVING COUNT(o.id) > 3          -- HAVING filters groups; WHERE filters rows
ORDER BY orders DESC
LIMIT 20;

-- Find duplicates:
SELECT email, COUNT(*) c FROM users GROUP BY email HAVING c > 1;

-- Update with a join (postgres/mysql variants differ - check yours):
UPDATE orders o SET status = 'vip'
FROM users u WHERE o.user_id = u.id AND u.country = 'FR';

-- Index smell test: EXPLAIN before believing anything is fast:
EXPLAIN ANALYZE SELECT ...;      -- read seq scan vs index scan rows
```

## How to use these sheets

Print the git undo table. Tape it somewhere visible. Everything else: the point is not memorization but recognition - knowing a solution exists is 80% of finding it fast. Contributions: one cheat per PR, with the situation it solves, not just the syntax.
