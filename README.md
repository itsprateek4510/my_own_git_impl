# PyGit

PyGit is a small Git implementation in Python. It exists to make the on-disk format legible: you can read `main.py` end to end, run it, and inspect every byte it writes under `.git`.

It implements a useful subset of Git — objects, staging, commits, branches, checkout, log and status — with no dependencies beyond the standard library.

This is a learning tool, not a Git replacement. Read [Limitations](#limitations) before pointing it at anything you care about.

## Requirements

Python 3.7+. Nothing to install.

```bash
python3 --version
```

## Getting started

```bash
python3 main.py init
python3 main.py add main.py README.md
python3 main.py commit -m "Initial commit"
python3 main.py status
python3 main.py log
```

`init` creates a repository on `master` in the current directory and fails cleanly if `.git` already exists.

## Commands

### `init`

Creates the repository skeleton:

```
.git/
├── HEAD            ref: refs/heads/master
├── index           staging area (JSON)
├── objects/        content-addressed object store
└── refs/heads/     branch refs
```

### `add <path>...`

Stages files or directories. Directories are walked recursively; `.git` is skipped. Each file is written as a blob, and the index records `path -> blob hash`.

```bash
python3 main.py add src/
python3 main.py add main.py README.md
```

### `commit -m <message> [--author "..."]`

Writes a tree from the index, then a commit whose parent is the current branch tip, then advances the branch ref. The index is cleared on success.

```bash
python3 main.py commit -m "Add parser"
python3 main.py commit -m "Fix bug" --author "Jane Doe <jane@example.com>"
```

A commit is a no-op when the index is empty or the resulting tree matches the parent's tree. This mirrors Git's "nothing to commit" case, though PyGit compares tree hashes rather than diffing paths.

### `status`

Reports the branch and four categories: staged changes, unstaged modifications, untracked files and deletions. To classify working files, it re-hashes each one and compares it to the index and the last commit's tree.

```bash
python3 main.py status
```

### `log [-n <count>]`

Prints commit metadata, following first parents only. Defaults to 10 commits.

```bash
python3 main.py log
python3 main.py log -n 5
```

### `branch [name] [-d]`

With no arguments, lists branches and marks the current one with `*`. With a name, creates a branch at the current commit. With `-d`, deletes the named branch.

```bash
python3 main.py branch
python3 main.py branch feature
python3 main.py branch feature -d
```

### `checkout <branch> [-b]`

Moves `HEAD` to the branch and materializes its tree in the working directory. `-b` creates the branch at the current commit first.

```bash
python3 main.py checkout master
python3 main.py checkout -b feature
```

Checkout deletes files tracked by the previous branch and writes files tracked by the target. It does not stash, merge or refuse to run on a dirty tree. Commit before switching.

## Design

### Objects

Every object is stored as:

```
<type> <content-length>\0<content>
```

The SHA-1 of that buffer is the object ID. The zlib-compressed buffer is written to `.git/objects/<first two hex chars>/<remaining 38>`. This is Git's loose-object format, so the bytes are recognizable to anyone who has unpacked a real object before.

| Type | Contents |
| --- | --- |
| `blob` | Raw file bytes |
| `tree` | Sorted `(mode, name, hash)` entries; modes are `100644` for files and `40000` for directories |
| `commit` | Root tree hash, zero or more parent hashes, author, committer, timestamp, message |

### Index

The index is a JSON map from repository-relative path to blob hash. It is readable and easy to inspect, which is the point. It is also the largest design deviation from Git: a real checkout cannot read this index, and PyGit cannot read Git's binary index. Object storage is compatible in spirit; repository state is not.

### Trees

Nested paths in the index are folded into a tree hierarchy at commit time. Directories become subtrees, files become blob entries, and the resulting root tree hash goes into the commit. Entries are sorted when serialized, matching Git's ordering requirements.

### Refs

A branch is a file under `.git/refs/heads/` containing a commit hash. `HEAD` is a symbolic ref — `ref: refs/heads/master` — or a raw hash in detached mode, though PyGit only ever writes the symbolic form.

### Checkout

Checkout is deliberately simple: resolve the target commit, collect the file list from the previous branch's tree, delete those files, then write the target tree back. There is no three-way merge and no dirty-tree check. That is enough to demonstrate how refs and trees relate, and it is exactly where a production implementation would need the most work.

## Repository layout

```
git-clone-python/
├── main.py
└── README.md
```

At runtime:

```
.git/
├── HEAD
├── index
├── objects/
│   └── <xx>/<38 hex chars>
└── refs/heads/<branch>
```

## Limitations

These are conscious scope decisions, not oversights:

- **No remotes.** No `clone`, `fetch`, `pull` or `push`.
- **No merges or rebases.** History is linear; `log` follows first parents.
- **No diff or reset.**
- **No `.gitignore`.** `add` stages whatever you point it at, minus `.git`.
- **No index locking.** Concurrent operations can corrupt the index; Git solves this with lock files.
- **Limited modes.** Files are `100644`, directories are `40000`. Executable bits and symlinks are not preserved.
- **SHA-1 only.** Real Git supports SHA-256 repositories.
- **`+0000` timestamps.** Author and committer dates are always written in UTC offset form regardless of local time.
- **Broad exception handling.** Corrupt objects are reported and skipped in some paths rather than failing hard.

## When something goes wrong

- `Not a git repository` — run `init` first.
- `Path <name> not found` — `add` paths are relative to the current directory.
- `Branch '<name>' not found` — create it with `checkout -b` or `branch`.
- `No commits yet, cannot create a branch` — create an initial commit.
- `nothing to commit, working tree clean` — nothing is staged, or the staged tree equals the parent tree.

## License

Educational use. Do what you like with it.
