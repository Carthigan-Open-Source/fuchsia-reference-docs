<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_debug_suspend

## Summary

Suspend access to the debug serial port hardware.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_debug_suspend(zx_handle_t resource);
```

## Description

`zx_debug_suspend()` prevents access to the debug serial port (UART)
hardware until a subsequent call to [`zx_debug_resume()`] is made.  Once
`zx_debug_suspend()` returns successfully, it is safe for the caller to
remove power and/or clocks from the debug serial port hardware if
desired.

Before returning, `zx_debug_suspend()` waits for any in-progress
accesses of the debug serial port to complete and for any output queued
in the hardware to be transmitted, and performs any driver specific
preparation required before the hardware may be powered down.  If the
hardware is unable to make progress (e.g. transmission is stalled by
flow control), this may block indefinitely.  A thread blocked in
`zx_debug_suspend()` may be suspended or killed.

While the debug serial port is suspended:

 - Log messages continue to be recorded in the kernel debuglog.
   They will be emitted to the debug serial port after it has been
   resumed, subject to the capacity of the debuglog.  If the serial
   policy is `ZX_DEBUG_SUSPEND_POLICY_DISCARD` (see
   [`zx_debug_set_suspend_policy()`]), messages which have not been
   emitted to the debug serial port by the time it is suspended, or which
   are recorded while it is suspended, may never be emitted to it (they
   remain available in the debuglog).
 - Calls to [`zx_debug_write()`] block until the port is resumed.  Threads
   blocked in [`zx_debug_write()`] may be suspended or killed.  If the
   suspend policy is `ZX_DEBUG_SUSPEND_POLICY_DISCARD`, calls to
   [`zx_debug_write()`] instead return `ZX_OK` immediately without
   writing to the debug serial port.
 - Calls to [`zx_debug_read()`] return any data which was received prior
   to suspension, and otherwise block until data is available.
 - If the system panics, no output is written to the debug serial port.
   Instead, the system will reboot (even if `kernel.halt-on-panic=true`)
   and the crashlog will note that the debug serial port was suspended at
   the time of the panic.

Unlike [`zx_debug_read()`] and [`zx_debug_write()`],
`zx_debug_suspend()` and [`zx_debug_resume()`] do not depend on the
`kernel.enable-serial-syscalls` kernel command line option.  They are
gated only by *resource*.

## Rights

*resource* must have resource kind `ZX_RSRC_KIND_SYSTEM` with base
`ZX_RSRC_SYSTEM_DEBUG_BASE`.

## Return value

Returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE`  *resource* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *resource* is not a resource handle.

`ZX_ERR_OUT_OF_RANGE`  *resource* is not the debug system resource.

`ZX_ERR_NOT_SUPPORTED`  The system has no debug serial port, or the
kernel has been configured to bypass the debuglog
(`kernel.bypass-debuglog=true`).

`ZX_ERR_BAD_STATE`  The debug serial port is already suspended, or
another call to `zx_debug_suspend()` is in progress.

## See also

 - [`zx_debug_read()`]
 - [`zx_debug_resume()`]
 - [`zx_debug_set_suspend_policy()`]
 - [`zx_debug_write()`]

[`zx_debug_read()`]: debug_read.md
[`zx_debug_resume()`]: debug_resume.md
[`zx_debug_set_suspend_policy()`]: debug_set_suspend_policy.md
[`zx_debug_write()`]: debug_write.md
