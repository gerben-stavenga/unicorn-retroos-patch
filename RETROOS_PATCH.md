# unicorn-engine-sys 2.1.5 — RetroOS patch

This is the published `unicorn-engine-sys` 2.1.5 source with a small patch to
`qemu/accel/tcg/cpu-exec.c`, used by the RetroOS arch-interp backend (a software
x86 CPU that runs ring-3 guest code, including 16/32-bit DPMI clients).

The `UC_HOOK_INTR` callback only receives the bare exception **vector**, but
QEMU's core already computes two facts it then drops at the Unicorn boundary.
The patch surfaces them through the existing 32-bit callback argument (x86 only):

* **bit 8** — `env->exception_is_int`: distinguishes a software `int n` from the
  CPU exception of the same vector (so a host can return a clean SoftInt vs
  Exception without inspecting guest opcodes).
* **bits 16..31** — `env->error_code`: the fault error code (e.g. the faulting
  selector for `#GP`/`#NP`) that a DPMI host needs to demand-load the right
  not-present segment.

It also resets `env->old_exception` after the hook (Unicorn delivers via the
hook instead of `do_interrupt`, which is where QEMU normally resets it — so two
consecutive guest faults wrongly combined into a spurious `#DF`).

Bits 0..7 (the vector) are unchanged, so non-x86 targets and existing consumers
are unaffected.
