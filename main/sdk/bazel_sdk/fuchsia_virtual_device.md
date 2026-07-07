
[TOC]

# fuchsia_virtual_device

Creates a fuchsia virtual device for running in an emulator.

## **ATTRIBUTES**

| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| name | A unique name for this target. | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required | - |
| device_name | Name of the virtual device. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| avx2_enabled | Whether AVX2 (and AVX512) is enabled for the emulator. | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `True` |
| description | Description of the virtual device. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `""` |
| arch | The architecture of the cpu. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | required | - |
| cpu_count | The number of CPUs | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `4` |
| window_width_px | Width of the virtual device's screen, in pixels. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `1200` |
| window_height_px | Height of the virtual device's screen, in pixels. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `800` |
| memory_quantity | Memory of the virtual device. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `8192` |
| memory_unit | Unit for memory of the virtual device (e.g. megabytes, gigabytes, etc.). | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"megabytes"` |
| storage_quantity | Storage of the virtual device. | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `10` |
| storage_unit | Unit for storage of the virtual device (e.g. megabytes, gigabytes, etc.). | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"gigabytes"` |
| vsock_enabled | Whether the virtual device should expose a vsock | <a href="https://bazel.build/rules/lib/toplevel/attr#bool">Boolean</a> | optional | `False` |
| vsock_cid | The context id the guest vsock should. Only used if vsock_enable = true and a value of zero indicates that a value should be generated | <a href="https://bazel.build/rules/lib/toplevel/attr#int">Integer</a> | optional | `0` |
| audio_model | The audio device model that should be emulated. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"hda"` |
| input_device | The input device type that should be emulated. | <a href="https://bazel.build/rules/lib/toplevel/attr#string">String</a> | optional | `"touch"` |
| ports | Dictionary of port names to port numbers which should be exposed to the host. | <a href="https://bazel.build/rules/lib/toplevel/attr#string_dict">String Dict</a> | optional | `{"ssh": "22", "mdns": "5353", "debug": "2345", "adb": "5555"}` |

