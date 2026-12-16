<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_vmo_set_stream_size

## SUMMARY

Resize a the stream of a VMO object.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_vmo_set_stream_size(zx_handle_t handle, uint64_t size);
```

## Description

`zx_vmo_set_stream_size()` changes the stream size of a [virtual memory
object](/docs/reference/kernel_objects/vm_object.md) (VMO).

Unlike the VMO size, stream size will not be rounded up to the next page size boundary, so the
stream size will not necessarily be page-aligned. It is possible to change the stream size on a
non-resizable VMO. The VMO size can not be changed using this function, [`zx_vmo_set_size()`] can be
used to change the size of the VMO.

When the stream size is increased, the range from the original (smaller) stream size and the end of
the VMO is zeroed.

When the stream size is reduced, the range between the new (smaller) stream size and the end of the
VMO is zeroed.

If there is any existing data in the VMO within these ranges, it will be overwritten by this
operation.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_VMO` and have `ZX_RIGHT_WRITE`

## Return value

`zx_vmo_set_stream_size()` returns `ZX_OK` on success. In the event
of failure, a negative error value is returned.

## Errors

`ZX_ERR_BAD_HANDLE`  *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *handle* is not a VMO handle.

`ZX_ERR_ACCESS_DENIED`  *handle* does not have the `ZX_RIGHT_WRITE` right.

`ZX_ERR_OUT_OF_RANGE`  Requested size is too large, or stream size is greater than VMO size.

`ZX_ERR_NO_MEMORY`  Failure due to lack of system memory.

`ZX_ERR_NOT_SUPPORTED` VMO is physical or contiguous.

## See also

 - [`zx_vmo_create()`]
 - [`zx_vmo_get_size()`]
 - [`zx_vmo_get_stream_size()`]
 - [`zx_vmo_set_size()`]
 - [`zx_vmo_op_range()`]
 - [`zx_vmo_read()`]
 - [`zx_vmo_write()`]

[`zx_vmo_create()`]: vmo_create.md
[`zx_vmo_get_size()`]: vmo_get_size.md
[`zx_vmo_get_stream_size()`]: vmo_get_size.md
[`zx_vmo_set_size()`]: vmo_set_size.md
[`zx_vmo_op_range()`]: vmo_op_range.md
[`zx_vmo_read()`]: vmo_read.md
[`zx_vmo_write()`]: vmo_write.md
