<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.recovery.policy



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.recovery.policy/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.policy/device.fidl;l=11)*

<p>A protocol for controlling whether factory reset can be triggered by holding
the physical button.
This protocol will be used by Settings service to make root_presenter aware
of a new FactoryReset policy.</p>


### SetIsLocalResetAllowed {#Device.SetIsLocalResetAllowed}

<p>Sets whether local factory reset is enabled, and persists the setting
after reboot.
If this function has never been called on this device, then local
factory reset is allowed by default.</p>


#### Request {#Device.SetIsLocalResetAllowed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>allowed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## FactoryReset {#FactoryReset}
*Defined in [fuchsia.recovery.policy/factoryreset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery.policy/factoryreset.fidl;l=8)*

<p>A protocol for determining whether factory reset can be triggered.</p>


### GetEnabled {#FactoryReset.GetEnabled}

<p>A hanging-get style api that returns whether local factory reset is
enabled.</p>


#### Request {#FactoryReset.GetEnabled_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#FactoryReset.GetEnabled_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fdr_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**













