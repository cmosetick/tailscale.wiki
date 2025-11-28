# Tailscale Commit Message Guide for Dedicated Logging PR

## Important: Tailscale is STRICT about commit messages

Tailscale follows **Go language / Linux kernel style** commit messages. They do NOT use Conventional Commits.

Reference: https://github.com/tailscale/tailscale/blob/main/docs/commit-messages.md

---

## Commit Message vs PR Description: What Goes Where?

### Commit Message (Git History - Permanent Record)
What goes in the actual `git commit -s` message:
- ✅ **WHY** the change was needed (the bug or problem being solved)
- ✅ **WHAT** files were modified/created and why
- ✅ **HOW** the solution works (technical overview)
- ✅ Summary of the approach used
- ✅ Issue reference (`Fixes #NNNN`)
- ❌ Testing instructions
- ❌ Screenshots or detailed examples
- ❌ Links to documentation
- ❌ PR-specific information

### PR Description (GitHub - Discussion/Context)
What goes in the GitHub PR body (from PULL_REQUEST_TEMPLATE.md):
- ✅ **Testing details** - What was tested, how to reproduce
- ✅ **Links to external resources** - Documentation, references
- ✅ **Screenshots or examples** - Visual demonstrations
- ✅ **Integration points** - How this works with other systems
- ✅ **Compatibility information** - Tested on what OS versions
- ✅ **Installation instructions** - For reviewers to test
- ✅ **Benefits and impact** - User-facing improvements
- ✅ **Related issues** - Other issues this affects
- ❌ Duplication of commit message (just reference it)

**KEY PRINCIPLE:** Commit message is for **future developers reading git history**.  

PR description is for **current reviewers deciding whether to merge**.

---

## Detailed Breakdown: What Content Goes Where

### Example 1: The Critical Bug Fix Discovery

**In Commit Message:**
```
This change solves a critical issue discovered during real-world testing:
when the Tailscale package upgrades or logrotate runs, the log file
ownership resets to root:root, causing rsyslog to silently fail writing
logs with "action suspended" errors visible only in journalctl.
```

**In PR Description:**
```
## Critical Discovery: File Ownership Issue

**Testing revealed:** During testing across package upgrades (v1.90.x),
logs would become empty after upgrade. Investigation found:
- Log file exists: `/var/log/tailscaled/tailscaled.log`
- File owned by `root:root` instead of `syslog:adm`
- rsyslog fails silently with "action suspended" errors
- User sees no obvious errors - file just stays empty
- Problem recurs with each logrotate run or package upgrade

**How we fixed it:** systemd-tmpfiles.d configuration enforces persistent
correct permissions across all operations.
```

**Why the split:**
- Commit message: Technical explanation for future git archaeology
- PR description: Context showing the problem was discovered and how it manifested during testing

---

### Example 2: Testing Information

**In Commit Message:**
```
This change has been verified to work correctly on Ubuntu 20.04, 22.04,
24.04 and Debian 11, 12 systems.
```

**In PR Description:**
```
## Testing

This configuration has been tested on:
- ✅ Ubuntu 20.04 LTS
- ✅ Ubuntu 22.04 LTS (tested on pc-host, November 21-27, 2025)
- ✅ Ubuntu 24.04 LTS
- ✅ Debian 11 (Bullseye)
- ✅ Debian 12 (Bookworm)

**Testing included:**
- ✅ Initial setup and configuration
- ✅ Log forwarding from journald to file
- ✅ Logrotate behavior and file recreation
- ✅ Behavior across Tailscale package upgrades (v1.90.x)
- ✅ Recovery from broken state

See build-tailscale-deb-instructions.md for detailed test steps.
```

**Why the split:**
- Commit message: Brief statement that testing was done
- PR description: Detailed test plan, OS versions, and what specifically was tested

---

### Example 3: How the Solution Works

**In Commit Message (SHORT):**
```
The solution uses a three-layer approach:
1. systemd-tmpfiles.d to enforce correct permissions across reboots
   and package upgrades
2. rsyslog configuration to route tailscaled messages to dedicated file
3. logrotate with correct ownership in create directive to ensure files
   are recreated with syslog:adm ownership
```

**In PR Description (DETAILED):**
```
## Logging Flow

```
   ┌─────────────────────────────┐
   │ tailscaled process          │
   │ (outputs to systemd journal)│
   └──────────────┬──────────────┘
                  │
                  ▼
   ┌─────────────────────────────────────┐
   │ systemd-journald                    │
   │ (ForwardToSyslog=yes via postinst)  │
   └──────────────┬──────────────────────┘
                  │
                  ▼
   ...etc...
```

## Proposed Solution

Enable journald → rsyslog forwarding automatically on package install.
Configure rsyslog to filter tailscaled messages to dedicated log file.
Use systemd-tmpfiles.d to enforce persistent correct file permissions.
...etc...
```

**Why the split:**
- Commit message: Technical summary of the approach
- PR description: Visual diagram and detailed explanation for reviewers to understand implementation

---

### Example 4: Integration and Benefits

**NOT in Commit Message** (it's not relevant to future code archaeology)

**IN PR Description:**
```
## Integration with Log Aggregation

The standardized syslog format output integrates seamlessly with:
- **ELK Stack** (Elasticsearch, Logstash, Kibana)
- **Splunk**
- **Datadog**
- **CloudWatch** (via syslog forwarders)
- **Papertrail**
- **Any syslog-compatible centralized logging system**

## Benefits

✅ **Automatic** - Logging setup happens automatically on package install
✅ **Enterprise-ready** - Compatible with log aggregation systems
...etc...
```

**Why:**
- This context helps reviewers understand the value/impact
- Not needed in commit message (doesn't affect future code changes)

---

## Your Commit Structure

You likely need **3 commits** (one per main change), or possibly **1 commit** if kept small.

### Option A: Single Commit (Recommended for this PR)

**When:** All changes are logically related (package-based logging setup)

```
release/deb: add tailscaled dedicated file logging

Add automatic file-based logging for tailscaled on Ubuntu/Debian via
the package postinstall/postremove scripts. Logs are written to
/var/log/tailscaled/tailscaled.log with correct ownership (syslog:adm)
maintained by systemd-tmpfiles.d and logrotate configurations.

This enables enterprise log aggregation integration (ELK, Splunk, etc.)
while solving a critical issue where package upgrades reset log file
ownership to root:root, breaking rsyslog silently.

Changes include:
- release/deb/debian.postinst.sh: setup logging infrastructure
- release/deb/debian.postrm.sh: cleanup on package removal
- release/deb/tailscaled.rsyslog.conf: route tailscaled messages to file
- release/deb/tailscaled.tmpfiles: maintain persistent file permissions
- release/deb/tailscaled.logrotate: daily rotation with ownership guarantee
- release/dist/unixpkgs/pkgs.go: include config files in deb package

Fixes #NNNN

Signed-off-by: Your Name <your.email@example.com>
```

**Why this works:** All changes are part of one feature (dedicated logging in deb package).

---

### Option B: Multiple Commits (If you want to split changes)

If you prefer to separate concerns, create commits like this:

#### Commit 1: Configuration Files
```
release/deb: add tailscaled logging configuration files

Add three new configuration files for dedicated file-based logging:

- tailscaled.rsyslog.conf: routes tailscaled messages to dedicated log file
- tailscaled.tmpfiles: systemd-tmpfiles.d config ensuring persistent
  permissions across reboots and package upgrades
- tailscaled.logrotate: logrotate config with critical syslog:adm ownership
  in create directive to prevent silent logging failure

Updates #NNNN

Signed-off-by: Your Name <your.email@example.com>
```

#### Commit 2: Build System
```
release/dist: include tailscaled logging configs in deb package

Update pkgs.go to include three new configuration files in the Debian
package build:
- /usr/lib/tmpfiles.d/tailscaled.conf
- /etc/rsyslog.d/40-tailscaled.conf
- /etc/logrotate.d/tailscaled

Updates #NNNN

Signed-off-by: Your Name <your.email@example.com>
```

#### Commit 3: Package Scripts
```
release/deb: add logging setup to package postinstall/postremove

Add logging infrastructure setup to postinstall script:
- Create /var/log/tailscaled directory with correct ownership (syslog:adm)
- Enable systemd journald ForwardToSyslog option
- Reload rsyslog to apply routing configuration

Add cleanup to postremove script to remove logging artifacts when
package is purged.

Fixes #NNNN

Signed-off-by: Your Name <your.email@example.com>
```

---

## RULES: MUST FOLLOW EXACTLY

### Subject Line (First line)
- ✅ **Format:** `<package>: <imperative verb> <short description>`
- ✅ **Package prefix:** `release/deb` or `release/dist` (NOT `feat:` or `fix:`)
- ✅ **Imperative verb:** "add", "implement", "update", "fix" (NOT "adds", "added", "adding")
- ✅ **Lowercase after colon:** `release/deb: add` (NOT `release/deb: Add`)
- ✅ **No trailing period:** `release/deb: add logging` (NOT `release/deb: add logging.`)
- ✅ **Under 76 characters:** Keep it short!
- ❌ **No trailing period**
- ❌ **No capitalized verb**
- ❌ **No past tense** (fixed, added, implemented)
- ❌ **No "-ing" verbs** (adding, fixing, implementing)

### Body
- ✅ **Blank line after subject**
- ✅ **Wrap to ~76 characters** (or longer for necessary content)
- ✅ **Explain the WHY, not just the WHAT**
- ✅ **Mention the critical bug fix:** File ownership reset issue
- ✅ **Use `Fixes` or `Updates`** (not `Close`, `Resolves`, `Closes`)
- ✅ **Blank line before issue reference**
- ✅ **Include `Signed-off-by` line** (required for public repo)

### Issue Reference
- ✅ Use `Fixes #NNNN` (if this completely resolves the issue)
- ✅ Use `Updates #NNNN` (if progress toward fix, not complete)
- ❌ Don't use `Close #NNNN` or `Resolves #NNNN` (Tailscale doesn't use these)

### Sign-off
- ✅ **Required:** `Signed-off-by: Your Name <your.email@example.com>`
- ✅ **Use:** `git commit -s` to add automatically

---

## EXAMPLE: Your Actual Commit Message

### GOOD ✅

```
release/deb: add tailscaled dedicated file logging

Add automatic file-based logging for tailscaled on Ubuntu/Debian via
the package postinstall and postremove scripts. Logs are written to
/var/log/tailscaled/tailscaled.log with correct ownership (syslog:adm)
maintained across reboots and package upgrades via systemd-tmpfiles.d
and logrotate configurations.

This enables enterprise log aggregation integration (ELK, Splunk,
Datadog, etc.) and solves a critical bug discovered in real-world
testing: package upgrades and logrotate operations reset log file
ownership to root:root, causing rsyslog to silently fail writing logs
with no visible error to the user.

New files:
- release/deb/tailscaled.rsyslog.conf: routes tailscaled messages
- release/deb/tailscaled.tmpfiles: ensures persistent permissions
- release/deb/tailscaled.logrotate: daily rotation with ownership

Modified files:
- release/deb/debian.postinst.sh: setup infrastructure on install
- release/deb/debian.postrm.sh: cleanup on package removal
- release/dist/unixpkgs/pkgs.go: include config files in package

Fixes #NNNN

Signed-off-by: Your Name <your.email@example.com>
```

### BAD ❌ (Common Mistakes)

```
feat: add dedicated logging ❌
# WRONG: Uses Conventional Commits style (Tailscale doesn't use this)

release/deb: Adding logging to tailscaled ❌
# WRONG: "-ing" verb not allowed

release/deb: added logging for tailscaled ❌
# WRONG: Past tense, not imperative

release/deb: add logging to tailscaled. ❌
# WRONG: Trailing period

release/deb: Add logging for tailscaled ❌
# WRONG: Capitalized verb

Add dedicated logging for tailscaled ❌
# WRONG: Missing package prefix

release/deb: add logging
Fixes #123 ❌
# WRONG: "Fixes" should not be on subject line

release/deb: add logging

(no body explanation) ❌
# WRONG: No explanation of what/why

release/deb: add logging

Closes #123 ❌
# WRONG: Should use "Fixes" or "Updates", not "Closes"
```

---

## How to Commit Properly

### Step 1: Stage all files
```bash
cd /home/chris/src/github.com/cmosetick/tailscale
git add release/deb/debian.postinst.sh
git add release/deb/debian.postrm.sh
git add release/deb/tailscaled.rsyslog.conf
git add release/deb/tailscaled.tmpfiles
git add release/deb/tailscaled.logrotate
git add release/dist/unixpkgs/pkgs.go
```

### Step 2: Commit with proper message
```bash
git commit -s
```

This opens your editor. Write the message exactly as shown above.

**OR** (using heredoc from template):

```bash
git commit -s -m "$(cat <<'EOF'
release/deb: add tailscaled dedicated file logging

Add automatic file-based logging for tailscaled on Ubuntu/Debian via
the package postinstall and postremove scripts. Logs are written to
/var/log/tailscaled/tailscaled.log with correct ownership (syslog:adm)
maintained across reboots and package upgrades via systemd-tmpfiles.d
and logrotate configurations.

This enables enterprise log aggregation integration (ELK, Splunk,
Datadog, etc.) and solves a critical bug: package upgrades and logrotate
reset log file ownership to root:root, causing rsyslog to silently fail.

Files added:
- release/deb/tailscaled.rsyslog.conf
- release/deb/tailscaled.tmpfiles
- release/deb/tailscaled.logrotate

Files modified:
- release/deb/debian.postinst.sh
- release/deb/debian.postrm.sh
- release/dist/unixpkgs/pkgs.go

Fixes #NNNN
EOF
)"
```

### Step 3: Verify
```bash
git log -1 --format=fuller
# Check:
# - Correct format
# - Signed-off-by present
# - No trailing period
# - Imperative verb
```

---

## Key Differences from Other Projects

| Aspect | Tailscale | Others |
|--------|-----------|--------|
| Style | Go/Linux kernel | Conventional Commits |
| Verb form | Imperative (add, fix) | Various (feat, fix) |
| Subject prefix | Package name | Type (feat:, fix:) |
| Issue link | `Fixes #NNN` | `Closes #NNN` |
| Sign-off | **Required** | Optional |
| Capitalization | Lowercase after colon | Varies |
| Markdown links | Not used | Common |

---

---

## Quick Reference: Commit Message vs PR Description

| Content | Commit Message | PR Description |
|---------|---|---|
| **WHY change needed** | ✅ Yes | ✅ Yes (more detail) |
| **WHAT files changed** | ✅ Brief | ✅ Detailed |
| **HOW solution works** | ✅ Summary | ✅ With diagrams |
| **Testing done** | ⚠️ Brief mention | ✅ Detailed steps |
| **OS versions tested** | ❌ No | ✅ Yes |
| **How to test/reproduce** | ❌ No | ✅ Yes |
| **Links to external docs** | ❌ No | ✅ Yes |
| **Screenshots/examples** | ❌ No | ✅ Yes |
| **Benefits & impact** | ❌ No | ✅ Yes |
| **Integration examples** | ❌ No | ✅ Yes |
| **Issue reference** | ✅ Required | ⚠️ Optional (if in commit) |
| **Sign-off line** | ✅ Required | ❌ No |

**RULE OF THUMB:** If future developers won't need it to understand the code change in 3 years, it goes in PR description, not commit message.

---

## Checklist Before Committing

### Git Commit Message Checklist
- [ ] Subject line starts with `release/deb:` or `release/dist:`
- [ ] Subject line uses imperative verb (add, implement, fix)
- [ ] Subject line is lowercase after colon
- [ ] Subject line has NO trailing period
- [ ] Subject line is under 76 characters
- [ ] Body has blank line after subject
- [ ] Body explains WHY this change (the problem being solved)
- [ ] Body mentions the critical bug fix (ownership reset issue)
- [ ] Body briefly explains HOW the solution works
- [ ] Body lists modified/created files (briefly)
- [ ] Issue reference uses `Fixes` or `Updates` (not `Closes`)
- [ ] Blank line before issue reference
- [ ] `Signed-off-by` line present (from `git commit -s`)
- [ ] No "-ing" verbs in subject
- [ ] No past tense verbs in subject
- [ ] Wrapped to ~76 characters

### PR Description Checklist (from PULL_REQUEST_TEMPLATE.md)
- [ ] Summary clearly states what this PR does
- [ ] Problem statement explains current behavior and limitations
- [ ] Solution approach is clearly described
- [ ] Testing details show what was tested and on which OS versions
- [ ] Critical Discovery section explains the file ownership bug
- [ ] Benefits section lists advantages for users
- [ ] Compatibility/breaking changes are documented
- [ ] Integration examples show real-world usage
- [ ] Links to building/testing instructions included
- [ ] References related issues if applicable

---

## References

- Official Tailscale guide: https://github.com/tailscale/tailscale/blob/main/docs/commit-messages.md
- Go project style: https://go.dev/doc/contribute#commit_messages
- Linux kernel style: https://www.kernel.org/doc/html/v4.10/process/submitting-patches.html#describe-your-changes
