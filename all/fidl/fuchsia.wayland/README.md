[TOC]

# fuchsia.wayland


## **PROTOCOLS**

## ViewProducer {#ViewProducer}
*Defined in [fuchsia.wayland/view_producer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wayland/view_producer.fidl;l=10)*


### OnNewView {#fuchsia.wayland/ViewProducer.OnNewView}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.app/'>fuchsia.ui.app</a>/<a class='link' href='../fuchsia.ui.app/#ViewProvider'>ViewProvider</a></code>
            </td>
        </tr></table>

### OnNewView2 {#fuchsia.wayland/ViewProducer.OnNewView2}




#### Response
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

### OnShutdownView {#fuchsia.wayland/ViewProducer.OnShutdownView}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## **STRUCTS**













