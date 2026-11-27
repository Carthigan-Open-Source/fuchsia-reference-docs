<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_ktrace_read

## Summary

Read FXT kernel trace records from the kernel trace buffers.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_ktrace_read(zx_handle_t handle,
                           void* data,
                           uint32_t offset,
                           size_t data_size,
                           size_t* actual);
```

## Description

`zx_ktrace_read()` consumes pending Fuchsia Trace Format (FXT) records
from the kernel's per-CPU trace ring buffers into *data* and writes the
number of bytes copied to *actual*.

If *data* is `NULL`, no trace records are consumed and *actual* is set
to the total byte capacity required to read all per-CPU buffers (or `0`
when kernel tracing is disabled via `ktrace.bufsize=0`).

If *data* is non-`NULL`, *data_size* must be at most `UINT32_MAX`. If
per-CPU trace buffers have not yet been allocated, `0` is written to
*actual* and `ZX_OK` is returned. Otherwise, *data_size* must be at
least the total capacity reported by calling `zx_ktrace_read()` with
`data = NULL`.

*offset* is ignored.

If a copy into *data* fails after bytes have already been consumed from
an earlier CPU's ring buffer, `zx_ktrace_read()` returns `ZX_OK` with
*actual* set to the bytes copied prior to the failure so consumed
records are not lost (assuming *actual* is writable).

## Rights

*handle* must have resource kind `ZX_RSRC_KIND_SYSTEM` with base
`ZX_RSRC_SYSTEM_TRACING_BASE`.

## Return value

`zx_ktrace_read()` returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE` *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE` *handle* is not a resource handle, or is not of kind
`ZX_RSRC_KIND_SYSTEM`.

`ZX_ERR_OUT_OF_RANGE` *handle* does not cover
`ZX_RSRC_SYSTEM_TRACING_BASE`.

`ZX_ERR_INVALID_ARGS` *data* is non-`NULL` and *data_size* exceeds
`UINT32_MAX`, or trace buffers are allocated and *data_size* is smaller
than the total per-CPU buffer capacity, or *data* is an invalid user
pointer and no bytes were consumed from an earlier CPU buffer, or
*actual* is an invalid user pointer (any consumed records are
discarded).

## See also

 - [`zx_ktrace_control()`]

[`zx_ktrace_control()`]: ktrace_control.md
