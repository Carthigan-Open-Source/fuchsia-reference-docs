<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_debug_set_suspend_policy

## Summary

Set what writers of debug serial port output do while the port is
suspended.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_debug_set_suspend_policy(zx_handle_t resource,
                                        zx_debug_suspend_policy_t policy);
```

## Description

`zx_debug_set_suspend_policy()` sets the suspend policy, which determines
what the writers of debug serial port output that would otherwise
block, namely [`zx_debug_write()`] and the kernel's writer of debuglog
messages, do while the debug serial port is suspended (see
[`zx_debug_suspend()`]).  *policy* must be one of:

 - `ZX_DEBUG_SUSPEND_POLICY_BLOCK`: Writers wait until the port is
   resumed, and their output is then written to it.  This is the
   default.
 - `ZX_DEBUG_SUSPEND_POLICY_DISCARD`: Writers discard their output
   rather than wait.  Calls to [`zx_debug_write()`] return `ZX_OK`
   immediately without writing to the debug serial port.  Log
   messages continue to be recorded in the kernel debuglog (and in the
   persistent debuglog, if any), but messages which have not been emitted
   to the debug serial port by the time it is suspended, or which are
   recorded while it is suspended, may never be emitted to it.  This is
   intended for leaving the debug serial port suspended for an extended
   period while the system is running (e.g. so that its power domain may
   be turned off) without blocking the writers of serial output until it
   is resumed.

The suspend policy may be set at any time, whether or not the debug
serial port is suspended.  It remains in effect until it is set again;
in particular, [`zx_debug_suspend()`] and [`zx_debug_resume()`] do not
change it.  Setting `ZX_DEBUG_SUSPEND_POLICY_DISCARD` while the port is
suspended causes any calls to [`zx_debug_write()`] which are blocked to
return `ZX_OK` without writing to the port.  Setting
`ZX_DEBUG_SUSPEND_POLICY_BLOCK` while the port is suspended causes
subsequent writers to block until it is resumed.

The suspend policy has no effect on output written while the debug serial
port is not suspended.

Like [`zx_debug_suspend()`] and [`zx_debug_resume()`],
`zx_debug_set_suspend_policy()` does not depend on the
`kernel.enable-serial-syscalls` kernel command line option.  It is gated
only by *resource*.

## Rights

*resource* must have resource kind `ZX_RSRC_KIND_SYSTEM` with base
`ZX_RSRC_SYSTEM_DEBUG_BASE`.

## Return value

Returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE`  *resource* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *resource* is not a resource handle.

`ZX_ERR_OUT_OF_RANGE`  *resource* is not the debug system resource.

`ZX_ERR_INVALID_ARGS`  *policy* is not a valid suspend policy.

`ZX_ERR_NOT_SUPPORTED`  The system has no debug serial port, or the
kernel has been configured to bypass the debuglog
(`kernel.bypass-debuglog=true`).

## See also

 - [`zx_debug_resume()`]
 - [`zx_debug_suspend()`]
 - [`zx_debug_write()`]

[`zx_debug_resume()`]: debug_resume.md
[`zx_debug_suspend()`]: debug_suspend.md
[`zx_debug_write()`]: debug_write.md
