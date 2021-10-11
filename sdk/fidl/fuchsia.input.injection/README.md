<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.input.injection



## **PROTOCOLS**

## InputDeviceRegistry {#InputDeviceRegistry}
*Defined in [fuchsia.input.injection/input_device_registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.injection/input_device_registry.fidl;l=15)*

<p>A TEST-ONLY protocol which injects <code>InputDevice</code>s into the
input system.</p>
<p>This protocol is not intended for production use; products
<em>should</em> take measures to ensure this protocol is not
routed to production components.</p>


### Register {#InputDeviceRegistry.Register}

<p>Registers an input device represented by <code>device</code>.
On registration, the InputDeviceRegistry starts listening for input reports on the
InputReportsReader returned by device.GetInputReportsReader().</p>


#### Request {#InputDeviceRegistry.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#InputDevice'>InputDevice</a></code>
            </td>
        </tr></table>





## **STRUCTS**













