<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.pointerinjector.configuration



## **PROTOCOLS**

## Setup {#Setup}
*Defined in [fuchsia.ui.pointerinjector.configuration/setup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.pointerinjector.configuration/setup.fidl;l=13)*

<p>A service used by an input pipeline to set up pointer injection into Scenic.
This should be implemented by the component that configures the scene
(Root Presenter or Scene Manager).</p>


### GetViewRefs {#Setup.GetViewRefs}

<p>Returns the viewrefs for injection authority (<code>Config.context</code>) and injection
destination (<code>Config.target</code>).</p>
<p>This only returns when valid context and target views exist.
Typically called just once.</p>


#### Request {#Setup.GetViewRefs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Setup.GetViewRefs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr><tr>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>

### WatchViewport {#Setup.WatchViewport}

<p>Returns the current viewport. Follows the hanging get pattern.</p>
<p>The first call to this function will return the current viewport, whenever
one exists. Subsequent calls will block until the viewport has been updated.</p>
<p>Flow control: There should only be one outstanding call to this function.
The channel will be closed if an additional call to this function is made
while a call is outstanding.</p>


#### Request {#Setup.WatchViewport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Setup.WatchViewport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>viewport</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointerinjector/'>fuchsia.ui.pointerinjector</a>/<a class='link' href='../fuchsia.ui.pointerinjector/#Viewport'>Viewport</a></code>
            </td>
        </tr></table>



## **STRUCTS**













