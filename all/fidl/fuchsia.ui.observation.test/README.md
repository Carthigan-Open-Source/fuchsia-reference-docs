<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.observation.test



## **PROTOCOLS**

## Registry {#Registry}
*Defined in [fuchsia.ui.observation.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation.test/test.fidl;l=16)*

<p>*** ONLY FOR USE IN TESTS ***
This is a sensitive protocol. It provides unlimited access to the global
view tree. Hand it out ONLY to test components.</p>
<p>Production uses should obtain observation protocols through a graphics
factory function (such as |fuchsia.ui.scenic.Scenic.CreateSessionT|), which
securely ties observation protocols to a specific graphics client.</p>


### RegisterGlobalGeometryProvider {#Registry.RegisterGlobalGeometryProvider}

<p>Sets up a channel for receiving global view geometry.</p>
<p>This method may be called multiple times to obtain multiple geometry
observers, if necesary. However, typical test usage is to obtain just
one geometry observer in the test component.</p>
<p>Flow control. The caller is allowed at most one in-flight call at a
time. Subsequent calls must wait until the acknowledgment returns.
Non-compliance results in channel closure.</p>


#### Request {#Registry.RegisterGlobalGeometryProvider_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>provider</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.ui.observation.geometry/'>fuchsia.ui.observation.geometry</a>/<a class='link' href='../fuchsia.ui.observation.geometry/#Provider'>Provider</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Registry.RegisterGlobalGeometryProvider_Response}
&lt;EMPTY&gt;



## **STRUCTS**













