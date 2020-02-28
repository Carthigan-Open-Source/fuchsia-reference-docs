[TOC]

# fuchsia.ui.annotation


## **PROTOCOLS**

## Registry {#Registry}
*Defined in [fuchsia.ui.annotation/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.ui.annotation/annotation.fidl#13)*

<p>Annotation allows a privileged client service to create an &quot;annotation&quot;
|ViewHolder|, linked with an annotation |View| drawn within the View-space
of the existing client |View|.</p>

### CreateAnnotationViewHolder {#CreateAnnotationViewHolder}

<p>Creates a new annotation |ViewHolder|. The created ViewHolder holds an
annotation |View| which renders within the existing client's View-space
without that client's knowledge.</p>
<p>The client should create a |ViewToken| / |ViewHolderToken| pair, pass
the |ViewHolderToken| as an argument to this function to create the
annotation |ViewHolder|, and create an annotation |View| in its own
|Session| using the corresponding |ViewToken|.</p>
<p>The annotation |View| has the following properties:
+ It is a descendent of |client_view|'s ViewNode in the scene graph
but it's not visible by the Session of |client_view|.
+ It does not receive or intercept any hit event.
+ It always has the same rendering state as |client_view| and always
match the size and metrics.</p>
<p>When |client_view|'s Session receives the following Events, all its
annotation |View|s' Sessions will receive the corresponding Events of
the annotation |View|s:
+ ViewAttachedToSceneEvent
+ ViewDetachedFromSceneEvent
+ ViewPropertiesChangedEvent
+ ViewStateChangedEvent</p>
<p>Since creating a ViewHolder modifies the SceneGraph, this function won't
take effect until we schedule a new frame by calling Present() on any
Session.</p>
<p>EPITAPH</p>
<p>There are a few erroneous conditions where the annotation |ViewHolder|
will not be created and the the FIDL binding will be disconnected.
Clients should remove the annotation |View| and |Session| they create.</p>
<p>It may return the following epitaphs:</p>
<ul>
<li>ZX_ERR_INVALID_ARGS, if the provided |ViewRef| is invalid.</li>
<li>ZX_ERR_PEER_CLOSED, if Scenic fails creating the annotation |ViewHolder|.</li>
</ul>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**















