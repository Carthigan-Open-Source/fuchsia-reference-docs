<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_job_suspend

## Summary

Suspend a job and all tasks in its subtree.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_job_suspend(zx_handle_t handle, zx_handle_t* token);
```

## Description

`zx_job_suspend()` suspends execution of every process and thread in the
job subtree rooted at *handle*, including child jobs and any processes,
threads, or child jobs created in the subtree while the returned suspend
token remains open. Newly created threads in a suspended job subtree
enter suspension before executing any user-mode or restricted-mode
instructions.

On success, a handle to a suspend token object
(`ZX_OBJ_TYPE_SUSPEND_TOKEN`) with `ZX_DEFAULT_SUSPEND_TOKEN_RIGHTS` is
returned via *token*. Multiple suspend tokens may be open on the same
job or on nested jobs at once; each task in the subtree remains
suspended as long as at least one covering suspend token remains open.

Once quiescent, started non-exception threads in the job match
[`zx_task_suspend()`]'s observable state: they assert
`ZX_THREAD_SUSPENDED` (clearing `ZX_THREAD_RUNNING`), report
`ZX_THREAD_STATE_SUSPENDED` via [`zx_object_get_info()`]
(`ZX_INFO_THREAD`), and support [`zx_thread_read_state()`] and
[`zx_thread_write_state()`].

Threads blocked in safe interruptible user-facing waits (such as
blocking syscalls and user-mode page faults) may be suspended in place
without interrupting their wait. Running threads, runnable threads, and
threads in non-suspendable kernel operations (such as in-flight
syscalls, uninterruptible internal kernel lock waits, or kernel-mode
page faults) finish their current kernel path and suspend before
executing any user-mode or restricted-mode instructions. If an in-place
suspended thread's wait completes while suspended, the wait completes
normally and the thread remains suspended before executing any
user-mode or restricted-mode instructions, without flickering
`ZX_THREAD_SUSPENDED` or `ZX_JOB_SUSPENDED`.

[`zx_thread_read_state()`] and [`zx_thread_write_state()`] observe and
modify architectural state consistent with a thread suspended at a
user-mode boundary, and any state written via
[`zx_thread_write_state()`] takes effect on resume without an
in-progress blocking syscall overwriting registers or user out-pointers.
Accessing an in-place suspended thread's state may therefore interrupt
its blocked wait so the syscall retries on resume. Under
`zx_job_suspend()`, calling [`zx_thread_read_state()`] or
[`zx_thread_write_state()`] on a thread reporting
`ZX_THREAD_STATE_SUSPENDED` may block without a deadline until the
target's register state can be accessed; the wait ends once the target
thread runs, does not depend on progress by any other userspace task,
returns `ZX_ERR_BAD_STATE` if all covering suspend tokens close or the
target terminates while waiting, and is interrupted if the caller is
killed. `zx_job_suspend()` and [`zx_task_suspend()`] tokens compose in
any attach and close order: attaching [`zx_task_suspend()`] to a
process or thread inside a suspended job interrupts any in-place waits
on that target without transiently clearing `ZX_THREAD_SUSPENDED` or
`ZX_JOB_SUSPENDED`.

Suspension is asynchronous: affected threads may still be running when
`zx_job_suspend()` returns. Callers can wait on `ZX_JOB_SUSPENDED` to
observe when every thread in the subtree has reached a quiescent state.
Because threads executing in-flight syscalls or kernel-mode page faults
do not count as quiescent until they finish, any pager or other
userspace service that kernel-mode work by threads in the suspended job
depends on (such as a pager backing VMOs touched by syscalls or
usercopy, or serving [`zx_vmo_op_range()`] `ZX_VMO_OP_COMMIT` on
pager-backed VMOs) must run outside the suspended job; otherwise the job
may never become quiescent and `ZX_JOB_SUSPENDED` may never assert.

Invoking [`zx_task_kill()`] on a suspended job, or on any task in its
subtree, terminates the task promptly without transiently deasserting
`ZX_JOB_SUSPENDED`.

A calling thread cannot suspend any job whose subtree contains the
calling process (including the root job), because it would never receive
the suspend token and would be unable to resume execution.

## RESUMING

To allow the job subtree to resume, close the suspend token handle.
Threads still suspended in place in their wait whose architectural state
was not accessed (and not covered by another suspend token) resume
waiting in place (`ZX_THREAD_RUNNING` and `ZX_THREAD_STATE_BLOCKED_*`
are restored) without waking or retrying their syscall; other suspended
threads (not covered by another suspend token) are unblocked. The order
in which tasks resume is unspecified. Resuming is asynchronous, so
threads may not yet be running when [`zx_handle_close()`] returns.

## SIGNALS AND EXCEPTIONS

Started non-exception threads in a suspended job assert
`ZX_THREAD_SUSPENDED` (clearing `ZX_THREAD_RUNNING`) once quiescent;
[`zx_object_get_info()`] (`ZX_INFO_THREAD`) likewise reports
`ZX_THREAD_STATE_SUSPENDED`. Unstarted threads (`ZX_THREAD_STATE_NEW`),
threads blocked in an exception (`ZX_THREAD_STATE_BLOCKED_EXCEPTION`),
and terminating or dead threads retain the same signals and states as
under [`zx_task_suspend()`].

A job asserts `ZX_JOB_SUSPENDED` while at least one `zx_job_suspend()`
token covers the job (opened on the job itself or an ancestor job, with
its suspension applied across the job's subtree) and every thread in its
subtree is quiescent: created (`zx_thread_create`) but not yet started
(`ZX_THREAD_STATE_NEW`), suspended (`ZX_THREAD_STATE_SUSPENDED`),
blocked in an exception (`ZX_THREAD_STATE_BLOCKED_EXCEPTION`), or
terminating in kernel mode or dead. An empty job asserts
`ZX_JOB_SUSPENDED` once suspended. Closing the last covering
`zx_job_suspend()` token clears `ZX_JOB_SUSPENDED` on that job and on
every descendant job not covered by another token before
[`zx_handle_close()`] returns (including during handle cleanup when the
holding process dies). If a job terminates (`ZX_JOB_TERMINATED`) while a
covering token remains open, `ZX_JOB_SUSPENDED` remains asserted until
the last covering token closes.

The `ZX_EXCP_PROCESS_STARTING` and `ZX_EXCP_THREAD_STARTING` debug
exceptions are still sent when tasks start while suspended.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_JOB` and have `ZX_RIGHT_WRITE` and
`ZX_RIGHT_ENUMERATE`.

## Return value

`zx_job_suspend()` returns `ZX_OK` and a handle to the suspend token
(via *token*) on success. In the event of failure, a negative error
value is returned.

## Errors

`ZX_ERR_BAD_HANDLE`  *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *handle* is not a `ZX_OBJ_TYPE_JOB` handle.

`ZX_ERR_ACCESS_DENIED`  *handle* lacks `ZX_RIGHT_WRITE` or
`ZX_RIGHT_ENUMERATE`, or *handle* refers to a job whose subtree contains
the calling process (which is always true of the root job).

`ZX_ERR_INVALID_ARGS`  *token* is an invalid user pointer.

`ZX_ERR_BAD_STATE`  The target job is dying or dead.

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory.

## See also

 - [`zx_handle_close()`]
 - [`zx_job_create()`]
 - [`zx_object_get_info()`]
 - [`zx_process_create()`]
 - [`zx_process_start()`]
 - [`zx_task_kill()`]
 - [`zx_task_suspend()`]
 - [`zx_thread_read_state()`]
 - [`zx_thread_start()`]
 - [`zx_thread_write_state()`]
 - [`zx_vmo_op_range()`]

[`zx_handle_close()`]: handle_close.md
[`zx_job_create()`]: job_create.md
[`zx_object_get_info()`]: object_get_info.md
[`zx_process_create()`]: process_create.md
[`zx_process_start()`]: process_start.md
[`zx_task_kill()`]: task_kill.md
[`zx_task_suspend()`]: task_suspend.md
[`zx_thread_read_state()`]: thread_read_state.md
[`zx_thread_start()`]: thread_start.md
[`zx_thread_write_state()`]: thread_write_state.md
[`zx_vmo_op_range()`]: vmo_op_range.md
