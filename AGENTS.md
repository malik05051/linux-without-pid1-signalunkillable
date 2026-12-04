# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository. Read this
before making changes. For the hands-on command reference — git, building an Arch
package, and testing in a VM — see [`docs/manual-workflow.md`](docs/manual-workflow.md).

## What this repository is

This is a **fork of the Linux kernel** maintained for experimentation and learning,
**not for production use**. It tracks upstream but carries one deliberate functional
change from mainline:

> **PID 1 (the global init process) is no longer protected from fatal signals.**
> A userspace `kill -9 1` (or `SIGSTOP`) now reaches init like any ordinary process.

### Where that change lives

| File | Function | Change |
|------|----------|--------|
| `kernel/signal.c` | `sig_task_ignored()` | The `is_global_init()` guard that dropped `SIGKILL`/`SIGSTOP` aimed at global init was removed. |
| `kernel/fork.c` | `copy_process()` | `p->signal->flags |= SIGNAL_UNKILLABLE;` was removed, so the child reaper is no longer tagged unkillable. |

**Consequence you must keep in mind:** once something actually reaps PID 1, the kernel
panics (`Attempted to kill init! exitcode=0x...`). Any test that boots this kernel can
take the guest down. Never boot it on a machine whose uptime matters — use a
disposable VM, and snapshot before first boot.

Do **not** re-add the PID 1 protection unless a task explicitly asks for it.

## Golden rules

1. **Never commit or push directly to `master`.** All work happens on a feature branch
   and lands via a pull request into `master`.
2. **One logical change per commit.** Keep the diff minimal and localized; don't
   reformat or "clean up" unrelated code.
3. **Match the surrounding code.** The kernel uses tabs (8-column), K&R braces, and the
   conventions of the file/subsystem you're editing. Run `scripts/checkpatch.pl` on your
   diff before committing (see below).
4. **Never put a model name, tool name, or assistant identifier** in commit messages,
   code comments, PR titles/bodies, or any file committed to the repo.
5. **Don't invent upstream history.** If a feature branch's PR was already merged, start
   fresh from `master` for follow-up work rather than stacking onto merged history.

## Branch & commit conventions

- **Default branch:** `master`.
- **Feature branches:** descriptive, lowercase, slash-separated (e.g.
  `claude/<topic>`, `fix/<area>`). Create with
  `git checkout -B <branch> origin/master`.
- **Commit subject:** imperative mood with a subsystem prefix, e.g.
  `kernel: make PID 1 killable ...`, `signal: ...`, `fork: ...`. Keep it ≤ ~72 chars.
- **Commit body:** wrap at ~72 cols; explain *why*, not just *what*. Reference the
  mechanism you changed.
- **Push:** `git push -u origin <branch>` (retry with backoff on transient network
  errors). Open a PR into `master`; do not self-merge unless asked.

## Verifying a change before you commit

Run the repo's own fast checks — don't push speculatively:

```bash
# Style/correctness of your diff (staged or vs a base):
./scripts/checkpatch.pl --git HEAD~1..HEAD        # or: --strict -f <file>

# Does it compile? Build at least the files you touched, ideally the kernel:
make -j"$(nproc)"                                  # full build
# For a signal.c/fork.c change you can scope-build the objects:
make -j"$(nproc)" kernel/signal.o kernel/fork.o
```

A build that turns red in CI costs a cycle and reviewer trust. Reproduce green locally first.

## Building & packaging (Arch Linux)

Short version — full walkthrough in [`docs/manual-workflow.md`](docs/manual-workflow.md):

- **Build from source (any distro):** start from the running kernel's config
  (`zcat /proc/config.gz > .config && make olddefconfig`), **set a unique
  `CONFIG_LOCALVERSION`** so you don't clobber the stock kernel, then
  `make -j"$(nproc)"`.
- **Produce a redistributable Arch package:** `make pacman-pkg` → a
  `*.pkg.tar.zst` you install elsewhere with `pacman -U`. This runs the initramfs and
  bootloader hooks automatically on install.
- **Build deps (Arch):** `base-devel bc cpio kmod libelf perl tar xz xmlto`
  (plus `rust rust-bindgen` and a validated `make rustavailable` if building Rust
  features such as the DRM-panic QR screen).

## Testing in a VM (QEMU/KVM + libvirt)

Because this kernel can panic on `kill -9 1`, validate in a throwaway guest:

- Keep the **stock kernel as a fallback** boot entry; snapshot the VM first.
- To observe a panic: use a **serial console** (`console=ttyS0,115200`,
  `virsh console`), and/or add a **pvpanic** device (`<panic model="isa"/>`) with
  `<on_crash>preserve</on_crash>` so `virsh domstate <dom> --reason` reports
  `crashed (panicked)`.
- For the graphical **DRM Panic** screen (`CONFIG_DRM_PANIC`, QR via `CONFIG_RUST`):
  the video device must be **`virtio` or `bochs`** — QXL has no DRM panic handler.

## GitHub operations in this environment

- Use **`gh api` (REST) only**. `gh` porcelain (`gh pr`, `gh issue`, `gh repo view`,
  …) and GraphQL are not available here.
- CI status: `gh api repos/{owner}/{repo}/commits/{sha}/check-runs`.
- Review threads / auto-merge / draft state:
  `gh api repos/{owner}/{repo}/pulls/{n}/ccr/...`.
- Do not use `gh` to work around a denied action — ask instead.

## Scope boundaries

- This repo is **only** `malik05051/linux-without-pid1-signalunkillable`. Don't reach
  into or assume other repos.
- Prefer the smallest change that satisfies the task. If something looks worth fixing
  but is out of scope, note it rather than bundling it in.
