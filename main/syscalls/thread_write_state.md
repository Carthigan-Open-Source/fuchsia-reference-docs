<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_thread_write_state

## Summary

Write one aspect of thread state.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_thread_write_state(zx_handle_t handle,
                                  uint32_t kind,
                                  const void* buffer,
                                  size_t buffer_size);
```

## Description

`zx_thread_write_state()` writes one aspect of state of the thread. The thread
state may only be written when the thread is halted for an exception or the
thread is suspended.

When the target thread is suspended via [`zx_job_suspend()`] and reports
`ZX_THREAD_STATE_SUSPENDED`, `zx_thread_write_state()` may block until
the target's register state can be accessed. The wait has no deadline,
ends once the target thread runs without depending on progress by any
other userspace task, and is interrupted if the calling thread is
killed. Accessing state may interrupt a blocked wait on the target
thread, which then restarts transparently on resume. If all covering
suspend tokens close or the target thread terminates while waiting,
`zx_thread_write_state()` returns `ZX_ERR_BAD_STATE`.

The thread state is highly processor specific. See the structures in
zircon/syscalls/debug.h for the contents of the structures on each platform.

To use the `zx_thread_write_state()` function with the `ZX_THREAD_STATE_DEBUG_REGS`
flag, you must specify `kernel.enable-debugging-syscalls=true` on the kernel command line.
Otherwise, the function returns `ZX_ERR_NOT_SUPPORTED`.

## STATES

See [`zx_thread_read_state()`] for the list of available states
and their corresponding values.

### ZX_THREAD_STATE_DEBUG_REGS

#### ARM

ARM has a variable amount of debug breakpoints and watchpoints. For this
architecture, `zx_thread_state_debug_regs_t` is big enough to hold the maximum
amount of breakpoints possible. But in most cases a given CPU implementation
holds a lesser amount, meaning that the upper values beyond the limit are not
used.

The kernel will write all the available registers in the hardware independent of
the given breakpoint/watchpoint count value. This means that all the correct
state must be set for the call.

You can get the current state of the registers by calling
[`zx_thread_read_state()`](thread_read_state.md#zx_thread_state_debug_regs).

#### ARM Debug Hardware Debug Registers

ARM debug registers are highly configurable via their DBGBCR<n> registers.
However, Zircon limits that functionality to _Unlinked Address Matching_ HW
breakpoints. This means that HW breakpoints will only issue exceptions upon
exception on the given address in the corresponding DBGBVR register.

Because of this, all the values within DBGBCR will be ignored except for the E
bit, which is used to determine whether that particular breakpoint is activated
or not. Said in another way, in order to activate a HW breakpoint, all that is
needed is to set the correct address in DBGBVR and write 1 to DBGBCR.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_THREAD` and have `ZX_RIGHT_WRITE`.

## Return value

`zx_thread_write_state()` returns `ZX_OK` on success.
In the event of failure, a negative error value is returned.

## Errors

`ZX_ERR_BAD_HANDLE`  *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *handle* is not that of a thread.

`ZX_ERR_ACCESS_DENIED`  *handle* lacks `ZX_RIGHT_WRITE`.

`ZX_ERR_INVALID_ARGS`  *kind* is not valid, *buffer* is an invalid pointer,
*buffer_size* doesn't match the size of the structure expected for *kind* or
the given values to set are not valid.

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory.
There is no good way for userspace to handle this (unlikely) error.
In a future build this error will no longer occur.

`ZX_ERR_BAD_STATE`  The thread is not stopped at a point where state
is available, or all covering suspend tokens closed or the thread
terminated while waiting to access state.

`ZX_ERR_NOT_SUPPORTED`  *kind* is not supported.
This can happen, for example, when trying to read a register set that
is not supported by the hardware the program is currently running on,
or when using the `ZX_THREAD_STATE_DEBUG_REGS` kind without specifying
`kernel.enable-debugging-syscalls=true` on the kernel command line.

#### ARM

`ZX_ERR_INVALID_ARGS`   If the address provided to a DBGBVR register is not
valid (ie. not addressable from userspace). Also if any value is set for a HW
breakpoint beyond the number provided by the platform (see above for
information about retrieving that number), or if `ZX_THREAD_STATE_ARM64_SVE`
has a non-monotonic `ffr` mask (its bits must form a contiguous sequence of
1s starting from bit 0).

## See also

 - [`zx_job_suspend()`]
 - [`zx_thread_read_state()`]

[`zx_job_suspend()`]: job_suspend.md
[`zx_thread_read_state()`]: thread_read_state.md
