<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_iommu_resume

## Summary

Re-initialize an IOMMU instance after power-on and resume kernel access to
its registers.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_iommu_resume(zx_handle_t handle, uint32_t options);
```

## Description

`zx_iommu_resume()` initializes or re-initializes the IOMMU instance
referenced by *handle* after either a previous call to [`zx_iommu_suspend()`]
or the initial power-on of an IOMMU instance that was unpowered at boot
(`ZBI_ARM_SMMU_V2_FLAGS_OFF_AT_BOOT` or
`ZBI_ARM_SMMU_V3_FLAGS_OFF_AT_BOOT`). *options* must be `0`.

For `ZX_IOMMU_TYPE_STUB` (including disabled ARM SMMU instances backed by a
stub), `zx_iommu_resume()` is a no-op and returns `ZX_OK`.

Before returning, `zx_iommu_resume()` programs the IOMMU hardware registers
from the kernel's in-memory state (regardless of whether the hardware
actually lost power while suspended), invalidates all hardware
configuration caches and TLBs, and enables DMA translation and fault
reporting. Any BTI or PMT changes made while the IOMMU was suspended are
active in hardware once `zx_iommu_resume()` returns `ZX_OK`. On the first
`zx_iommu_resume()` of an off-at-boot IOMMU whose address width was not
carried in boot metadata, pre-created BTIs' `aspace_size` (reported by
`ZX_INFO_BTI`) may initially report a smaller value and increase, up to the
size supported by the IOMMU, once `zx_iommu_resume()` completes.

### Caller obligations and kernel panics

Before calling `zx_iommu_resume()`, the caller must ensure that:

 - Power, clocks, and reset deassertion for the IOMMU hardware have settled.
 - Any Secure-world or firmware configuration required by Non-secure software
   (such as Non-secure SMR/context-bank partitioning) has already been restored.
 - Client devices behind the IOMMU remain unable to issue DMA (powered off or
   held in reset, with no untrusted driver given control) across the entire
   power-off window until `zx_iommu_resume()` returns `ZX_OK` (particularly on
   ARM SMMUv2, which resets into global bypass with `SMMU_sCR0.CLIENTPD == 1`
   until `zx_iommu_resume()` invalidates SMRs/TLBs and clears `CLIENTPD`).

If the IOMMU's hardware ID registers do not match the values cached at boot (or
promised in the boot ZBI for an off-at-boot instance), or if the hardware fails
to acknowledge enable, queue, or invalidation handshakes within the kernel's
bounded poll timeout, `zx_iommu_resume()` panics the kernel rather than
continuing with mismatched or unresponsive isolation hardware.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_IOMMU` and have `ZX_RIGHT_WRITE`.

## Return value

Returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE`  *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *handle* is not an IOMMU handle.

`ZX_ERR_ACCESS_DENIED`  *handle* does not have `ZX_RIGHT_WRITE`.

`ZX_ERR_INVALID_ARGS`  *options* is non-zero.

`ZX_ERR_NOT_SUPPORTED`  On the first power-on of an off-at-boot ARM SMMUv3
instance (`ZBI_ARM_SMMU_V3_FLAGS_OFF_AT_BOOT`), the hardware lacks required
capabilities.

`ZX_ERR_BAD_STATE`  The IOMMU instance is already powered on (not
suspended).

`ZX_ERR_NO_MEMORY`  Failure due to lack of memory when allocating hardware
queues or stream table leaves on the first power-on of an off-at-boot ARM SMMUv3
instance (`ZBI_ARM_SMMU_V3_FLAGS_OFF_AT_BOOT`).

## See also

 - [`zx_bti_create()`]
 - [`zx_bti_pin()`]
 - [`zx_iommu_create()`]
 - [`zx_iommu_suspend()`]
 - [`zx_pmt_unpin()`]

[`zx_bti_create()`]: bti_create.md
[`zx_bti_pin()`]: bti_pin.md
[`zx_iommu_create()`]: iommu_create.md
[`zx_iommu_suspend()`]: iommu_suspend.md
[`zx_pmt_unpin()`]: pmt_unpin.md
