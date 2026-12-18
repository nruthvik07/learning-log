## 11 Dec 2026
**DSA / C++**
- Finished week 1 TLE lectures (Pattern Printing done); patterns are just nested-loop practice, rarely asked by MAANG
- Assiut Sheet 1 – I: Accepted first try. Output case must match exactly ("Yes", not "YES")
- string copy is just s2 = s1 (no strcpy); s.size() for length; + joins, == compares
- Reverse Words (Codewars): build each word reversed with word = c + word; a missing else block printed every letter separately. Dry runs find bugs fast
- inline makes no real difference with -O2; prefer small functions over #define macros (sq(a+1) bug)
- Ranges: int ≈ ±2.1e9, long long ≈ ±9.2e18; long = int on Windows/Codeforces, so don't use it. If a value can exceed 2e9 → long long
- Pass by value = copy, pass by reference (int &x) = the original; const & for big vectors/strings (copying them can cause TLE). & and * mean different things in declarations vs expressions
- Precedence and left-to-right are the same as C; with integers multiply before dividing; write 1LL * a * b, not a * b * 1LL
- Global variables aren't copied: all functions share one. Watch for shadowing (int x inside a function) and reset globals between test cases
- Pattern shape depends on blank width vs star width: "* " is 2 chars, so 2-space blanks → right triangle, 1-space blanks → full pyramid

**Web dev / Terminal (Missing Semester L1)**
- Git Bash has no man: use help cmd, cmd --help or man7.org
- / = root (Git's install folder on Git Bash), ~ = home; /bin holds the command programs, not a recycle bin
- My Desktop is ~/OneDrive/Desktop, not ~/Desktop
- mkdir = folder, touch = empty file (re-running only updates its time); rm = file, rmdir = empty folder, rm -r = folder + contents, no undo

## 12 Dec 2026
**Terminal (Missing Semester L1 continued)**
- . = this folder, .. = parent; Tab completes, Tab Tab lists options; ↑ recalls old commands; Ctrl+C cancels or stops
- ls -la shows hidden files + details; which shows where a command's program lives
- cd only works on folders ("Not a directory" for files); -type f/d in find is file vs folder, not file format
- echo >> appends, > overwrites; a file with no final newline gets text stuck onto its last line
- sed: s/old/new/g replaces, '$d' deletes the last line; preview without -i first (-i edits with no undo)
- sort is lexicographic (31 before 4): use sort -n for numbers. C++ string comparison works the same way
- grep -rn = search all files with line numbers; git grep skips .git; never grep -r from ~ or /
- diff: < = only in file1, > = only in file2; diff -u looks like git diff
- find by name/age/size: -name "*.pdf", -mtime +30, -size +100M, -exec cmd {} \; ; -delete has no undo
- * wildcard = any name (*.cpp, */*.md); sed -i with wildcards edits many files, so only inside a Git repo
- awk prints columns ($1, $2); pipes chain small tools into big ones (the ssh + sort + uniq demo)
- cat >> file reads what I type until Ctrl+D; a loop's exit code = its last command's (0 = success)
- Cleaned up: removed leftover cph files from git-tutorial using grep, diff and rm; always open cp before Competitive Companion
- nvim isn't installed: use vim (Esc, :wq) or nano

## 13 Dec 2026 (Sun)

- `>` replaces a file, `>>` adds to the end (when in doubt, use `>>`)
- `sed '<where><what>'`: `sed -i '$d' f` deletes the last line, `'3d'` deletes line 3, `'s/old/new/g'` replaces every match. Preview without `-i` first
- Single quotes keep text as written; inside double quotes, `$` starts a variable (`"$d"` became empty, so sed did nothing)
- `git init` creates the hidden `.git` folder that turns a folder into a repo (never on Desktop/`~`)
- `if` checks whether a command succeeded (exit code 0), not true/false: `if grep 2026 f; then ...; else ...; fi`. Spaces separate words, `;` separates commands

## 14 Dec 2026 (Mon)

**DSA / C++ (71A Way Too Long Words: AC)**
- `.size()` = `.length()` for strings; prefer `.size()` (works on every STL container)
- `char + int` gives a number, not text: print pieces with `cout << a << b << c` or use `to_string()`
- Codeforces needs a full program (`main` + `cin`/`cout`); LeetCode only needs a function
- Before submitting: check condition boundaries (10 vs 11), smallest and largest input

**Terminal (Missing Semester L2)**
- `|` sends output into the next command; errors don't go through the pipe; a pipeline's exit code is the last command's (`set -o pipefail`)
- A command with no file reads stdin (keyboard); Ctrl+D = end of input
- `2>/dev/null` hides error messages but not the failure; each program picks its own exit codes
- Shell variable vs `export`: children get a copy (like pass by value); restart the server after changing `.env`
- Ctrl+C = SIGINT, Ctrl+\ = SIGQUIT, Ctrl+Z = pause; `kill %1` cleans up a paused job
- `>` wipes a file (no undo): practise on throwaway files

**JavaScript (ChaiCode [044], 0:00–2:17:19)**
- Installed Node (v26 LTS); Node = a runtime, not a framework; `document` exists only in the browser
- `const` by default, `let` when the value changes, never `var` (function-scoped, leaks out of blocks)
- Nothing escapes a function; a missing declaration silently creates a global, so use `"use strict"`
- One `number` type (64-bit, like `double`): `0.1 + 0.2 !== 0.3`, so store money in paise
- No `char`: `'…'`, `"…"` and `` `…` `` are all strings; `` `${x}` `` inserts values (backticks only)
- `return` hands a value back; `console.log` prints. Parameter vs argument
- `console.warn`/`console.error` go to stderr; semicolons are optional (ASI), but keep `return value` on one line
- Call stack: a stack of function calls; stack traces show it; infinite recursion overflows it
- DOM preview: `document.getElementById("p1").textContent = …`; `confirm()` returns true/false

## 15 Dec 2026 (Tue)

### Done
- [044] finished · bill splitter · grade calculator · js-practice on GitHub
- CP: 1A Theatre Square AC (1000), V Replace Word AC (both first try)

### Key lessons
- `m1 || m2 < 35` doesn't mean "any below 35". Write each comparison in full
- prompt() gives a string → Number(); "5"+"3" = "53"
- Money in paise; Math.floor + % for leftovers
- Idea → plain English → code (my weak spot)
- 10⁹ × 10⁹ → long long (operands too); bounds check before s[i+4]
- The sample passing ≠ correct → always make my own edge cases
- git rm --cached + .gitignore; git restore throws changes away

### Mistakes
- a % m instead of m % a: read the code back before running

### STAR
- **S:** Solving Codeforces 1A Theatre Square (rated 1000). I understood the problem but couldn't turn the idea into a formula.
- **T:** Get a correct solution that also handles inputs up to 10⁹.
- **A:** Reduced it to 1D on paper (one line of tiles), found the round-up rule (add a tile only when n % a ≠ 0), then combined both sides. Ran extra tests beyond the sample: one caught an addition bug that the sample hid, and a max-size test showed int overflow at 10¹⁸ → switched to long long.
- **R:** Accepted on the first submission. Lessons: shrink the problem when stuck, and the sample passing ≠ correct.

## 16 Dec 2026 (Wed) — end of week 1

### Done
- 3 tiny programs: temperature converter (C/F/K), palindrome check, FizzBuzz → week 1 = 5/5 ✔
- First open-source PR: firstcontributions #130056 (open, waiting for review)
- CP: Floor Tiles (my own variant of Theatre Square), solved in ~20–25 min, no hints
- Fixed VS Code: trimTrailingWhitespace + insertFinalNewline → false

### JS
- `.toUpperCase()`: normalise input once at the top, then compare (`u === "C"`), no repeated `|| "c"`
- `.length` is a property, no `()`; `word[0]` reads one character
- Two pointers (left/right moving inward) + `break` at the first mismatch
- Most specific condition first: FizzBuzz (15) before Fizz (3) / Buzz (5); `i % 15` works because LCM(3,5) = 15
- `let a, b = 0` only sets `b`; `a` stays undefined → `a++` gives NaN. Give every variable its own value
- camelCase in JS (`newWord`), snake_case in Python; a convention, not a rule

### Git / open source
- Fork (my copy) → clone with SSH → branch (`git switch -c add-name`) → commit → `git push -u origin <branch>` → PR
- PR direction: base = their repo/main ← head = my fork/branch
- origin = my fork (push here), upstream = original project (fetch from here); sync, then branch, before new work
- My editor trimmed trailing spaces on save → my 1-line change became 158 lines. Check `git diff --stat` before every PR
- Fix: `git checkout main -- file`, re-add the line, `git commit --amend --no-edit`, `git push --force-with-lease`
- Force-push ONLY on my own branch, never on main or shared branches
- PR templates: fill them in, tick `[x]` only what's true; `git add -p` stages chunk by chunk

### CP
- Floor Tiles: tiles per side = ceil(n/a); try both orientations, answer = `min(way1, way2)`
- Read every variable in the statement (I assumed square tiles → wrong logic)
- New habits: 25-min rule (then read only the approach); start each session by re-solving yesterday's mistake; mistakes notebook

### Mistakes
- Assumed a × b tiles were square: list every given value and its meaning before coding
- Saved Contributors.md with whitespace trimming on → 157 unintended line changes

### STAR
- S: First open-source PR (first-contributions). T: Add one line. A: The commit showed 158 changed lines for a 1-line edit (spotted with help); I confirmed with `git diff -w --stat` that my editor had trimmed whitespace, rebuilt the commit cleanly, and force-pushed only my branch. R: The PR changes exactly 1 line; I changed my editor settings so it can't happen again.

## 17 Dec 2026 (Thu) — week 2, day 1

### Done
- DSA: re-solved Floor Tiles (warm-up) · TLE C++ functions lecture
- Problems: 1 to N, Even Numbers, Timon and Pumbaa (AC), Drawing 'X'
- Git: Learn Git Branching refresh (Intro 2–4) · SuperSimpleDev Git Part 2 (to 41:48) · all 3 practice scenarios
- First team-style PR: branch → PR #1 → merge, in git-tutorial

### C++ / DSA
- Pass by value (`int x`) = copy, original unchanged. Pass by reference (`int &x`) = x IS the original. Pointer way: `int *x` + `change(&a)` + `*x = ...`. In C++/CP use references (no copying big vectors)
- Drawing 'X': main diagonal `i == j`; anti-diagonal `i + j == n + 1` (1-based) / `n - 1` (0-based); centre where both are true → check it FIRST
- Constraints tell you which edge cases exist (1 ≤ N, so `if (n == 0)` was dead code)
- Online editors: check the language dropdown (C vs C++), since `<iostream>` doesn't exist in C
- Codeforces shows "Happy New Year!" instead of "Accepted" around New Year (same green = AC)

### Git: commands
- `git checkout` was split: `git switch <branch>` / `git switch -c <new>` / `git restore <file>` / `git switch --detach <hash>` (detached HEAD = looking at an old commit, not on a branch; return with `git switch main`)
- `git log --all --graph --oneline`: branches drawn as lines
- `git branch` (list) · `-a` (incl. GitHub's) · `-vv` (shows upstream) · `-d` (delete merged branch)
- `git diff` = unstaged only; `git diff --staged` = what the next commit contains; `--stat` = summary. Check before every commit
- `git remote -v`: linked remotes + URLs. Check it's the right repo, SSH not HTTPS; forks show origin + upstream
- CRLF → LF warning is harmless (Windows line endings); fix per file via VS Code status bar → LF

### Git: rewriting history
- `--amend` replaces the last commit (new hash). If already pushed → normal push rejected ("non-fast-forward")
- `git push -f` overwrites blindly; `--force-with-lease` refuses if someone else pushed. Always use with-lease, only on MY branch, never main

### Git: getting code
- `git clone <url>`: ONCE, creates the folder + links origin. `git pull`: every time after, inside the folder
- `git fetch` = update my "photo" of GitHub (origin/main), files unchanged. `git pull` = fetch + merge (files change)
- `git status` "up to date" = as of my LAST fetch, so pull before starting work
- Fast-forward = my branch just moved forward, no merge needed

### Git: starting projects
| | Scenario 1: existing project | Scenario 2: new project |
|---|---|---|
| Start from | laptop | GitHub |
| Steps | init → add/commit → create EMPTY repo → `git remote add origin <SSH>` → `git push -u origin main` | create repo → `git clone` → add/commit → `git push` |
| Linking | by hand | automatic |
- Rule of thumb: code exists → start local; fresh project → create on GitHub + clone
- `-u` (= `--set-upstream`): only the FIRST push of a new branch/repo. Then plain `git push`. Old tutorials say `master`; I use `main`
- ⚠ Never `git init` in `~` or on Desktop (OneDrive). One project = one folder = one `git init` inside it. Check `pwd` first
- Cloning an empty repo → "You appear to have cloned an empty repository" is just a note

### Git: fork vs clone + team workflow
| | Fork | Clone |
|---|---|---|
| Copies | GitHub → my GitHub | GitHub → my laptop |
| How | button | `git clone` |
| Why | copy I'm ALLOWED to push to | code on my computer |
- Open source (no access): fork → clone my fork → branch → push → PR to theirs
- Team (have access): clone team repo → `git pull` → `git switch -c <branch>` → commit → `git push -u origin <branch>` → PR in same repo → merge → everyone `git pull` → `git branch -d <branch>`
- Forking is about permission, not safety; RUNNING untrusted code is the risky part
- PR description: always 1–2 lines (what + why)

### Mistakes
- Pasted several lines → `[200~cd` (paste marker) broke the `cd`, so the rest ran in the wrong folder. Type `cd` by hand / paste one line at a time, check the prompt
- Deleted the practice clone before finishing the demo, so re-cloned it

### STAR
- None

### Night session (17 Dec): JS objects and arrays, ahead of week 3

**Lessons**
- Array of objects ≈ array of C structs, but JS doesn't enforce shape or types (TypeScript adds that later)
- Shadowing: a parameter with the same name as a global hides it. Plural for arrays (`users`), singular for one item (`user`)
- Nested access reads left to right: `users[1].addresses[0].city`
- Reading a field FROM `undefined` throws `TypeError: Cannot read properties of undefined`; read file:line:column
- `?.` only where data is allowed to be missing; required data (e.g. a checkout address) gets an explicit check + message; "impossible" cases should crash loudly
- `arr.length` gives the size (no sizeof needed); `arr.push(x)` adds to the end (like C++ `push_back`)
- `return` inside a loop exits the whole function: right for "find first", wrong for "find all"
- Collect matches with `result.push(item)` and return AFTER the loop (also gives `[]` for no matches)
- let/const ARE hoisted but sit in the TDZ until their line runs → ReferenceError; var gives undefined
- Use `===`, not `==`
- Test with data that would expose bugs: 2 matches, 0 matches

**Mistakes**
- Used `users.age` inside `isLegal(user)` → read from the array, got undefined
- `return` inside the loop → only the first match came back (my one-match test data hid it)
- Called `.push()` on a name string instead of the results array
- Pasted code left a duplicate `console.log` above the array → ReferenceError

**Still open:** handle a missing `gender` field and the string age `"22"` in the filter assignment.

## 18 Dec 2026 (Fri) — week 2, day 2

### Done
- Warm-up: Framed X (own modified problem), no logic hints
- TLE: 041 Header Files & Namespace · 043 Set Precision & Fast IO
- Codeforces 200B Drinks: Accepted
- ChaiCode [050] JS for Beginners: up to <45:30>
- js-practice: objects-practice + filter-users via branch → PR #1 → merge

### C++ / DSA
- `long long` = how BIG an integer can be; `fixed` + `setprecision(n)` = how a DECIMAL is printed
- Use `fixed << setprecision(n)` for decimal answers (averages, division, "error ≤ 1e-6"); plain cout gives 6 significant digits → 1.23457e+06 = WA
- `ios::sync_with_stdio(false);` stops syncing with printf/scanf · `cin.tie(nullptr);` stops flushing cout before every cin · `cout.tie(nullptr)` does nothing (cout isn't tied to anything)
- After these: never mix printf with cout; use "\n" not endl; interactive problems need a manual flush
- Need an array only if values are used again later; otherwise read into one variable and accumulate
- `double p[n]` = VLA, a GCC extension, not standard C++

### JS
- Declarations are hoisted, values are not: var → undefined; let/const → TDZ (from block start to the declaration line) → "Cannot access before initialization"; function declarations hoisted whole
- "not defined" = never declared; "before initialization" = TDZ
- Truthy/falsy: 8 falsy values (false, 0, -0, 0n, "", null, undefined, NaN); "0", "false", [], {} are truthy. `if (count)` fails when count is 0
- `fn` = the function itself (a value); `fn()` = run it. Functions can be stored, returned, passed around
- Closure = inner function remembers outer variables; currying = one argument per call, built on closures

### Git / GitHub
- Delete a branch in both places: GitHub button + `git branch -d`. Pull FIRST, then delete
- `-d` refuses unmerged work; `-D` force-deletes
- `git fetch --prune` removes stale origin/<branch> names
- `git restore <file>` throws away uncommitted experiments; Tab completes branch names
- Star = bookmark/like a repo (use it for my GSoC shortlist); don't star my own

### Mistakes
- Framed X: border checked only `j` first; loop started at 0 with 1-based formulas; printed digit 0 instead of letter O
- Drinks rewrite: dropped `s = 0` → uninitialized local = garbage. Always initialise accumulators
- Ran `git branch -d` before `git pull` → warning (work was safe on GitHub)
- Thought the value 45 was hoisted; only the declaration is

### STAR
- none