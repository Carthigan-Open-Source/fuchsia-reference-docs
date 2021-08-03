<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wayland



## **PROTOCOLS**

## ViewProducer {#ViewProducer}
*Defined in [fuchsia.wayland/view_producer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wayland/view_producer.fidl;l=9)*



### OnNewView {#ViewProducer.OnNewView}





#### Response {#ViewProducer.OnNewView_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.app/'>fuchsia.ui.app</a>/<a class='link' href='../fuchsia.ui.app/#ViewProvider'>ViewProvider</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnShutdownView {#ViewProducer.OnShutdownView}





#### Response {#ViewProducer.OnShutdownView_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## **STRUCTS**













