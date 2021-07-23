<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.session.scene


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.session.scene/scene_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.scene/scene_manager.fidl;l=16)*

<p>A protocol used to manage the scene graph of the session.</p>
<p>This protocol is exposed by the <code>scene_manager</code> component. The <code>scene_manager</code>
component configures and constructs a scene graph in Scenic. A product may
use the <code>scene_manager</code> to reduce Scenic-related configuration code in their session.</p>

### CapturePointerEvents {#Manager.CapturePointerEvents}

<p>Adds a listener for &quot;raw&quot; pointer events.</p>
<p>This exists to support legacy clients, and new uses are discouraged. This method
will be removed prior to the inclusion of <code>Manager</code> in the SDK.</p>

#### Request {#Manager.CapturePointerEvents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#PointerCaptureListenerHACK'>PointerCaptureListenerHACK</a></code>
            </td>
        </tr></table>



### RequestFocus {#Manager.RequestFocus}

<p>Focuses the provided <code>view_ref</code>.</p>
<p>Returns once the view associated with <code>view_ref</code> has been focused, or if there
was an error focusing the specified view.</p>

#### Request {#Manager.RequestFocus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>


#### Response {#Manager.RequestFocus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Manager_RequestFocus_Result'>Manager_RequestFocus_Result</a></code>
            </td>
        </tr></table>

### SetRootView {#Manager.SetRootView}

<p>Sets the root view of the scene graph to the view provided by <code>view_provider</code>.</p>
<p>Subsequent calls will remove the existing root view, as well as any of its
descendants from the scene graph. The root view is shared between all clients
of <code>Manager</code>.</p>
<p>Returns a <code>fuchsia.ui.views.ViewRef</code> to the view provided by <code>view_provider</code>.</p>

#### Request {#Manager.SetRootView_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.app/'>fuchsia.ui.app</a>/<a class='link' href='../fuchsia.ui.app/#ViewProvider'>ViewProvider</a></code>
            </td>
        </tr></table>


#### Response {#Manager.SetRootView_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Manager_RequestFocus_Response  {#Manager_RequestFocus_Response data-text="Manager_RequestFocus_Response"}
*Defined in [fuchsia.session.scene/scene_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.scene/scene_manager.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Manager_RequestFocus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Manager_RequestFocus_Result data-text="Manager_RequestFocus_Result"}
*Defined in [fuchsia.session.scene/scene_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session.scene/scene_manager.fidl;l=36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Manager_RequestFocus_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_RequestFocus_Response'>Manager_RequestFocus_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Manager_RequestFocus_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>







