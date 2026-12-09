# OverTheWire Bandit: Levels 33 → 34

**Overview**

*Bandit 34 is the final level of the OverTheWire Bandit series.*

Unlike the previous levels, there is no Bandit 35 to compromise. The password obtained from Bandit 33 is therefore the final credential in the Bandit series.

## Tools Used

- **SSH** (`ssh`, `ssh -i`):  logging in, running remote commands, and using private keys
- **Core Unix utilities**: `ls`, `cat`, `file`, `head`, `diff`, `comm`, `grep`, `stat`, `chmod`, `mktemp`
- **Text/encoding tools**: `tr` (ROT13), `xxd` (hexdump reversal)
- **Compression tools**: `gzip`/`gunzip`, `bzip2`/`bunzip2`, `tar`
- **Networking tools**: `nc` (netcat), `openssl s_client`, `nmap`
- **Scripting**: Bash loops (`for`, `seq`), variables, command substitution (`$()`)
- **Git**: `git clone`, `git log`, `git show`, `git branch`, `git tag`, `git add -f`, `git push`
- **Editors**: `vi`/`vim` (including its shell-escape feature), `nano`

## What I Learned

- **Never trust appearances.** File extensions, prompts, and even entire
  shells can be customized or misleading, always verify with tools like `file`
  rather than assuming.

- **Encoding ≠ encryption.** ROT13 and similar transformations provide
  obfuscation, not real security, and are trivially reversible.

- **Automation can be a privilege-escalation path.** Cron jobs and setuid
  binaries that run as another user are powerful but dangerous if they trust
  input (a script, a file owner, a command) that a lower-privileged user can
  influence.

- **Secrets removed from code often aren't actually gone.** Git history,
  branches, and tags can all retain data that no longer appears in the current
  files, a lesson that applies directly to real-world secret leaks in
  version control.

- **Restricted shells have edges.** Pagers (`more`), editors (`vi`), and
  input filters (like an uppercase-only shell) often have features, opening a
  file in an editor, running a subshell, or using non-alphabetic shell syntax
  that can be used to regain a normal shell.
  
- **Small search spaces are brute-forceable.** A 4-digit PIN is only 10,000
  possibilities, trivial to iterate through with a simple loop.

- **Reading other people's code/scripts carefully is a core skill.**
  Understanding what a script does (and doesn't check) was the key to solving
  several levels, rather than any single clever trick.

## Final Notes

Bandit is intentionally designed to build these skills incrementally, starting
from basic Linux navigation and working up through networking, scripting,
privilege escalation, and version control. Completing Level 33 marks the end
of the wargame.