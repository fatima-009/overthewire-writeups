# OverTheWire Bandit: Level 31 → Level 32

## Challenge Description

> There is a git repository at `ssh://bandit32-git@localhost/home/bandit32-git/repo`.
> The password for the user `bandit32-git` is the same as for the user
> `bandit32`. Clone the repository and find the password for the next level.
>
> Hint: `git log` and if you find anything weird, maybe you should check the
> content of those commits.
>
> (Actual hint on the server): you need to push a file called **"key.txt"**
> containing the string "May I have the password please?" to the master
> branch, but `.gitignore` blocks `.txt` files.

**Goal:** Clone the repository, see that `.gitignore` blocks `*.txt` files,
force-add the required `key.txt` anyway, commit and push it to receive the
password.

**Connection:**

    ssh bandit31@bandit.labs.overthewire.org -p 2220

## Concepts Involved

- **`.gitignore`**: tells Git which files to ignore by default (they won't be
  tracked or added with a plain `git add`).
- **`git add -f`**: force-adds a file even if it matches a `.gitignore` rule.
- **Git identity (`user.name` / `user.email`)**: Git requires an identity to
  create commits; if unset, it must be configured first.
- **`git push`**: uploads local commits to the remote repository. A remote
  "server-side" script can react to a push (here, by printing the password).

## Solution

### Step 1: Prepare a working directory and clone
```bash

    bandit31@bandit:~$ cd $(mktemp -d)
    bandit31@bandit:/tmp/tmp.XXXXXXXXXX$ git clone ssh://bandit32-git@localhost/home/bandit32-git/repo
    bandit32-git@localhost's password: <bandit31 password>
    Cloning into 'repo'...
```

### Step 2: Look at the repository
```bash

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX$ cd repo
    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ ls -la
    .git  .gitignore  README.md

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ cat .gitignore
    *.txt
```

Any `.txt` file is ignored by default, which is why a plain `git add key.txt`
won't work.

### Step 3: Create the required file
```bash

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ echo "May I have the password please?" > key.txt
```

### Step 4: Force-add it despite `.gitignore`
```bash

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ git add -f key.txt
```

### Step 5: Set a Git identity (if needed)
```bash

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ git config user.email "you@example.com"
    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ git config user.name "bandit31"
```

### Step 6: Commit and push
```bash

    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ git commit -m "add key.txt"
    bandit31@bandit:/tmp/tmp.XXXXXXXXXX/repo$ git push origin master
```

The push itself triggers a server-side response:
```bash
    Counting objects: ..., done.
    ...
    remote: <bandit32-password>
    To ssh://localhost:...
```

The password for `bandit32` appears in the `remote:` lines of the push output.


## Key Takeaways

- `.gitignore` only affects what Git tracks by default; `git add -f` overrides it.
- A server can run custom logic in response to a push (common in CI/CD and Git
  hooks), and here it's used to gate the password behind a specific file and content.
- Reading the actual task instructions (not just assuming the usual
  "find it in history" pattern) matters, since this level breaks from the
  branch/tag/history pattern of earlier Git levels.
