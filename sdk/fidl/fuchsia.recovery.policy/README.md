[TOC]

# fuchsia.recovery.policy


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.recovery.policy/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.recovery.policy/device.fidl;l=12)*

<p>A protocol for controlling whether factory reset can be triggered by holding
the physical button.
This protocol will be used by Settings service to make root_presenter aware
of a new FactoryReset policy.</p>

### SetIsLocalResetAllowed {#fuchsia.recovery.policy/Device.SetIsLocalResetAllowed}

<p>Sets whether local factory reset is enabled, and persists the setting
after reboot.
If this function has never been called on this device, then local
factory reset is allowed by default.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>allowed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>





## **STRUCTS**













