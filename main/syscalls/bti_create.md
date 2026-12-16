<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_bti_create

## Summary

Create a new bus transaction initiator.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_bti_create(zx_handle_t iommu,
                          uint32_t options,
                          uint64_t bti_id,
                          zx_handle_t* out);
```

## Description

`zx_bti_create()` creates a new [bus transaction initiator](/docs/reference/kernel_objects/bus_transaction_initiator.md)
given a handle to an IOMMU and a hardware transaction identifier for a device
downstream of that IOMMU.

*options* must be 0 (reserved for future definition of creation flags).

For `ZX_IOMMU_TYPE_ARM_SMMU`, *bti_id* encodes a StreamID and mask where a set mask bit
means "do not compare": on SMMUv2, `(mask << 16) | id` (each field at most 15 bits and
bounded by the hardware's StreamID width, with any bit outside returning
`ZX_ERR_INVALID_ARGS`); on SMMUv3, `(mask << 32) | id` (each field bounded by the
hardware's StreamID width capped at 16 bits, with at most 6 set mask bits - at most 64
streams - beyond which `zx_bti_create()` returns `ZX_ERR_NOT_SUPPORTED`).

Upon success a handle for the new BTI is returned.  This handle will have rights
`ZX_RIGHT_READ`, `ZX_RIGHT_WRITE`, `ZX_RIGHT_MAP`, `ZX_RIGHT_INSPECT`,
`ZX_RIGHT_DUPLICATE`, and `ZX_RIGHT_TRANSFER`.

## Rights

*iommu* must be of type `ZX_OBJ_TYPE_IOMMU` and have `ZX_RIGHT_OP_CHILDREN`.

## Return value

`zx_bti_create()` returns `ZX_OK` and a handle to the new BTI
(via *out*) on success.  In the event of failure, a negative error value
is returned.

## Errors

`ZX_ERR_BAD_HANDLE`  *iommu* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *iommu* is not an iommu handle.

`ZX_ERR_ACCESS_DENIED`  *iommu* handle does not have sufficient privileges.

`ZX_ERR_INVALID_ARGS`  *bti_id* is invalid on the given IOMMU,
*out* is an invalid pointer, or *options* is non-zero.

`ZX_ERR_ALREADY_EXISTS`  For `ZX_IOMMU_TYPE_ARM_SMMU`, a stream ID of
*bti_id* belongs to an existing BTI on this IOMMU (including one whose
handles have all been closed but which still has pinned or quarantined
PMTs), or to a stream left running by the bootloader and adopted by the
kernel.

`ZX_ERR_NO_RESOURCES`  For `ZX_IOMMU_TYPE_ARM_SMMU`, no free stream match
register group or context bank (SMMUv2), or no free context descriptor
(SMMUv3 in enforced mode).

`ZX_ERR_NOT_SUPPORTED`  For `ZX_IOMMU_TYPE_ARM_SMMU` on SMMUv3, the mask
in *bti_id* names more than 64 streams.

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory.
There is no good way for userspace to handle this (unlikely) error.
In a future build this error will no longer occur.

## See also

 - [`zx_bti_pin()`]
 - [`zx_bti_release_quarantine()`]
 - [`zx_pmt_unpin()`]

[`zx_bti_pin()`]: bti_pin.md
[`zx_bti_release_quarantine()`]: bti_release_quarantine.md
[`zx_pmt_unpin()`]: pmt_unpin.md
