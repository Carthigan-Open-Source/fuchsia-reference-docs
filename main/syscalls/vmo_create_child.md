<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_vmo_create_child

## SUMMARY

Create a child of a VM Object.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_vmo_create_child(zx_handle_t handle,
                                uint32_t options,
                                uint64_t offset,
                                uint64_t size,
                                zx_handle_t* out);
```

## Description

`zx_vmo_create_child()` creates a new [virtual memory
object](/docs/reference/kernel_objects/vm_object.md) (VMO) a child of an existing vmo. The behavior
of the semantics depends on the type of the child.

One handle is returned on success, representing an object with the requested
size.

*options* must contain exactly one of the following flags to specify the
child type:

- `ZX_VMO_CHILD_SNAPSHOT` - Create a child that behaves as if an eager copy is performed. When a
write occurs, both the parent and child perform a lazy copy. Lazy copying allows both the child and
the parent to diverge from each other. Any reads from ranges outside of the parent VMO's size
contain zeros, and writes allocate new zero filled pages. Creates an immutable VMO when created with
`ZX_VMO_CHILD_NO_WRITE` and not `ZX_VMO_CHILD_RESIZABLE`.
This flag is not supported for VMOs with pinned regions, VMOs created with or descended from
[`zx_vmo_create_physical()`] or [`zx_vmo_create_contiguous()`], pager-backed VMOs or their
descendants, slice or discardable VMOs, or VMOs with a non-cached mapping policy.
For information on VMO syscall interactions with children, see [Notes](#notes).

- `ZX_VMO_CHILD_SNAPSHOT_AT_LEAST_ON_WRITE` - Create a child that behaves with at least copy on
write semantics. Any write operation on the child brings in a copy of the page from the parent,
after which its contents may diverge from the parent. Until a page is written to, and copied, reads
are permitted, although not guaranteed, to return changing values if the parent performs writes.
This flag is not supported for VMOs created with or descended from [`zx_vmo_create_physical()`] or
[`zx_vmo_create_contiguous()`], discardable VMOs, or VMOs with a non-cached mapping policy.
For information on VMO syscall interactions with children, see [Notes](#notes).

- `ZX_VMO_CHILD_SNAPSHOT_MODIFIED` - Create a child that behaves as though an eager copy was
performed on any pages in the parent not backed by a pager, i.e. pages that have been modified by a
child of a pager-backed VMO. Pager-backed pages will have at least copy-on-write semantics.
This flag is not supported for VMOs created with or descended from [`zx_vmo_create_physical()`] or
[`zx_vmo_create_contiguous()`], VMOs containing pinned pages, discardable VMOs, or VMOs with a
non-cached mapping policy. This flag is also not supported for any VMOs created with
`SNAPSHOT_AT_LEAST_ON_WRITE` that have non-slice children or are not the child of a pager-backed
VMO.
For information on VMO syscall interactions with children, see [Notes](#notes).

- `ZX_VMO_CHILD_REFERENCE` - Create a reference to the VMO. All operations on the reference VMO
behave as if they were done on the parent. A reference always spans the entirety of the parent, and
*offset* and *size* are required to be 0. This is useful for cases where the user wants to keep
track of outstanding references to a VMO, by using the `ZX_VMO_ZERO_CHILDREN` signal. Refer to
[Notes](#notes) for more details on this signal.
This flag is not supported for VMOs created with or descended from [`zx_vmo_create_physical()`] or
[`zx_vmo_create_contiguous()`], slice or discardable VMOs, or VMOs with a non-cached mapping
policy.

- `ZX_VMO_CHILD_SLICE` - Create a slice that has direct read/write access into
a section of the parent. A slice differs from a reference by allowing access to only a subrange
of the parent VMO and is supported on any non-resizable, non-discardable VMO, including VMOs
created with [`zx_vmo_create_physical()`] or [`zx_vmo_create_contiguous()`] and their
descendants, as well as VMOs with any cache policy. The slice inherits the parent's cache
policy, which cannot be changed on the parent while the slice exists or on the slice at any
time.

In addition, *options* can contain zero or more of the following flags to
further specify the child's behavior:

- `ZX_VMO_CHILD_RESIZABLE` - Create a resizable child VMO. This is incompatible with
                               `ZX_VMO_CHILD_SLICE`. This is compatible with
                               `ZX_VMO_CHILD_REFERENCE` only when the parent handle
                               has `ZX_RIGHT_RESIZE`.

- `ZX_VMO_CHILD_NO_WRITE` - Create a child that cannot be written to. This is incompatible with
                              `ZX_VMO_CHILD_RESIZABLE`.

*offset* must be page aligned.

*offset* + *size* may not exceed the range of a 64bit unsigned value.

Both offset and size may start or extend beyond the original VMO's size.

The size of the VMO will be rounded up to the next page size boundary.

The content size of the VMO will be initialized to the given (unrounded) size.
Use [`zx_object_get_property()`] with `ZX_PROP_VMO_CONTENT_SIZE` to read the
content size of the VMO. Use [`zx_object_set_property()`] with
`ZX_PROP_VMO_CONTENT_SIZE` to set the content size of the VMO without
actually resizing the VMO.

By default the rights of the child handle will be the same as the
original with a few exceptions. See [`zx_vmo_create()`] for a
discussion of the details of each right.

If *options* includes `ZX_VMO_CHILD_RESIZABLE` then `ZX_RIGHT_RESIZE` will be added.

For `ZX_VMO_CHILD_REFERENCE`, the `ZX_VMO_CHILD_RESIZABLE` option controls whether the parent
VMO may be resized using the reference handle returned in *out*. The reference will see a resize on
the parent VMO if the parent VMO was resizable, regardless of the presence of
`ZX_VMO_CHILD_RESIZABLE`. However `ZX_VMO_CHILD_RESIZABLE` is only supported if the parent VMO
was resizable, i.e. it is not possible to create a resizable reference of a non-resizable VMO.

In all cases if `ZX_VMO_NO_WRITE` is set then `ZX_RIGHT_WRITE` will be removed.

If *options* is `ZX_VMO_CHILD_SNAPSHOT`, `ZX_VMO_CHILD_SNAPSHOT_AT_LEAST_ON_WRITE` or
`ZX_VMO_CHILD_SNAPSHOT_MODIFIED` and `ZX_VMO_CHILD_NO_WRITE` is not set then `ZX_RIGHT_WRITE` will
be added and `ZX_RIGHT_EXECUTE` will be removed.

## Notes

Creating a child VMO causes the existing (source) VMO `ZX_VMO_ZERO_CHILDREN` signal
to become inactive. Only when the last child is destroyed and no mappings
of those child into address spaces exist, will `ZX_VMO_ZERO_CHILDREN` become
active again.

Non-slice child vmos will interact with the VMO syscalls in the following ways:

- The COMMIT mode of [`zx_vmo_op_range()`] on a child will commit pages into the child that
  have the same content as its parent's corresponding pages. If those pages are supplied by a
  pager, this operation will also commit those pages in the parent. Otherwise, if those pages
  are not committed in the parent, zero-filled pages will be committed directly into
  child, without affecting the parent.
- The DECOMMIT mode of [`zx_vmo_op_range()`] is not supported.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_VMO` and have `ZX_RIGHT_DUPLICATE` and have `ZX_RIGHT_READ`.

## Return value

`zx_vmo_create_child()` returns `ZX_OK` on success. In the event
of failure, a negative error value is returned.

## Errors

`ZX_ERR_BAD_TYPE`  Input handle is not a VMO.

`ZX_ERR_ACCESS_DENIED`  Input handle does not have sufficient rights.

`ZX_ERR_INVALID_ARGS`  *out* is an invalid pointer or NULL, *offset* is not page aligned,
*offset* or *size* is invalid for the requested child type (for example, non-zero for
`ZX_VMO_CHILD_REFERENCE` or out of bounds for `ZX_VMO_CHILD_SLICE`), or *options* contains
an invalid or incompatible combination of flags (for example, creating a
`ZX_VMO_CHILD_SNAPSHOT*` child of a contiguous VMO).

`ZX_ERR_OUT_OF_RANGE`  *offset* + *size* is too large.

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory.
There is no good way for userspace to handle this (unlikely) error.
In a future build this error will no longer occur.

`ZX_ERR_BAD_STATE`  A child could not be created because of the parent VMO's current state
(for example, the VMO has pinned pages, or a non-slice child was requested on a VMO with a
non-cached mapping policy).

`ZX_ERR_NOT_SUPPORTED`  The requested child type is not supported for this parent VMO (for
example, the parent is a discardable VMO, a resizable VMO with `ZX_VMO_CHILD_SLICE`, or a
physical, contiguous, or slice VMO with `ZX_VMO_CHILD_REFERENCE`).

## See also

 - [`zx_vmar_map()`]
 - [`zx_vmo_create()`]
 - [`zx_vmo_get_size()`]
 - [`zx_vmo_op_range()`]
 - [`zx_vmo_read()`]
 - [`zx_vmo_set_size()`]
 - [`zx_vmo_write()`]

[`zx_object_get_property()`]: object_get_property.md
[`zx_object_set_property()`]: object_set_property.md
[`zx_pager_create_vmo()`]: pager_create_vmo.md
[`zx_vmar_map()`]: vmar_map.md
[`zx_vmo_create()`]: vmo_create.md
[`zx_vmo_create_contiguous()`]: vmo_create_contiguous.md
[`zx_vmo_create_physical()`]: vmo_create_physical.md
[`zx_vmo_get_size()`]: vmo_get_size.md
[`zx_vmo_op_range()`]: vmo_op_range.md
[`zx_vmo_read()`]: vmo_read.md
[`zx_vmo_set_size()`]: vmo_set_size.md
[`zx_vmo_write()`]: vmo_write.md
