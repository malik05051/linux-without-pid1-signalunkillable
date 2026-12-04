# Manual workflow guide

Hands-on reference for driving this fork **by hand** — the git workflow, building and
packaging the kernel on Arch Linux, testing it in a QEMU/KVM VM, and controlling CI and
pull requests manually. For the rules and conventions, see [`../AGENTS.md`](../AGENTS.md).

> **This kernel makes PID 1 killable.** `kill -9 1` panics the machine. Everything below
> that boots the kernel assumes a disposable VM with the stock kernel kept as a fallback.

---

## 1. Repository control (git)

### Clone and branch

```bash
# Full history (large):
git clone https://github.com/malik05051/linux-without-pid1-signalunkillable.git
cd linux

# Faster, if you only need the tip:
git clone --depth 1 https://github.com/malik05051/linux-without-pid1-signalunkillable.git
```

The default branch is **`master`**. Never commit to it directly. Start every change on a
feature branch cut from the latest master:

```bash
git fetch origin
git checkout -B <branch> origin/master      # e.g. fix/foo, claude/<topic>
```

If your branch's PR was **already merged**, don't stack new commits on the merged history —
restart the branch from master and push the follow-up as a new PR:

```bash
git fetch origin master
git checkout -B <same-branch> origin/master
```

### Commit

```bash
git add <files>
git commit               # editor opens; write a kernel-style message
```

Message shape:

```
<subsystem>: <imperative summary ≤ ~72 chars>

Body wrapped at ~72 columns. Explain *why* the change is needed and what
mechanism it touches, not just what changed.
```

### Push (with retry on flaky networks)

```bash
for i in 1 2 3 4; do
  git push -u origin <branch> && break || sleep $((2**i))
done
```

### Keep a branch current / resolve conflicts

```bash
git fetch origin
git merge origin/master          # merge (keeps collaborators' checkouts valid)
# regenerate any generated/lockfiles with the project's tooling, never by hand
```

Do **not** rebase or force-push a branch other people may have checked out.

---

## 2. Manual GitHub / CI / PR control

This environment exposes GitHub through **`gh api` (REST) only** — no `gh pr`/`gh issue`
porcelain, no GraphQL. Set the repo once:

```bash
OWNER=malik05051 REPO=linux-without-pid1-signalunkillable
```

### Open a pull request

```bash
gh api repos/$OWNER/$REPO/pulls -f title="<title>" \
  -f head="<branch>" -f base="master" -f body="<description>"
```

### Inspect PRs and CI

```bash
# List open PRs
gh api "repos/$OWNER/$REPO/pulls?state=open"

# A PR's head SHA
gh api repos/$OWNER/$REPO/pulls/<n> --jq .head.sha

# CI check-runs for that commit
gh api repos/$OWNER/$REPO/commits/<sha>/check-runs \
  --jq '.check_runs[] | {name, status, conclusion}'

# Logs for a failing job (Actions)
gh api repos/$OWNER/$REPO/actions/runs/<run_id>/jobs
```

### Review threads, auto-merge, draft state

These live under the `ccr/` sub-resource:

```bash
gh api repos/$OWNER/$REPO/pulls/<n>/ccr/review_threads
gh api -X POST repos/$OWNER/$REPO/pulls/<n>/ccr/comments/<comment_id>/resolve
gh api -X POST repos/$OWNER/$REPO/pulls/<n>/ccr/comments/<comment_id>/unresolve
```

### Merge

```bash
gh api -X PUT repos/$OWNER/$REPO/pulls/<n>/merge -f merge_method=merge
```

---

## 3. Building the kernel (Arch Linux)

### Install build dependencies

```bash
sudo pacman -S --needed base-devel bc cpio kmod libelf perl tar xz xmlto
# Only if building Rust-backed features (e.g. the DRM-panic QR screen):
sudo pacman -S --needed rust rust-bindgen
```

Build as your normal user, **not** root, from inside the kernel tree.

### Configure

Start from the running kernel's config and accept defaults for new options:

```bash
zcat /proc/config.gz > .config
make olddefconfig
```

**Always** set a unique local version so you don't overwrite the stock kernel:

```bash
./scripts/config --set-str CONFIG_LOCALVERSION "-exp1"
./scripts/config --disable CONFIG_LOCALVERSION_AUTO
```

### Compile

```bash
make -j"$(nproc)"
```

### Install manually (on the build machine)

```bash
sudo make modules_install
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-linux-exp1
sudo mkinitcpio -k /boot/vmlinuz-linux-exp1 -g /boot/initramfs-linux-exp1.img
# Then add a bootloader entry:
sudo grub-mkconfig -o /boot/grub/grub.cfg       # GRUB
# or create /boot/loader/entries/exp1.conf for systemd-boot
```

---

## 4. Packaging for another machine (`make pacman-pkg`)

Produce a self-contained Arch package instead of copying files by hand:

```bash
make pacman-pkg
# Optionally name/version it:
make pacman-pkg PACMAN_PKGBASE=linux-exp1 KBUILD_BUILD_VERSION=1

# Find the result:
find ~ -maxdepth 2 -name '*.pkg.tar.zst' -newermt '-1 hour'
```

Copy the `*.pkg.tar.zst` to the target (same architecture, e.g. `x86_64`) and install:

```bash
sudo pacman -U linux-exp1-*-x86_64.pkg.tar.zst
```

The package drops the image + modules and fires the pacman hooks that build the initramfs
and update the bootloader. The target needs `mkinitcpio` and a bootloader (standard on
Arch). Reboot and select the new kernel.

---

## 5. Testing & observing a panic (QEMU/KVM + libvirt)

Edit the domain with `virsh edit "<domain>"`.

### Secure Boot caveat

A self-compiled kernel is **unsigned**. If the VM has Secure Boot enforcing
(`<loader ... secure="yes"/>`, `<feature name="secure-boot" enabled="yes"/>`), OVMF will
refuse to load it. Either disable Secure Boot for the test VM (use the non-`.secboot`
OVMF `*_CODE.4m.fd`, set `smm` off) or sign the kernel with `sbctl` and enrolled keys.

### Detecting the panic from the host

Pick any combination:

**Serial console** — see the panic text live. Guest cmdline:
`console=ttyS0,115200 console=tty0`; domain XML needs a `<serial>`/`<console>`. Then:

```bash
virsh console "<domain>"
```

**Serial-to-file** — capture it without watching:

```xml
<serial type='file'>
  <source path='/var/log/libvirt/qemu/<domain>-serial.log'/>
  <target port='0'/>
</serial>
```
```bash
grep -i panic /var/log/libvirt/qemu/<domain>-serial.log
```

**pvpanic device** — unambiguous host-side state:

```xml
<on_crash>preserve</on_crash>
<devices>
  <panic model="isa"/>     <!-- or model="pvpanic" (PCI) on q35 -->
</devices>
```
```bash
virsh domstate "<domain>" --reason     # -> crashed (panicked)
virsh event   "<domain>" --event crashed
```

With `on_crash=preserve` the VM freezes instead of being destroyed, so you can inspect it
and the last framebuffer frame stays on screen. Re-run with
`virsh destroy "<domain>" && virsh start "<domain>"`.

### The DRM Panic screen (graphical, with QR code)

To get the blue panic screen with a QR code:

- Kernel config: `CONFIG_DRM_PANIC=y`, `CONFIG_DRM_PANIC_SCREEN="qr_code"`,
  `CONFIG_DRM_PANIC_SCREEN_QR_CODE=y` (**requires `CONFIG_RUST=y`** — run
  `make rustavailable` until it passes), and the renderer driver built in
  (`CONFIG_DRM_BOCHS` or `CONFIG_DRM_VIRTIO_GPU`).
- VM video device must be **`<model type="bochs"/>`** or **`<model type="virtio"/>`**.
  **QXL has no DRM panic handler** and will never render it.
- Watch the **graphical** display (virt-viewer/SPICE), not the serial console. Use
  `on_crash=preserve` so the screen stays frozen; if the screen doesn't appear with
  pvpanic present, temporarily remove the `<panic>` device so nothing interrupts the
  guest before it draws.

### Run the test

```bash
sudo kill -9 1
```

Expected: `Attempted to kill init! exitcode=0x00000009` (SIGKILL = 9) on the console, and
`crashed (panicked)` host-side — proof the signal reached PID 1 instead of being ignored.

---

## 6. Quick reference

| Task | Command |
|------|---------|
| New branch from master | `git checkout -B <branch> origin/master` |
| Style-check a diff | `./scripts/checkpatch.pl --git HEAD~1..HEAD` |
| Full build | `make -j"$(nproc)"` |
| Arch package | `make pacman-pkg` |
| Install package | `sudo pacman -U *.pkg.tar.zst` |
| CI status | `gh api repos/$OWNER/$REPO/commits/<sha>/check-runs` |
| Panic state | `virsh domstate "<domain>" --reason` |
