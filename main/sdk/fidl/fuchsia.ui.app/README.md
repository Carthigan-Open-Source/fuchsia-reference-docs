<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.app

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## ViewProvider {#ViewProvider}
*Defined in [fuchsia.ui.app/view_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.app/view_provider.fidl;l=19)*
<p>ViewProvider is the standard mechanism for two modules to each obtain half
of a shared eventpair token.  The shared token is a capability allowing the
modules to ask Scenic to create a ViewHolder/View pair.  The resulting
View and ViewHolder are linked together until either one is destroyed.</p>
<p>Modules are free to use any other mechanism to agree upon the shared
eventpair token, and use this to create the linked ViewHolder/View.
ViewProvider is given for the convenience of clients that don't require
a more complex implementation.</p>


### CreateView2 {#ViewProvider.CreateView2}

<p>Creates a new View under the control of the ViewProvider.</p>
<p>The args are provided as a table, for forward compatibility.  See documentation on the
individual table fields.</p>



#### Request {#ViewProvider.CreateView2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#CreateView2Args'>CreateView2Args</a></code>
            </td>
        </tr>
</table>


### CreateViewWithViewRef {#ViewProvider.CreateViewWithViewRef}

<p>Creates a new View under the control of the ViewProvider.</p>
<p><code>token</code> is one half of the shared eventpair which will bind the new View
to its associated ViewHolder.  The ViewProvider will use <code>token</code> to
create its internal View representation.  The caller is expected to use
its half to create corresponding ViewHolder object.</p>
<p><code>view_ref_control</code> and <code>view_ref</code> are two typed handles to each half of the
same event pair. The <code>view_ref</code> can be cloned before passing it to this method,
which will allow clients to track the view (e.g., in a focus chain update).</p>
<p><code>view_ref_control</code> must not have the ZX_RIGHT_DUPLICATE set, or view creation
will fail.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 13</span></div>



#### Request {#ViewProvider.CreateViewWithViewRef_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>view_ref_control</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRefControl'>ViewRefControl</a></code>
            </td>
        </tr>
        <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr>
</table>





## **TABLES**

### CreateView2Args [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CreateView2Args data-text="CreateView2Args"}


*Defined in [fuchsia.ui.app/view_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.app/view_provider.fidl;l=51)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CreateView2Args.view_creation_token">
<td><h3 id="CreateView2Args.view_creation_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>view_creation_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewCreationToken'>ViewCreationToken</a></code>
            </td>
            <td><p>Non-optional.  This token can be provided to Flatland to attach the client's child view
to the parent's viewport.</p>
</td>
        </tr>
</table>




