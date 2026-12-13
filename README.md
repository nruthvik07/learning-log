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
