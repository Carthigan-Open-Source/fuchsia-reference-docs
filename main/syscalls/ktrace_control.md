<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_ktrace_control

## Summary

Start, stop, or rewind kernel tracing.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_ktrace_control(zx_handle_t handle,
                              uint32_t action,
                              uint32_t options,
                              void* ptr);
```

## Description

`zx_ktrace_control()` controls the kernel's per-CPU FXT trace buffers
according to *action* (defined in `<lib/zircon-internal/ktrace.h>`):

- `KTRACE_ACTION_START`: Allocates per-CPU trace buffers if not yet
  allocated, enables trace writes, emits initial FXT metadata records
  (magic number, initialization, interned strings, and live CPU,
  process, and thread kernel-object records) if tracing was stopped,
  and sets the enabled category bitmask to *options* (or
  `KTRACE_GRP_ALL` when *options* is `0`). If tracing is already
  active, updates the enabled category bitmask without re-emitting
  startup metadata.
- `KTRACE_ACTION_STOP`: Disables all trace categories and writes,
  synchronizes across all online CPUs, and emits any pending
  dropped-record statistics events into each per-CPU buffer.
- `KTRACE_ACTION_REWIND`: Disables all trace categories and writes,
  synchronizes across all online CPUs, drains all unread bytes from
  each per-CPU buffer, and resets dropped-record statistics without
  emitting drop-stats events.

*ptr* is ignored.

## Rights

*handle* must have resource kind `ZX_RSRC_KIND_SYSTEM` with base
`ZX_RSRC_SYSTEM_TRACING_BASE`.

## Return value

`zx_ktrace_control()` returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE` *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE` *handle* is not a resource handle, or is not of kind
`ZX_RSRC_KIND_SYSTEM`.

`ZX_ERR_OUT_OF_RANGE` *handle* does not cover
`ZX_RSRC_SYSTEM_TRACING_BASE`.

`ZX_ERR_INVALID_ARGS` *action* is not a recognized `KTRACE_ACTION_*`
value.

`ZX_ERR_NO_MEMORY` *action* is `KTRACE_ACTION_START` and kernel tracing
is disabled (`ktrace.bufsize=0`) or per-CPU buffer allocation failed.

## See also

 - [`zx_ktrace_read()`]

[`zx_ktrace_read()`]: ktrace_read.md
