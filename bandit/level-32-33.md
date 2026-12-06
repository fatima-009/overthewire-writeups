# OverTheWire Bandit: Level 32 → Level 33

## Challenge Description

> After all this git stuff, it's time for another escape. Good luck!

**Goal:** Log in as `bandit32`, land in a shell that uppercases everything you
type, and find a way to run a normal lowercase command anyway.

**Connection:**

    ssh bandit32@bandit.labs.overthewire.org -p 2220

## Concepts Involved

- **Custom "uppercase shell"**: a restricted shell (similar in spirit to
  `showtext` from Level 25 → 26) that converts any input into uppercase before
  treating it as a command, so a command like `cat` becomes `CAT`, which doesn't exist.
- **Bash special characters bypass case conversion**: shell metacharacters like
  `$`, `(`, `)` are not letters, so they are not affected by an uppercase filter.
- **Command substitution `$()`**: runs a command and inserts its output; since
  it uses symbols rather than letters for the substitution itself, the inner
  command can still be typed in lowercase.

## Solution

### Step 1: Log in and observe the shell
```bash

    $ ssh bandit32@bandit.labs.overthewire.org -p 2220
    ...
    TERM ENVIRONMENT VARIABLE NOT FOUND. DEFAULTING TO 'VT100'
    ...
    $$ WELCOME TO THE UPPERCASE SHELL $$
    >>
```

Anything typed appears to be uppercased, and typing a normal lowercase command
like `ls` fails because the shell actually runs `LS` (which doesn't exist):
```bash

    >> ls
    LS: COMMAND NOT FOUND
```
### Step 2: Use `$()` to smuggle in a lowercase command

The uppercasing happens to whatever we type as a whole, but a subshell started
with `$()` executes its contents through Bash normally, without being
filtered the same way, because the filtering only affects the literal
characters it sees at the top level in a way that doesn't block the special
`$()` syntax itself:

    >> $(bash)

This spawns an interactive Bash shell. After running it, commands can be typed
normally (lowercase), without being mangled:
```bash

    bandit33@bandit:~$ whoami
    bandit33
```

### Step 3: Read the password
```bash
    bandit33@bandit:~$ cat /etc/bandit_pass/bandit33
    <bandit33-password>
```

## Key Takeaways

- Filters that transform input (like forcing uppercase) often only touch
  alphabetic characters, leaving shell syntax like `$()`, `` ` ` ``, or
  redirection operators untouched.
- Command substitution (`$(...)`) is a common and powerful way to run a
  command "inside" another context, including bypassing naive text filters.
- Restricted/custom shells in Bandit consistently have an escape hatch rooted
  in how Bash itself parses special characters versus plain text.