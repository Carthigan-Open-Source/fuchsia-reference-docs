<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.input.injection



## **PROTOCOLS**

## InputDeviceRegistry {#InputDeviceRegistry}
*Defined in [fuchsia.input.injection/input_device_registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.injection/input_device_registry.fidl;l=10)*

<p>A protocol used to to inject input devices for testing.</p>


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













