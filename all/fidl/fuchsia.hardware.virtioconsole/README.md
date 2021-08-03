<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.virtioconsole



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.virtioconsole/virtioconsole.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.virtioconsole/virtioconsole.fidl;l=8)*



### GetChannel {#Device.GetChannel}

<p>This API is temporary.  It exists because devhost multiplexes
fuchsia.io.File on top of the device connections, and
fuchsia.hardware.pty.Device composes with that interface.  Once
the devhost stops the behavior, we can remove this interface and
have virtio-console just serve fuchsia.hardware.pty.Device directly.</p>


#### Request {#Device.GetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.hardware.pty/'>fuchsia.hardware.pty</a>/<a class='link' href='../fuchsia.hardware.pty/#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













