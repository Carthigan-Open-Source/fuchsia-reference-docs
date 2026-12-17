<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_vmo_set_cache_policy

## SUMMARY

Set the caching policy for pages held by a VMO.

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_vmo_set_cache_policy(zx_handle_t handle, uint32_t cache_policy);
```

## Description

`zx_vmo_set_cache_policy()` sets caching policy for a [virtual memory
object](/docs/reference/kernel_objects/vm_object.md) (VMO). Generally used on VMOs
that point directly at physical memory. Such VMOs are generally only handed to
userspace via bus protocol interfaces, so this syscall will typically only be
used by drivers dealing with device memory. This call can also be used on a
regular memory backed VMO with similar limitations and uses.

A handle must have the `ZX_RIGHT_MAP` right for this call to be
permitted. Additionally, the VMO must not presently be mapped by any process,
have any children, be a child itself (including a slice or reference, even after
its parent is closed), or have any pinned pages. Having committed
pages is only allowed if transitioning from a cached state, and the pages will be
cleaned and invalidated.

*cache_policy* cache flags to use:

  - `ZX_CACHE_POLICY_CACHED` - Use hardware caching. On AArch64 this corresponds to the
    Normal Memory, Outer Write-back non-transient Read and Write allocate, Inner Write-back
    non-transient Read and Write allocate memory attributes. On x86-64 this corresponds to
    Write-Back (WB). On RISC-V with Svpbmt this corresponds to the default physical memory
    attributes (PBMT_PMA).

  - `ZX_CACHE_POLICY_UNCACHED` - Disable caching. On AArch64 this corresponds to the
    Device-nGnRnE memory attributes (no early write acknowledgement). On x86-64 this
    corresponds to Uncacheable (UC). On RISC-V with Svpbmt this corresponds to Non-cacheable
    idempotent main memory (PBMT_NC), so MMIO registers with side effects must use
    `ZX_CACHE_POLICY_UNCACHED_DEVICE` instead.

  - `ZX_CACHE_POLICY_UNCACHED_DEVICE` - Disable cache and treat as non-idempotent device
    memory. On AArch64 this corresponds to the Device-nGnRE memory attributes (early write
    acknowledgement permitted). On x86-64 this corresponds to Uncacheable (UC). On RISC-V
    with Svpbmt this corresponds to strongly ordered I/O memory (PBMT_IO).

  - `ZX_CACHE_POLICY_WRITE_COMBINING` - Uncached with write combining. On AArch64 this
    corresponds to Normal memory, Outer and Inner Non-cacheable. On x86-64 this corresponds
    to Write Combining (WC). On RISC-V with Svpbmt this corresponds to Non-cacheable
    idempotent main memory (PBMT_NC).


## Rights

*handle* must be of type `ZX_OBJ_TYPE_VMO` and have `ZX_RIGHT_MAP`.

## Return value

`zx_vmo_set_cache_policy()` returns `ZX_OK` on success. In the event of
failure, a negative error value is returned.

## Errors

`ZX_ERR_ACCESS_DENIED` Cache policy has been configured for this VMO already and
may not be changed, or *handle* lacks the `ZX_RIGHT_MAP` right.

`ZX_ERR_BAD_HANDLE` *handle* is not a valid handle.

`ZX_ERR_INVALID_ARGS` *cache_policy* contains flags outside of the ones listed
above, or *cache_policy* contains an invalid mix of cache policy flags.

`ZX_ERR_NOT_SUPPORTED` The VMO *handle* corresponds to is not one holding
physical memory.

`ZX_ERR_BAD_STATE` Cache policy cannot be changed because the VMO is presently
mapped, has children, is a child itself (including a slice or reference, even after
its parent is closed), or has pinned pages.

## See also

 - [`zx_vmo_create()`]
 - [`zx_vmo_get_size()`]
 - [`zx_vmo_op_range()`]
 - [`zx_vmo_read()`]
 - [`zx_vmo_set_size()`]
 - [`zx_vmo_write()`]

[`zx_vmo_create()`]: vmo_create.md
[`zx_vmo_get_size()`]: vmo_get_size.md
[`zx_vmo_op_range()`]: vmo_op_range.md
[`zx_vmo_read()`]: vmo_read.md
[`zx_vmo_set_size()`]: vmo_set_size.md
[`zx_vmo_write()`]: vmo_write.md
