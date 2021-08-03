<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.accessibility.view



## **PROTOCOLS**

## Registry {#Registry}
*Defined in [fuchsia.ui.accessibility.view/accessibility_view_registry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.accessibility.view/accessibility_view_registry.fidl;l=11)*

<p>Registry allows a privileged client to create an accessibility ViewHolder
as a child of the root view in the scene graph.</p>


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



## **STRUCTS**













