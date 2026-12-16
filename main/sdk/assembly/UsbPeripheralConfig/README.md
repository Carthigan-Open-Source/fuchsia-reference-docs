# UsbPeripheralConfig

Configure how the USB peripheral subsystem should work.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="functions">
            <td><code>functions</code></td>
            <td><code>\[vector]</code></td>
            <td>Optional list of functions that will be published by the USB peripheral driver
on boards that provide `fuchsia::usb_peripheral_support`.

Functions are validated for duplicates, compatibility with the product's
`feature_set_level` and `build_type`, and supported multi-function composite
PID combinations (`\["cdc", "test"]`, `\["cdc", "adb"]`,
`\["adb", "vsock_bridge"]`, `\["cdc", "vsock_bridge"]`, `\["cdc", "fastboot"]`,
`\["fastboot", "vsock_bridge"]`, `\["cdc", "adb", "vsock_bridge"]`,
`\["cdc", "adb", "fastboot"]`, and `\["cdc", "fastboot", "vsock_bridge"]`). On
boards without `fuchsia::usb_peripheral_support`, assembly emits an empty
function list and omits peripheral function bundles.

See `UsbPeripheralFunction` for the supported functions and their eligibility.
An explicit empty list (`\[]`) disables all peripheral functions.
If omitted, the platform selects defaults based on `build_type` and
`feature_set_level`:
- `user`: `\[]` (no peripheral functions).
- `userdebug` / `eng` on `utility` / `standard`: `\["cdc", "vsock_bridge"]`.
- `userdebug` / `eng` on `bootstrap` / `embeddable`: `\["cdc"]`.</td>
            <td></td>
        </tr>
</table>
