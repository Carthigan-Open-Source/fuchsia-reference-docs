<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.annotation



## **PROTOCOLS**

## Registry {#Registry}
*Defined in [fuchsia.ui.annotation/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.annotation/annotation.fidl;l=12)*

<p>Annotation allows a privileged client service to create an &quot;annotation&quot;
<code>ViewHolder</code>, linked with an annotation <code>View</code> drawn within the View-space
of the existing client <code>View</code>.</p>


### CreateAnnotationViewHolder {#Registry.CreateAnnotationViewHolder}

<p>Creates a new annotation <code>ViewHolder</code>. The created ViewHolder holds an
annotation <code>View</code> which renders within the existing client's View-space
without that client's knowledge.</p>
<p>The client should create a <code>ViewToken</code> / <code>ViewHolderToken</code> pair, pass
the <code>ViewHolderToken</code> as an argument to this function to create the
annotation <code>ViewHolder</code>, and create an annotation <code>View</code> in its own
<code>Session</code> using the corresponding <code>ViewToken</code>.</p>
<p>The annotation <code>View</code> has the following properties:
+ It is a descendent of <code>client_view</code>'s ViewNode in the scene graph
but it's not visible by the Session of <code>client_view</code>.
+ It does not receive or intercept any hit event.
+ It always has the same rendering state as <code>client_view</code> and always
match the size and metrics.</p>
<p>When <code>client_view</code>'s Session receives the following Events, all its
annotation <code>View</code>s' Sessions will receive the corresponding Events of
the annotation <code>View</code>s:
+ ViewAttachedToSceneEvent
+ ViewDetachedFromSceneEvent
+ ViewPropertiesChangedEvent
+ ViewStateChangedEvent</p>
<p>Since creating a ViewHolder modifies the SceneGraph, this function won't
take effect until we schedule a new frame by calling Present() on any
Session.</p>
<p>EPITAPH</p>
<p>There are a few erroneous conditions where the annotation <code>ViewHolder</code>
will not be created and the the FIDL binding will be disconnected.
Clients should remove the annotation <code>View</code> and <code>Session</code> they create.</p>
<p>It may return the following epitaphs:</p>
<ul>
<li>ZX_ERR_INVALID_ARGS, if the provided <code>ViewRef</code> is invalid.</li>
<li>ZX_ERR_PEER_CLOSED, if Scenic fails creating the annotation <code>ViewHolder</code>.</li>
</ul>


#### Request {#Registry.CreateAnnotationViewHolder_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_view</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr><tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr></table>


#### Response {#Registry.CreateAnnotationViewHolder_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













