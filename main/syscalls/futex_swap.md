<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_futex_swap

## Summary

Wake one thread waiting on a futex and atomically wait on another futex.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_futex_swap(const zx_futex_t* wake_ptr,
                          const zx_futex_t* wait_ptr,
                          zx_futex_t current_value,
                          zx_handle_t new_futex_owner,
                          zx_instant_mono_t deadline);
```

## Description

`zx_futex_swap()` combines [`zx_futex_wake()`] and [`zx_futex_wait()`] into a single
system call. It is semantically equivalent to calling `zx_futex_wake(wake_ptr, 1)`
followed by `zx_futex_wait(wait_ptr, current_value, new_futex_owner, deadline)` with
no additional guarantees, except that *wake_ptr* and *wait_ptr* must be distinct and
errors validating arguments or reading *wait_ptr* return without performing the wake
(see `Errors`).

If *wait_ptr* does not contain *current_value*, the wake on *wake_ptr* still occurs
and the call returns `ZX_ERR_BAD_STATE` without blocking.

This system call should be used in place of `zx_futex_wake()`/`zx_futex_wait()`
sequences to minimize context switching overhead and enable kernel scheduling
optimizations that cannot be done with separate calls.

## SPURIOUS WAKEUPS

See `SPURIOUS WAKEUPS` in [`zx_futex_wait()`].

## OWNERSHIP

As in [`zx_futex_wake()`], *wake_ptr*'s owner is set to nothing. As in [`zx_futex_wait()`],
a blocking call sets *wait_ptr*'s owner to *new_futex_owner* (or to nothing if
*new_futex_owner* is `ZX_HANDLE_INVALID`). See `OWNERSHIP` in [`zx_futex_wait()`] and
*Ownership and Priority Inheritance* in [futex objects] for details.

## Rights

None.

## Return value

`zx_futex_swap()` returns `ZX_OK` on success.

## Errors

`ZX_ERR_INVALID_ARGS`  One of the following is true:

+ Either *wake_ptr* or *wait_ptr* is not a valid userspace pointer.
+ Either *wake_ptr* or *wait_ptr* is not aligned to a `sizeof(zx_futex_t)` boundary.
+ *wake_ptr* is the same futex as *wait_ptr* (after stripping address tags).
+ *new_futex_owner* is the calling thread.
+ *new_futex_owner* is currently a member of the waiters for *wait_ptr*.
+ *new_futex_owner* has not been started yet.
+ *new_futex_owner* does not share a futex context with the calling thread.

The *new_futex_owner* conditions above only apply if *current_value* matches the value at
*wait_ptr*.

`ZX_ERR_BAD_HANDLE`  *new_futex_owner* is not `ZX_HANDLE_INVALID`, and not a valid handle
AND *current_value* matches the value at *wait_ptr*. In this case, `ZX_POL_BAD_HANDLE`
job policy is also enforced.

`ZX_ERR_WRONG_TYPE`  *new_futex_owner* is a valid handle, but is not a handle to a thread
AND *current_value* matches the value at *wait_ptr*.

`ZX_ERR_BAD_STATE`  *current_value* does not match the value at *wait_ptr* (the wake on
*wake_ptr* was still performed).

`ZX_ERR_TIMED_OUT`  The thread was not woken before *deadline* passed.
The wake on *wake_ptr* was still performed.

`ZX_ERR_NOT_FOUND`  *wait_ptr* is not mapped.

`ZX_ERR_ACCESS_DENIED`  *wait_ptr* is mapped without read permission.

Only `ZX_ERR_BAD_STATE` and `ZX_ERR_TIMED_OUT` are returned after the wake on *wake_ptr*;
other errors are returned without performing it. If the calling thread is suspended after
the wake, the call resumes only the wait on *wait_ptr*, so errors from that wait (as for
[`zx_futex_wait()`]) may then be returned after the wake.

## See also

 - [futex objects]
 - [timer slack]
 - [`zx_futex_requeue()`]
 - [`zx_futex_wait()`]
 - [`zx_futex_wake()`]
 - [`zx_futex_wake_single_owner()`]

[futex objects]: /docs/reference/kernel_objects/futex.md
[timer slack]: /docs/concepts/kernel/timer_slack.md
[`zx_futex_requeue()`]: futex_requeue.md
[`zx_futex_wait()`]: futex_wait.md
[`zx_futex_wake()`]: futex_wake.md
[`zx_futex_wake_single_owner()`]: futex_wake_single_owner.md
