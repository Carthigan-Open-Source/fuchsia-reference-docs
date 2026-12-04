<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_iommu_suspend

## Summary

Prepare an IOMMU instance for power-off and suspend kernel access to its
registers.

## Declaration

```c
#include <zircon/syscalls-next.h>

zx_status_t zx_iommu_suspend(zx_handle_t handle, uint32_t options);
```

## Description

`zx_iommu_suspend()` prepares the IOMMU instance referenced by *handle* for
power removal and prevents further kernel access to its registers until a
subsequent call to [`zx_iommu_resume()`] is made. *options* must be `0`.

For `ZX_IOMMU_TYPE_STUB` (including disabled ARM SMMU instances backed by a
stub), `zx_iommu_suspend()` is a no-op and returns `ZX_OK`.

Once `zx_iommu_suspend()` returns successfully, it is safe for the caller to
remove power and/or clocks from the IOMMU hardware if desired.

Before returning, `zx_iommu_suspend()` waits for any in-flight kernel
command or fault processing on the IOMMU to complete, configures the IOMMU
hardware to abort incoming DMA transactions, and disables translation and
interrupt generation. All Bus Transaction Initiators (BTIs) and pinned
memory tokens (PMTs) associated with the IOMMU remain valid in kernel
memory while the IOMMU is suspended; BTI map, unmap, and quarantine
operations update the in-memory translation tables without touching
hardware registers, and take effect in hardware once [`zx_iommu_resume()`]
completes.

Calling `zx_iommu_suspend()` on an IOMMU instance that is already suspended
(including an instance that was unpowered at boot and has not yet been
resumed) is a no-op and returns `ZX_OK`.

### Caller obligations and kernel panics

`zx_iommu_suspend()` must be called while the IOMMU hardware is still powered
and clocked. Calling `zx_iommu_suspend()` after power or clocks have been
removed causes the kernel to access unpowered registers, which can trigger an
asynchronous external abort or bus hang rather than a clean timeout panic.
Holding an IOMMU handle with `ZX_RIGHT_WRITE` (or the IOMMU system resource
that can create one) therefore grants the ability to crash the system.

The caller must guarantee that every client device routed through the IOMMU
(including any bootloader handoff streams) has stopped issuing DMA before
`zx_iommu_suspend()` is called, and remains unable to issue DMA (powered off or
held in reset, with no transactions reaching an unpowered IOMMU) across the
entire power-off window until [`zx_iommu_resume()`] returns `ZX_OK`.

If the IOMMU hardware fails to acknowledge disabling or TLB/queue quiescing
within the kernel's bounded poll timeout during `zx_iommu_suspend()`, the kernel
panics rather than returning while hardware might still walk translation tables
whose pages are subsequently freed.

## Rights

*handle* must be of type `ZX_OBJ_TYPE_IOMMU` and have `ZX_RIGHT_WRITE`.

## Return value

Returns `ZX_OK` on success.

## Errors

`ZX_ERR_BAD_HANDLE`  *handle* is not a valid handle.

`ZX_ERR_WRONG_TYPE`  *handle* is not an IOMMU handle.

`ZX_ERR_ACCESS_DENIED`  *handle* does not have `ZX_RIGHT_WRITE`.

`ZX_ERR_INVALID_ARGS`  *options* is non-zero.

## See also

 - [`zx_bti_create()`]
 - [`zx_bti_pin()`]
 - [`zx_iommu_create()`]
 - [`zx_iommu_resume()`]
 - [`zx_pmt_unpin()`]

[`zx_bti_create()`]: bti_create.md
[`zx_bti_pin()`]: bti_pin.md
[`zx_iommu_create()`]: iommu_create.md
[`zx_iommu_resume()`]: iommu_resume.md
[`zx_pmt_unpin()`]: pmt_unpin.md
