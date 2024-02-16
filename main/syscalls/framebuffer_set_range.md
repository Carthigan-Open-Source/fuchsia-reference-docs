<!--
Copyright 2023 The Fuchsia Authors. All rights reserved.
Use of this source code is governed by a BSD-style license that can be
found in the LICENSE file.

DO NOT EDIT. Generated from FIDL library zx by zither, a Fuchsia platform tool.

See //docs/reference/syscalls/README.md#documentation-generation for
regeneration instructions.
-->

# zx_framebuffer_set_range

## Summary

TODO(https://fxbug.dev/42108078)

## Declaration

```c
#include <zircon/syscalls.h>

zx_status_t zx_framebuffer_set_range(zx_handle_t resource,
                                     zx_handle_t vmo,
                                     uint32_t len,
                                     uint32_t format,
                                     uint32_t width,
                                     uint32_t height,
                                     uint32_t stride);
```

## Description

TODO(https://fxbug.dev/42108078)

## Rights

*resource* must have resource kind `ZX_RSRC_KIND_SYSTEM` and resource
base `ZX_RSRC_SYSTEM_FRAMEBUFFER_BASE`.

## Return value

TODO(https://fxbug.dev/42108078)

## Errors

TODO(https://fxbug.dev/42108078)

## See also

TODO(https://fxbug.dev/42108078)
