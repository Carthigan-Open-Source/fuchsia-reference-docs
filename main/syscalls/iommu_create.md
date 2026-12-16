<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_iommu_create

## Summary

Create a new IOMMU object in the kernel.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_iommu_create(zx_handle_t resource,
                            uint32_t type,
                            const void* desc,
                            size_t desc_size,
                            zx_handle_t* out);
```

## Description

`zx_iommu_create()` creates a new object in the kernel representing an IOMMU device.

The value of *type* determines the interpretation of *desc*.  See below for
details about the values of *type*.

Upon success, a handle for the new IOMMU is returned.  This handle will have rights
`ZX_RIGHT_DUPLICATE`, `ZX_RIGHT_TRANSFER`, `ZX_RIGHT_INSPECT`, `ZX_RIGHT_WRITE`, and
`ZX_RIGHT_OP_CHILDREN`.

### *type* = `ZX_IOMMU_TYPE_STUB`

This type represents a no-op IOMMU.  It provides no hardware-level protections
against unauthorized access to memory.  It does allow pinning of physical memory
pages, to prevent the reuse of a page until the driver using the page says it is
done with it.

*desc* must be a valid pointer to a value of type `zx_iommu_desc_stub_t`.
*desc_size* must be `sizeof(zx_iommu_desc_stub_t)`.

### *type* = `ZX_IOMMU_TYPE_ARM_SMMU`

On `arm64` systems, this type represents an ARM SMMU (SMMUv2 or SMMUv3) hardware
instance registered with the kernel via the boot ZBI. If the matching SMMU
instance (or SMMU support globally) is disabled via kernel boot options, a stub
IOMMU is returned instead.

*desc* must be a valid pointer to a value of type `zx_iommu_desc_arm_smmu_t`,
where `desc->register_base` is the page-aligned physical MMIO base address of
the registered SMMU instance (SMMUv3 matches `register_base` exactly; SMMUv2
currently masks low bits `& ~7` as a transitional compatibility measure).
*desc_size* must be `sizeof(zx_iommu_desc_arm_smmu_t)`.

## Rights

*resource* must have resource kind `ZX_RSRC_KIND_SYSTEM` and cover resource base
`ZX_RSRC_SYSTEM_IOMMU_BASE` (either a dedicated `ZX_RSRC_SYSTEM_IOMMU_BASE`
resource or the ranged-root system resource).

## Return value

`zx_iommu_create()` returns `ZX_OK` and a handle to the new IOMMU
(via *out*) on success.  In the event of failure, a negative error value
is returned.

## Errors

`ZX_ERR_BAD_HANDLE`  *resource* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *resource* is not a system resource handle.

`ZX_ERR_OUT_OF_RANGE`  *resource* does not cover `ZX_RSRC_SYSTEM_IOMMU_BASE`.

`ZX_ERR_NOT_SUPPORTED` *type* is not a defined value or is not
supported on this system.

`ZX_ERR_INVALID_ARGS`  *desc_size* is larger than `ZX_IOMMU_MAX_DESC_LEN`,
*desc* is an invalid pointer, *out* is an invalid pointer, or the contents of
*desc* are not valid for the given *type*.

`ZX_ERR_NOT_FOUND`  For `ZX_IOMMU_TYPE_ARM_SMMU`, `register_base` does not match
any registered ARM SMMU hardware instance (when SMMU support is disabled by
default, an unmatched base yields a stub IOMMU instead).

`ZX_ERR_ALREADY_BOUND`  For `ZX_IOMMU_TYPE_ARM_SMMU`, an IOMMU handle for the
specified hardware instance already exists.

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory.
There is no good way for userspace to handle this (unlikely) error.
In a future build this error will no longer occur.

## See also

 - [`zx_bti_create()`]
 - [`zx_bti_pin()`]
 - [`zx_iommu_resume()`]
 - [`zx_iommu_suspend()`]
 - [`zx_pmt_unpin()`]

[`zx_bti_create()`]: bti_create.md
[`zx_bti_pin()`]: bti_pin.md
[`zx_iommu_resume()`]: iommu_resume.md
[`zx_iommu_suspend()`]: iommu_suspend.md
[`zx_pmt_unpin()`]: pmt_unpin.md
