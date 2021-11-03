<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.accessibility.view



## **PROTOCOLS**

## Registry {#Registry}
*Defined in [fuchsia.ui.accessibility.view/accessibility_view_registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.accessibility.view/accessibility_view_registry.fidl;l=11)*

<p>Registry allows a privileged client to interpose an accessibility view between
the root view of the scene graph and the view which embeds the system shell.</p>


### CreateAccessibilityViewHolder {#Registry.CreateAccessibilityViewHolder}

<p>Creates a new accessibility <code>ViewHolder</code> as a child of the root view
in the scene graph. The created ViewHolder holds an accessibility view.
The accessibility view does not render any content; it's only used to
vend capabilities to the accessibility manager that a view confers, e.g.
ability to request focus, consume and respond to input events, annotate
underlying views, and apply coordinate transforms to its subtree.</p>
<p>Additionally, the a11y_view_ref can be used to inject input into the the
accessibility view's subgraph.</p>
<p>Note that the caller must create a view using |a11y_view_ref| BEFORE
calling CreateAccessibilityViewHolder().</p>
<p>The protocol returns a client ViewHolderToken, which the caller MUST use
to attach the corresponding client view holder as a child of the
accessibility view it created.</p>
<p>Since creating a ViewHolder modifies the SceneGraph, this function won't
take effect until we schedule a new frame by calling Present() on any
Session.</p>
<p>EPITAPH</p>
<p>This method may return the following epitaphs:</p>
<ul>
<li>ZX_ERR_INVALID_ARGS, if the provided <code>ViewRef</code> is invalid.</li>
<li>ZX_ERR_PEER_CLOSED, if Scenic fails creating the accessibility <code>ViewHolder</code>.</li>
</ul>


#### Request {#Registry.CreateAccessibilityViewHolder_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a11y_view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr><tr>
            <td><code>a11y_view_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr></table>


#### Response {#Registry.CreateAccessibilityViewHolder_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr></table>

### CreateAccessibilityViewport {#Registry.CreateAccessibilityViewport}

<p>Creates a new accessibility <code>Viewport</code> as a child of the root view in
the scene graph, implemented by passing <a class='link' href='#viewport_creation_token'>viewport_creation_token</a> to
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateViewport'>Flatland.CreateViewport</a>). The created
<code>Viewport</code> holds an accessibility view. The accessibility view does not
render any content; it's only used to vend capabilities to the
accessibility manager that a view confers, e.g. ability to request
focus, consume and respond to input events, annotate underlying views,
and apply coordinate transforms to its subtree.</p>
<p>The protocol returns a client <a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a>,
which the caller MUST use to attach the corresponding client view holder
as a child of the accessibility view it created.</p>
<p>Since creating a <code>Viewport</code> modifies the Flatland scene graph, this
function won't take effect until we schedule a new frame by calling
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>) on the Flatland instance
which contains the view corresponding to <a class='link' href='#viewport_creation_token'>viewport_creation_token</a>.</p>
<p>EPITAPH</p>
<p>This method may return the following epitaphs:</p>
<ul>
<li>ZX_ERR_PEER_CLOSED, if Scenic fails creating the accessibility <code>Viewport</code>.</li>
</ul>


#### Request {#Registry.CreateAccessibilityViewport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>viewport_creation_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr></table>


#### Response {#Registry.CreateAccessibilityViewport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_viewport_creation_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr></table>



## **STRUCTS**













