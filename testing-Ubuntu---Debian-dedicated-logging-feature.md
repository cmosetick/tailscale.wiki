# Building Tailscale Deb Package with Dedicated Logging

## Overview
Build a custom Tailscale deb package with the new dedicated logging feature from your feature branch, then test it on clean Ubuntu/Debian VMs.

---

## Part 1: Setup Build Environment (in Podman Container)

### 1.1 Create Ubuntu 24.04 Container
```bash
podman run -it --name tailscale-builder docker.io/library/ubuntu:24.04 bash
```

### 1.2 Install Build Dependencies
```bash
apt-get update
apt-get install -y \
  git \
  golang-go \
  make \
  fakeroot \
  dpkg-dev \
  debhelper \
  dh-golang \
  ca-certificates

# Verify Go installation
go version  # Should be Go 1.22+
```

### 1.3 Clone Your Feature Branch
```bash
cd /home/builder
git clone --branch ubuntu-dedicated-logging \
  https://github.com/cmosetick/tailscale.git
cd tailscale
```

### 1.4 Verify Changes
```bash
# Check that all 6 files are present
git status
# Should show:
#   Modified: release/deb/debian.postinst.sh
#   Modified: release/deb/debian.postrm.sh
#   Modified: release/dist/unixpkgs/pkgs.go
#   Untracked: release/deb/tailscaled.rsyslog.conf
#   Untracked: release/deb/tailscaled.tmpfiles
#   Untracked: release/deb/tailscaled.logrotate
```

---

## Part 2: Build the Deb Package

### 2.1 Install Go Dependencies
```bash
cd /home/builder/tailscale
go mod download
```

### 2.2 Build the Package (using Make)
```bash
# Check if Makefile exists for deb builds
ls -la Makefile

# Build deb package
make deb
# Or if using specific target:
# make build-deb
```

**Expected output:** `.deb` file in `./dist/` directory

### 2.3 Verify Package Contents
```bash
# List files included in the deb
dpkg -c dist/tailscale_*.deb | grep -E "(postinst|postrm|rsyslog|tmpfiles|logrotate)"

# Should show:
# -rwxr-xr-x postinst script
# -rwxr-xr-x postrm script
# -rw-r--r-- etc/rsyslog.d/40-tailscaled.conf
# -rw-r--r-- usr/lib/tmpfiles.d/tailscaled.conf
# -rw-r--r-- etc/logrotate.d/tailscaled
```

### 2.4 Extract Built Package
```bash
# Copy deb to accessible location
cp dist/tailscale_*.deb /tmp/tailscale-custom.deb

# Show checksum for verification
sha256sum /tmp/tailscale-custom.deb > /tmp/tailscale-custom.deb.sha256
cat /tmp/tailscale-custom.deb.sha256
```

---

## Part 3: Distribute to Testers

### 3.1 Prepare Package for Distribution
```bash
# From container, save package to host
podman cp tailscale-builder:/tmp/tailscale-custom.deb ./
podman cp tailscale-builder:/tmp/tailscale-custom.deb.sha256 ./

# Create simple test guide (see Part 4 below)
```

### 3.2 Provide to Testers
- Send `tailscale-custom.deb` file
- Send `tailscale-custom.deb.sha256` for verification
- Send testing guide (below)

---

## Part 4: Testing Guide for QA/Testers

### ESTIMATED TIME: 45-50 minutes

**Prerequisites:**
- Clean Ubuntu 20.04 / 22.04 / 24.04 OR Debian 11 / 12 VM
- Internet connectivity
- Root/sudo access
- ~5 GB disk space

---

### Test 1: Package Installation (5 minutes)

```bash
# Verify package integrity
sha256sum -c tailscale-custom.deb.sha256
# Output should say: "tailscale-custom.deb: OK"

# Install package
sudo apt-get update
sudo dpkg -i tailscale-custom.deb

# Check installation succeeded
sudo systemctl status tailscaled
# Should show: Active (running)

# Verify logging directory created
ls -la /var/log/tailscaled/
# Should show:
# drwxr-xr-x  ... syslog adm ... tailscaled.log
```

**PASS CRITERIA:**
- ✅ Package installs without errors
- ✅ `/var/log/tailscaled/` directory exists
- ✅ File owned by `syslog:adm`

---

### Test 2: Login Flow (20 minutes)

```bash
# Check if tailscale CLI is installed
which tailscale

# Start login flow
sudo tailscale up

# Follow the URL prompt:
# 1. Click the link provided
# 2. Log in with your Tailscale account
# 3. Return to terminal
# 4. Press Enter to complete

# Verify connected
sudo tailscale status
# Should show: "Connected" and your machine IP (100.x.x.x)
```

**PASS CRITERIA:**
- ✅ Login completes successfully
- ✅ Machine appears in Tailscale network (`tailscale status`)

---

### Test 3: Dedicated Logging (10 minutes)

```bash
# Check that logs are being written
sudo tail -20 /var/log/tailscaled/tailscaled.log

# Verify logs contain recent entries (within last few minutes)
sudo grep "Connected to" /var/log/tailscaled/tailscaled.log
# Should show at least one entry from login

# Check file permissions (CRITICAL)
ls -l /var/log/tailscaled/tailscaled.log
# Output should be:
# -rw-r----- 1 syslog adm ... /var/log/tailscaled/tailscaled.log

# Test rsyslog is routing correctly
echo "TEST MESSAGE" | sudo systemd-cat -t tailscaled -p info
sleep 2
sudo tail -5 /var/log/tailscaled/tailscaled.log
# Should include the test message

# Verify NO duplicates in main syslog
sudo grep "tailscaled" /var/log/syslog | wc -l
# Should be 0 (no duplicates in main syslog)
```

**PASS CRITERIA:**
- ✅ `/var/log/tailscaled/tailscaled.log` contains recent entries
- ✅ File owned by `syslog:adm` (NOT root:root)
- ✅ Test message appears in dedicated log file
- ✅ No duplicate entries in `/var/log/syslog`

---

### Test 4: Package Upgrade (10 minutes)

```bash
# Verify files persist through package operations
sudo systemctl restart tailscaled
sleep 2

# Check logs still work after restart
sudo tail -5 /var/log/tailscaled/tailscaled.log
# Should show recent entries

# Verify permissions still correct
ls -l /var/log/tailscaled/tailscaled.log
# Should still be: syslog:adm (NOT reset to root:root)

# Test is COMPLETE
echo "All tests passed!"
```

**PASS CRITERIA:**
- ✅ Logs continue after service restart
- ✅ Permissions remain `syslog:adm` (NOT reset to root)

---

### FAILURE TROUBLESHOOTING

**If logs are empty:**
```bash
# Check rsyslog is running
sudo systemctl status rsyslog

# Check rsyslog configuration loaded
sudo rsyslogd -N1
# Output should end with: "End of config validation run. Bye."

# Check for rsyslog errors
sudo journalctl -u rsyslog -n 20
# Look for "action suspended" (permission issue)

# If permission issue, fix with:
sudo chown syslog:adm /var/log/tailscaled/tailscaled.log
sudo systemctl restart rsyslog
```

**If file owned by root:root:**
```bash
# This indicates the permission setup didn't run
# Check postinstall script ran:
sudo systemctl status systemd-tmpfiles
# Should show: Active (exited)

# Manually fix:
sudo chown syslog:adm /var/log/tailscaled/
sudo chown syslog:adm /var/log/tailscaled/tailscaled.log
sudo chmod 0755 /var/log/tailscaled/
sudo chmod 0640 /var/log/tailscaled/tailscaled.log
```

---

### Test Report Template

```
TEST REPORT: Tailscale Dedicated Logging Package
================================================

Tester Name: ________________
Date: ________________
OS: [ ] Ubuntu 20.04  [ ] Ubuntu 22.04  [ ] Ubuntu 24.04  [ ] Debian 11  [ ] Debian 12

Test 1 - Package Installation:        [ ] PASS  [ ] FAIL
Test 2 - Login Flow:                  [ ] PASS  [ ] FAIL
Test 3 - Dedicated Logging:           [ ] PASS  [ ] FAIL
Test 4 - Package Upgrade:             [ ] PASS  [ ] FAIL

Overall Result: [ ] PASS  [ ] FAIL

Issues Encountered:
_______________________________________________________________________________

Additional Notes:
_______________________________________________________________________________
```

---

## Part 5: Cleanup (Container)

```bash
# Exit container
exit

# Remove container
podman rm tailscale-builder

# Remove image if not needed
podman rmi ubuntu:24.04
```

---

## Quick Reference: Build Commands

```bash
# From container, one-liner build:
apt-get update && apt-get install -y git golang-go make fakeroot dpkg-dev debhelper dh-golang ca-certificates && \
cd /home/builder && \
git clone --branch ubuntu-dedicated-logging https://github.com/cmosetick/tailscale.git && \
cd tailscale && \
go mod download && \
make deb && \
cp dist/tailscale_*.deb /tmp/tailscale-custom.deb && \
sha256sum /tmp/tailscale-custom.deb > /tmp/tailscale-custom.deb.sha256
```

---

## Checklist for Distribution

- [ ] Built deb package successfully
- [ ] Package filename: `tailscale-custom.deb`
- [ ] SHA256 checksum file created
- [ ] Testing guide provided to QA
- [ ] At least 2 testers available
- [ ] Different OS versions tested (e.g., Ubuntu 22.04 + Debian 12)
- [ ] All testers report PASS on all 4 tests
- [ ] No "permission denied" issues reported
- [ ] Logs contain expected entries
