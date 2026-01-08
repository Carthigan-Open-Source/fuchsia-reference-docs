<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.runtime

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Capabilities {#Capabilities}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=219)*
<p>An API for creating and manipulating references to runtime capabilities in
the component framework. These capabilities are all reference counted by
component manager, and when accessed with this protocol the references are
implemented as event pair handles.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CapabilityAssociateHandle {#Capabilities.CapabilityAssociateHandle}

<p>Associates <code>other_handle</code> with the same capability referenced by
<code>capability_handle</code>.</p>
<p>Typically if one already has <code>capability_handle</code> the handle can be
duplicated to make a new handle that references the same object, but
this doesn't work when someone else has provided a handle that should be
associated with an existing object.</p>



#### Request {#Capabilities.CapabilityAssociateHandle_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>capability_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>other_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.CapabilityAssociateHandle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_CapabilityAssociateHandle_Result'>Capabilities_CapabilityAssociateHandle_Result</a></code>
            </td>
        </tr>
</table>

### ConnectorCreate {#Capabilities.ConnectorCreate}

<p>Creates a reference to a new connector capability. When the connector is
opened, the channel given to the open call will be sent over
<code>receiver_client_end</code>.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.ConnectorCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>receiver_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.ConnectorCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorCreate_Result'>Capabilities_ConnectorCreate_Result</a></code>
            </td>
        </tr>
</table>

### ConnectorOpen {#Capabilities.ConnectorOpen}

<p>Uses the provided <code>connector</code> to open a new connection by delivering
this channel to whoever created the connector.</p>
<p>If there is an error, it will be reported as a zx.Status epitaph on
<code>channel</code>.</p>
<p>If the <code>connector</code> event pair handle is not correlated with a handle
given to <code>ConnectorCreate</code>, this connection will be closed.</p>



#### Request {#Capabilities.ConnectorOpen_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.ConnectorOpen_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorOpen_Result'>Capabilities_ConnectorOpen_Result</a></code>
            </td>
        </tr>
</table>

### ConnectorRouterCreate {#Capabilities.ConnectorRouterCreate}

<p>Creates a reference to a new router capability that will return a
connector capability when used.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.ConnectorRouterCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectorRouter'>ConnectorRouter</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.ConnectorRouterCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorRouterCreate_Result'>Capabilities_ConnectorRouterCreate_Result</a></code>
            </td>
        </tr>
</table>

### ConnectorRouterRoute {#Capabilities.ConnectorRouterRoute}

<p>Attempts to produce a <code>Connector</code> capability from this
<code>ConnectorRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>connector</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case
<code>connector</code> will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#Capabilities.ConnectorRouterRoute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.ConnectorRouterRoute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorRouterRoute_Result'>Capabilities_ConnectorRouterRoute_Result</a></code>
            </td>
        </tr>
</table>

### DataCreate {#Capabilities.DataCreate}

<p>Creates a reference to a new data capability with the given value.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DataCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DataCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataCreate_Result'>Capabilities_DataCreate_Result</a></code>
            </td>
        </tr>
</table>

### DataGet {#Capabilities.DataGet}

<p>Returns the <code>Data</code> value that was provided to the <code>DataCreate</code> call used
with <code>data_handle</code>.</p>



#### Request {#Capabilities.DataGet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DataGet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataGet_Result'>Capabilities_DataGet_Result</a></code>
            </td>
        </tr>
</table>

### DataRouterCreate {#Capabilities.DataRouterCreate}

<p>Creates a reference to a new router capability that will return a data
value when used.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DataRouterCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DataRouter'>DataRouter</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DataRouterCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataRouterCreate_Result'>Capabilities_DataRouterCreate_Result</a></code>
            </td>
        </tr>
</table>

### DataRouterRoute {#Capabilities.DataRouterRoute}

<p>Attempts to produce a <code>Data</code> capability from this <code>DataRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>data</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case <code>data</code>
will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#Capabilities.DataRouterRoute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DataRouterRoute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataRouterRoute_Result'>Capabilities_DataRouterRoute_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryCreate {#Capabilities.DictionaryCreate}

<p>Creates a reference to a new dictionary capability.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DictionaryCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryCreate_Result'>Capabilities_DictionaryCreate_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryGet {#Capabilities.DictionaryGet}

<p>Creates a new reference to the <code>capability</code> named <code>key</code> in this
dictionary, if that capability exists. That capability will remain in
the dictionary. To take a capability out of the dictionary, use
<code>DictionaryRemove</code>.</p>
<p>If <code>key</code> does not exist, <code>value</code> will not reference any capability and
the <code>NO_SUCH_CAPABILITY</code> error value will be returned.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DictionaryGet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryGet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryGet_Result'>Capabilities_DictionaryGet_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryInsert {#Capabilities.DictionaryInsert}

<p>Inserts a new <code>capability</code> into this <code>Dictionary</code> under the name <code>key</code>.
Overwrites any existing entry.</p>



#### Request {#Capabilities.DictionaryInsert_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryInsert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryInsert_Result'>Capabilities_DictionaryInsert_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryIterateKeys {#Capabilities.DictionaryIterateKeys}

<p>Opens an iterator which can be used to iterate over the keys of this
dictionary.</p>



#### Request {#Capabilities.DictionaryIterateKeys_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>key_iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryKeyIterator'>DictionaryKeyIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryIterateKeys_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryIterateKeys_Result'>Capabilities_DictionaryIterateKeys_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryRemove {#Capabilities.DictionaryRemove}

<p>Removes the <code>capability</code> named <code>key</code> from this dictionary and returns a
reference to it, if that capability exists.</p>
<p><code>dictionary</code> and <code>key</code> are required. <code>capability</code> is optional, and when
set will become associated with the capability that was removed from the
dictionary.</p>
<p>If <code>key</code> does not exist, <code>value</code> will not reference any capability and
the <code>NO_SUCH_CAPABILITY</code> error value will be returned.</p>
<p>Make sure this method returns before passing the peer of <code>capability</code> to
other methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DictionaryRemove_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesDictionaryRemoveRequest'>CapabilitiesDictionaryRemoveRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryRemove_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRemove_Result'>Capabilities_DictionaryRemove_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryRouterCreate {#Capabilities.DictionaryRouterCreate}

<p>Creates a reference to a new router capability that will return a
dictionary capability when used.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DictionaryRouterCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DictionaryRouter'>DictionaryRouter</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryRouterCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRouterCreate_Result'>Capabilities_DictionaryRouterCreate_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryRouterRoute {#Capabilities.DictionaryRouterRoute}

<p>Attempts to produce a <code>Dictionary</code> capability from this
<code>DictionaryRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>dictionary</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case
<code>dictionary</code> will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#Capabilities.DictionaryRouterRoute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DictionaryRouterRoute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRouterRoute_Result'>Capabilities_DictionaryRouterRoute_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorCreate {#Capabilities.DirConnectorCreate}

<p>Creates a reference to a new directory connector capability. When the
directory connector is opened, the channel given to the open call will
be sent over <code>receiver_client_end</code>.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DirConnectorCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir_connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>receiver_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirReceiver'>DirReceiver</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DirConnectorCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorCreate_Result'>Capabilities_DirConnectorCreate_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorOpen {#Capabilities.DirConnectorOpen}

<p>Uses the provided <code>dir_connector</code> to open a new directory connection by
delivering this channel to whoever created the directory connector.</p>
<p>If there is an error, it will be reported as a zx.Status epitaph on
<code>channel</code>.</p>
<p>If the <code>dir_connector</code> event pair handle is not correlated with a handle
given to <code>DirConnectorCreate</code>, this connection will be closed.</p>
<p><code>dir_connector</code> and <code>channel</code> are both required. <code>flags</code> and <code>path</code>
may be omitted.</p>



#### Request {#Capabilities.DirConnectorOpen_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesDirConnectorOpenRequest'>CapabilitiesDirConnectorOpenRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DirConnectorOpen_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorOpen_Result'>Capabilities_DirConnectorOpen_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorRouterCreate {#Capabilities.DirConnectorRouterCreate}

<p>Creates a reference to a new router capability that will return a
directory connector capability when used.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.DirConnectorRouterCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnectorRouter'>DirConnectorRouter</a></code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DirConnectorRouterCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorRouterCreate_Result'>Capabilities_DirConnectorRouterCreate_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorRouterRoute {#Capabilities.DirConnectorRouterRoute}

<p>Attempts to produce a <code>DirConnector</code> capability from this
<code>DirConnectorRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>dir_connector</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case
<code>dir_connector</code> will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#Capabilities.DirConnectorRouterRoute_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>dir_connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.DirConnectorRouterRoute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorRouterRoute_Result'>Capabilities_DirConnectorRouterRoute_Result</a></code>
            </td>
        </tr>
</table>

### InstanceTokenCreate {#Capabilities.InstanceTokenCreate}

<p>Creates a new instance token, which is an opaque identifier associated
with a specific component. This instance token will be associated with
the component this connection is opened from.</p>
<p>Make sure this method returns before passing the handle's peer to other
methods in this API. The creation may not be complete before then.</p>



#### Request {#Capabilities.InstanceTokenCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Capabilities.InstanceTokenCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Capabilities_InstanceTokenCreate_Result'>Capabilities_InstanceTokenCreate_Result</a></code>
            </td>
        </tr>
</table>

## CapabilityFactory {#CapabilityFactory}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=233)*
<p>The <code>CapabilityFactory</code> can be used to create new runtime capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateConnector {#CapabilityFactory.CreateConnector}




#### Request {#CapabilityFactory.CreateConnector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>receiver_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
        </tr>
</table>


### CreateConnectorRouter {#CapabilityFactory.CreateConnectorRouter}




#### Request {#CapabilityFactory.CreateConnectorRouter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectorRouterDeprecated'>ConnectorRouterDeprecated</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#ConnectorRouterDeprecated'>ConnectorRouterDeprecated</a></code>
            </td>
        </tr>
</table>


### CreateDataRouter {#CapabilityFactory.CreateDataRouter}




#### Request {#CapabilityFactory.CreateDataRouter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DataRouterDeprecated'>DataRouterDeprecated</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DataRouterDeprecated'>DataRouterDeprecated</a></code>
            </td>
        </tr>
</table>


### CreateDictionary {#CapabilityFactory.CreateDictionary}




#### Request {#CapabilityFactory.CreateDictionary_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
        </tr>
</table>


### CreateDictionaryRouter {#CapabilityFactory.CreateDictionaryRouter}




#### Request {#CapabilityFactory.CreateDictionaryRouter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DictionaryRouterDeprecated'>DictionaryRouterDeprecated</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryRouterDeprecated'>DictionaryRouterDeprecated</a></code>
            </td>
        </tr>
</table>


### CreateDirConnector {#CapabilityFactory.CreateDirConnector}




#### Request {#CapabilityFactory.CreateDirConnector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir_receiver_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirReceiverDeprecated'>DirReceiverDeprecated</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dir_connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
        </tr>
</table>


### CreateDirConnectorRouter {#CapabilityFactory.CreateDirConnectorRouter}




#### Request {#CapabilityFactory.CreateDirConnectorRouter_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>router_client_end</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnectorRouterDeprecated'>DirConnectorRouterDeprecated</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DirConnectorRouterDeprecated'>DirConnectorRouterDeprecated</a></code>
            </td>
        </tr>
</table>


## Connector {#Connector}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=38)*
<p>A <code>Connector</code> represents the sending end of a connection to a capability. A
<code>Connector</code> presents as a service node when inserted into a
<code>fuchsia.io.Directory</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#Connector.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#Connector.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Connect {#Connector.Connect}

<p>Sends a channel to the <code>Receiver</code> associated with this <code>Connector</code>.</p>



#### Request {#Connector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


## ConnectorRouter {#ConnectorRouter}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=58)*
<p>A factory for <code>Connector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#ConnectorRouter.Route}

<p>Attempts to produce a <code>Connector</code> capability from this
<code>ConnectorRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>handle</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case <code>handle</code>
will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#ConnectorRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ConnectorRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectorRouter_Route_Result'>ConnectorRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## ConnectorRouterDeprecated {#ConnectorRouterDeprecated}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=138)*
<p>A factory for <code>Connector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#ConnectorRouterDeprecated.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#ConnectorRouterDeprecated.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#ConnectorRouterDeprecated.Route}

<p>Attempts to produce a <code>Connector</code> capability from this
<code>ConnectorRouter</code>. This will return:</p>
<ul>
<li>A <code>Connector</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#ConnectorRouterDeprecated.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#DeprecatedRouteRequest'>DeprecatedRouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
        </tr>
</table>


#### Response {#ConnectorRouterDeprecated.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConnectorRouterDeprecated_Route_Result'>ConnectorRouterDeprecated_Route_Result</a></code>
            </td>
        </tr>
</table>

## DataRouter {#DataRouter}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=134)*
<p>A factory for <code>Data</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DataRouter.Route}

<p>Attempts to produce a <code>Data</code> capability from this
<code>DataRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>handle</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case <code>handle</code>
will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DataRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DataRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataRouter_Route_Result'>DataRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## DataRouterDeprecated {#DataRouterDeprecated}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=201)*
<p>A factory for <code>Data</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DataRouterDeprecated.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DataRouterDeprecated.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DataRouterDeprecated.Route}

<p>Attempts to produce a <code>Data</code> capability from this
<code>DataRouter</code>. This will return:</p>
<ul>
<li>A <code>Data</code> value if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DataRouterDeprecated.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#DeprecatedRouteRequest'>DeprecatedRouteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DataRouterDeprecated.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DataRouterDeprecated_Route_Result'>DataRouterDeprecated_Route_Result</a></code>
            </td>
        </tr>
</table>

## Dictionary {#Dictionary}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=73)*
<p>A <code>Dictionary</code> is a bundle of named runtime capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#Dictionary.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#Dictionary.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Get {#Dictionary.Get}

<p>Returns a clone of the <code>Capability</code> named <code>key</code> in this dictionary, if
that capability both exists and can be cloned.</p>



#### Request {#Dictionary.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
</table>


#### Response {#Dictionary.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Get_Result'>Dictionary_Get_Result</a></code>
            </td>
        </tr>
</table>

### Insert {#Dictionary.Insert}

<p>Inserts a new <code>Capability</code> into this <code>Dictionary</code> under the name <code>key</code>.
Overwrites any existing entry.</p>
<p>The server end associated with the provided client end must be owned by
component manager.</p>



#### Request {#Dictionary.Insert_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#CapabilityDeprecated'>CapabilityDeprecated</a></code>
            </td>
        </tr>
</table>


### IterateKeys {#Dictionary.IterateKeys}

<p>Opens an iterator which can be used to iterate over the keys of this
dictionary.</p>



#### Request {#Dictionary.IterateKeys_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key_iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryKeyIterator'>DictionaryKeyIterator</a></code>
            </td>
        </tr>
</table>


### LegacyExport {#Dictionary.LegacyExport}

<p>Exports this dictionary for use in a
<code>fuchsia.component.Realm/CreateChild</code> call.</p>



#### Request {#Dictionary.LegacyExport_Request}

&lt;EMPTY&gt;


#### Response {#Dictionary.LegacyExport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_LegacyExport_Result'>Dictionary_LegacyExport_Result</a></code>
            </td>
        </tr>
</table>

### Remove {#Dictionary.Remove}

<p>Removes the <code>Capability</code> named <code>key</code> from this dictionary and returns
it, if that capability exists.</p>



#### Request {#Dictionary.Remove_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
</table>


#### Response {#Dictionary.Remove_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Remove_Result'>Dictionary_Remove_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryKeyIterator {#DictionaryKeyIterator}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=192)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryKeyIterator.GetNext}

<p>Returns the next set of keys in this dictionary. Returns an empty vector
when there are no more keys to iterate.</p>



#### Request {#DictionaryKeyIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DictionaryKeyIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a>&gt;</code>
            </td>
        </tr>
</table>

## DictionaryRouter {#DictionaryRouter}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=109)*
<p>A factory for <code>Dictionary</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DictionaryRouter.Route}

<p>Attempts to produce a <code>Dictionary</code> capability from this
<code>DictionaryRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>handle</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case <code>handle</code>
will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DictionaryRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DictionaryRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryRouter_Route_Result'>DictionaryRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryRouterDeprecated {#DictionaryRouterDeprecated}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=180)*
<p>A factory for <code>Dictionary</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DictionaryRouterDeprecated.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DictionaryRouterDeprecated.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DictionaryRouterDeprecated.Route}

<p>Attempts to produce a <code>Dictionary</code> capability from this
<code>DictionaryRouter</code>. This will return:</p>
<ul>
<li>A <code>Dictionary</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DictionaryRouterDeprecated.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#DeprecatedRouteRequest'>DeprecatedRouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dictionary_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
        </tr>
</table>


#### Response {#DictionaryRouterDeprecated.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryRouterDeprecated_Route_Result'>DictionaryRouterDeprecated_Route_Result</a></code>
            </td>
        </tr>
</table>

## DirConnector {#DirConnector}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=51)*
<p>A <code>DirConnector</code> represents the sending end of a connection to a capability.
A <code>DirConnector</code> presents as a directory node when inserted into a
<code>fuchsia.io.Directory</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DirConnector.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DirConnector.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Connect {#DirConnector.Connect}

<p>Sends a channel to the <code>DirReceiver</code> associated with this <code>DirConnector</code>.</p>



#### Request {#DirConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


## DirConnectorRouter {#DirConnectorRouter}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=83)*
<p>A factory for <code>DirConnector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DirConnectorRouter.Route}

<p>Attempts to produce a <code>DirConnector</code> capability from this
<code>DirConnectorRouter</code>.</p>
<p><code>request</code> contains context for this route, and <code>instance_token</code>
references the component that the routing operation is being performed
for.</p>
<p>This will return:</p>
<ul>
<li><code>SUCCESS</code> if <code>handle</code> has been associated with a connector.</li>
<li><code>UNAVAILABLE</code> if the capability is unavailable, in which case <code>handle</code>
will be closed.</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DirConnectorRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>instance_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>


#### Response {#DirConnectorRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DirConnectorRouter_Route_Result'>DirConnectorRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## DirConnectorRouterDeprecated {#DirConnectorRouterDeprecated}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=159)*
<p>A factory for <code>DirConnector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DirConnectorRouterDeprecated.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DirConnectorRouterDeprecated.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DirConnectorRouterDeprecated.Route}

<p>Attempts to produce a <code>DirConnector</code> capability from this
<code>DirConnectorRouter</code>. This will return:</p>
<ul>
<li>A <code>DirConnector</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
<li>An error, if the operation failed.</li>
</ul>



#### Request {#DirConnectorRouterDeprecated.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#DeprecatedRouteRequest'>DeprecatedRouteRequest</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dir_connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
        </tr>
</table>


#### Response {#DirConnectorRouterDeprecated.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DirConnectorRouterDeprecated_Route_Result'>DirConnectorRouterDeprecated_Route_Result</a></code>
            </td>
        </tr>
</table>

## DirReceiver {#DirReceiver}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=46)*
<p>A <code>DirReceiver</code> represents the receiving end of a <code>DirConnector</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Receive {#DirReceiver.Receive}

<p><code>Receive</code> will be called by component manager whenever a new handle has
been given to any <code>DirConnector</code> associated with this <code>DirReceiver</code>.</p>



#### Request {#DirReceiver.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
        <tr>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Path'>Path</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Flags'>Flags</a></code>
            </td>
        </tr>
</table>


## DirReceiverDeprecated {#DirReceiverDeprecated}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=63)*
<p>A <code>DirReceiver</code> represents the receiving end of a connection to a
capability.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Receive {#DirReceiverDeprecated.Receive}

<p><code>Receive</code> will be called by component manager whenever a new handle has
been given to any <code>DirConnector</code> associated with this <code>DirReceiver</code>.</p>



#### Request {#DirReceiverDeprecated.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


## Receiver {#Receiver}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=36)*
<p>A <code>Receiver</code> represents the receiving end of a <code>Connector</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Receive {#Receiver.Receive}

<p><code>Receive</code> will be called by component manager whenever an new handle has
been given to any <code>Connector</code> associated with this <code>Receiver</code>.</p>



#### Request {#Receiver.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>



## **STRUCTS**

### Capabilities_CapabilityAssociateHandle_Response  {#Capabilities_CapabilityAssociateHandle_Response data-text="Capabilities_CapabilityAssociateHandle_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=496)*

&lt;EMPTY&gt;

### Capabilities_ConnectorCreate_Response  {#Capabilities_ConnectorCreate_Response data-text="Capabilities_ConnectorCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=229)*

&lt;EMPTY&gt;

### Capabilities_ConnectorOpen_Response  {#Capabilities_ConnectorOpen_Response data-text="Capabilities_ConnectorOpen_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=320)*

&lt;EMPTY&gt;

### Capabilities_ConnectorRouterCreate_Response  {#Capabilities_ConnectorRouterCreate_Response data-text="Capabilities_ConnectorRouterCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=267)*

&lt;EMPTY&gt;

### Capabilities_ConnectorRouterRoute_Response  {#Capabilities_ConnectorRouterRoute_Response data-text="Capabilities_ConnectorRouterRoute_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=417)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_ConnectorRouterRoute_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_DataCreate_Response  {#Capabilities_DataCreate_Response data-text="Capabilities_DataCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=257)*

&lt;EMPTY&gt;

### Capabilities_DataRouterCreate_Response  {#Capabilities_DataRouterCreate_Response data-text="Capabilities_DataRouterCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=297)*

&lt;EMPTY&gt;

### Capabilities_DataRouterRoute_Response  {#Capabilities_DataRouterRoute_Response data-text="Capabilities_DataRouterRoute_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=482)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_DataRouterRoute_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_DictionaryCreate_Response  {#Capabilities_DictionaryCreate_Response data-text="Capabilities_DictionaryCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=248)*

&lt;EMPTY&gt;

### Capabilities_DictionaryGet_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capabilities_DictionaryGet_Response data-text="Capabilities_DictionaryGet_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=362)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_DictionaryGet_Response.capability_type">
            <td><code>capability_type</code></td>
            <td>
                <code><a class='link' href='#CapabilityType'>CapabilityType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_DictionaryInsert_Response  {#Capabilities_DictionaryInsert_Response data-text="Capabilities_DictionaryInsert_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=346)*

&lt;EMPTY&gt;

### Capabilities_DictionaryIterateKeys_Response  {#Capabilities_DictionaryIterateKeys_Response data-text="Capabilities_DictionaryIterateKeys_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=391)*

&lt;EMPTY&gt;

### Capabilities_DictionaryRemove_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capabilities_DictionaryRemove_Response data-text="Capabilities_DictionaryRemove_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=382)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_DictionaryRemove_Response.capability_type">
            <td><code>capability_type</code></td>
            <td>
                <code><a class='link' href='#CapabilityType'>CapabilityType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_DictionaryRouterCreate_Response  {#Capabilities_DictionaryRouterCreate_Response data-text="Capabilities_DictionaryRouterCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=287)*

&lt;EMPTY&gt;

### Capabilities_DictionaryRouterRoute_Response  {#Capabilities_DictionaryRouterRoute_Response data-text="Capabilities_DictionaryRouterRoute_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=461)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_DictionaryRouterRoute_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_DirConnectorCreate_Response  {#Capabilities_DirConnectorCreate_Response data-text="Capabilities_DirConnectorCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=240)*

&lt;EMPTY&gt;

### Capabilities_DirConnectorOpen_Response  {#Capabilities_DirConnectorOpen_Response data-text="Capabilities_DirConnectorOpen_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=338)*

&lt;EMPTY&gt;

### Capabilities_DirConnectorRouterCreate_Response  {#Capabilities_DirConnectorRouterCreate_Response data-text="Capabilities_DirConnectorRouterCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=277)*

&lt;EMPTY&gt;

### Capabilities_DirConnectorRouterRoute_Response  {#Capabilities_DirConnectorRouterRoute_Response data-text="Capabilities_DirConnectorRouterRoute_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=439)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Capabilities_DirConnectorRouterRoute_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Capabilities_InstanceTokenCreate_Response  {#Capabilities_InstanceTokenCreate_Response data-text="Capabilities_InstanceTokenCreate_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=307)*

&lt;EMPTY&gt;

### ConnectorRouterDeprecated_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouterDeprecated_Route_Response data-text="ConnectorRouterDeprecated_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=152)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ConnectorRouterDeprecated_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ConnectorRouter_Route_Response  {#ConnectorRouter_Route_Response data-text="ConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=76)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ConnectorRouter_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DataRouterDeprecated_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouterDeprecated_Route_Response data-text="DataRouterDeprecated_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=214)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DataRouterDeprecated_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DataRouterDeprecated_Route_Response.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DataRouter_Route_Response  {#DataRouter_Route_Response data-text="DataRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=152)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DataRouter_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryRouterDeprecated_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouterDeprecated_Route_Response data-text="DictionaryRouterDeprecated_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=194)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryRouterDeprecated_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryRouter_Route_Response  {#DictionaryRouter_Route_Response data-text="DictionaryRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=127)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryRouter_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Get_Response data-text="Dictionary_Get_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=90)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Get_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#CapabilityDeprecated'>CapabilityDeprecated</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_LegacyExport_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_LegacyExport_Response data-text="Dictionary_LegacyExport_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=110)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_LegacyExport_Response.dictionary_ref">
            <td><code>dictionary_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Remove_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Response data-text="Dictionary_Remove_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=98)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Remove_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#CapabilityDeprecated'>CapabilityDeprecated</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirConnectorRouterDeprecated_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouterDeprecated_Route_Response data-text="DirConnectorRouterDeprecated_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=173)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DirConnectorRouterDeprecated_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirConnectorRouter_Route_Response  {#DirConnectorRouter_Route_Response data-text="DirConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=101)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DirConnectorRouter_Route_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouterResponse'>RouterResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WeakInstanceToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WeakInstanceToken data-text="WeakInstanceToken"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=117)*
<p>A token representing a component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WeakInstanceToken.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CapabilitiesError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CapabilitiesError data-text="CapabilitiesError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=201)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilitiesError.NO_SUCH_CAPABILITY">
<td><h3 id="CapabilitiesError.NO_SUCH_CAPABILITY" class="add-link hide-from-toc">NO_SUCH_CAPABILITY</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.INVALID_NAME">
<td><h3 id="CapabilitiesError.INVALID_NAME" class="add-link hide-from-toc">INVALID_NAME</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.HANDLE_DOES_NOT_REFERENCE_CAPABILITY">
<td><h3 id="CapabilitiesError.HANDLE_DOES_NOT_REFERENCE_CAPABILITY" class="add-link hide-from-toc">HANDLE_DOES_NOT_REFERENCE_CAPABILITY</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.INVALID_CAPABILITY_TYPE">
<td><h3 id="CapabilitiesError.INVALID_CAPABILITY_TYPE" class="add-link hide-from-toc">INVALID_CAPABILITY_TYPE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.UNREGISTERED_CAPABILITY">
<td><h3 id="CapabilitiesError.UNREGISTERED_CAPABILITY" class="add-link hide-from-toc">UNREGISTERED_CAPABILITY</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.INVALID_HANDLE">
<td><h3 id="CapabilitiesError.INVALID_HANDLE" class="add-link hide-from-toc">INVALID_HANDLE</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.HANDLE_ALREADY_REGISTERED">
<td><h3 id="CapabilitiesError.HANDLE_ALREADY_REGISTERED" class="add-link hide-from-toc">HANDLE_ALREADY_REGISTERED</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.INVALID_DATA">
<td><h3 id="CapabilitiesError.INVALID_DATA" class="add-link hide-from-toc">INVALID_DATA</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CapabilitiesError.INVALID_ARGS">
<td><h3 id="CapabilitiesError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
</table>

### CapabilityType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CapabilityType data-text="CapabilityType"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=12)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityType.CONNECTOR">
<td><h3 id="CapabilityType.CONNECTOR" class="add-link hide-from-toc">CONNECTOR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DIR_CONNECTOR">
<td><h3 id="CapabilityType.DIR_CONNECTOR" class="add-link hide-from-toc">DIR_CONNECTOR</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DICTIONARY">
<td><h3 id="CapabilityType.DICTIONARY" class="add-link hide-from-toc">DICTIONARY</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DATA">
<td><h3 id="CapabilityType.DATA" class="add-link hide-from-toc">DATA</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.CONNECTOR_ROUTER">
<td><h3 id="CapabilityType.CONNECTOR_ROUTER" class="add-link hide-from-toc">CONNECTOR_ROUTER</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DIR_CONNECTOR_ROUTER">
<td><h3 id="CapabilityType.DIR_CONNECTOR_ROUTER" class="add-link hide-from-toc">DIR_CONNECTOR_ROUTER</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DICTIONARY_ROUTER">
<td><h3 id="CapabilityType.DICTIONARY_ROUTER" class="add-link hide-from-toc">DICTIONARY_ROUTER</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.DATA_ROUTER">
<td><h3 id="CapabilityType.DATA_ROUTER" class="add-link hide-from-toc">DATA_ROUTER</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CapabilityType.INSTANCE_TOKEN">
<td><h3 id="CapabilityType.INSTANCE_TOKEN" class="add-link hide-from-toc">INSTANCE_TOKEN</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
</table>

### RouterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouterError data-text="RouterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=159)*
<p>The error values returned when a route operation fails.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RouterError.NOT_FOUND">
<td><h3 id="RouterError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>The router failed to find the capability.</p>
</td>
        </tr>
        <tr id="RouterError.INVALID_ARGS">
<td><h3 id="RouterError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>2</code></td>
            <td><p>The arguments provided to the function are invalid.</p>
</td>
        </tr>
        <tr id="RouterError.NOT_SUPPORTED">
<td><h3 id="RouterError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td><p>The operation is not supported.</p>
</td>
        </tr>
        <tr id="RouterError.INTERNAL">
<td><h3 id="RouterError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>4</code></td>
            <td><p>An internal error occurred.</p>
</td>
        </tr>
        <tr id="RouterError.UNKNOWN">
<td><h3 id="RouterError.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>5</code></td>
            <td><p>An unknown error occurred.</p>
</td>
        </tr>
</table>

### RouterResponse [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouterResponse data-text="RouterResponse"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=222)*
<p>The error values returned when a route operation succeeds.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RouterResponse.SUCCESS">
<td><h3 id="RouterResponse.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>1</code></td>
            <td><p>The server end has been connected to a valid object.</p>
</td>
        </tr>
        <tr id="RouterResponse.UNAVAILABLE">
<td><h3 id="RouterResponse.UNAVAILABLE" class="add-link hide-from-toc">UNAVAILABLE</h3></td>
            <td><code>2</code></td>
            <td><p>The capability was marked as unavailable.</p>
</td>
        </tr>
</table>


## **TABLES**

### CapabilitiesDictionaryRemoveRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilitiesDictionaryRemoveRequest data-text="CapabilitiesDictionaryRemoveRequest"}


*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=378)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilitiesDictionaryRemoveRequest.dictionary">
<td><h3 id="CapabilitiesDictionaryRemoveRequest.dictionary" class="add-link hide-from-toc">1</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilitiesDictionaryRemoveRequest.key">
<td><h3 id="CapabilitiesDictionaryRemoveRequest.key" class="add-link hide-from-toc">2</h3></td>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilitiesDictionaryRemoveRequest.value">
<td><h3 id="CapabilitiesDictionaryRemoveRequest.value" class="add-link hide-from-toc">3</h3></td>
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilitiesDirConnectorOpenRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilitiesDirConnectorOpenRequest data-text="CapabilitiesDirConnectorOpenRequest"}


*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=333)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilitiesDirConnectorOpenRequest.dir_connector">
<td><h3 id="CapabilitiesDirConnectorOpenRequest.dir_connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilitiesDirConnectorOpenRequest.channel">
<td><h3 id="CapabilitiesDirConnectorOpenRequest.channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilitiesDirConnectorOpenRequest.flags">
<td><h3 id="CapabilitiesDirConnectorOpenRequest.flags" class="add-link hide-from-toc">3</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Flags'>Flags</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilitiesDirConnectorOpenRequest.path">
<td><h3 id="CapabilitiesDirConnectorOpenRequest.path" class="add-link hide-from-toc">4</h3></td>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Path'>Path</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DeprecatedRouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeprecatedRouteRequest data-text="DeprecatedRouteRequest"}


*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=131)*
<p>Contains metadata on how to route a capability, and a token representing the
component that started the route.</p>
<p>The contents of <code>metadata</code> are data capabilities used by component manager
to track things like the type of the route (e.g. protocol, storage, runner,
...), the rights on a directory route, and the scope on an event stream
route. Generally an empty dictionary is safe to pass to component manager.</p>
<p>Either both fields must be set, or neither.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeprecatedRouteRequest.target">
<td><h3 id="DeprecatedRouteRequest.target" class="add-link hide-from-toc">1</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#WeakInstanceToken'>WeakInstanceToken</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DeprecatedRouteRequest.metadata">
<td><h3 id="DeprecatedRouteRequest.metadata" class="add-link hide-from-toc">2</h3></td>
            <td><code>metadata</code></td>
            <td>
                <code>client_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RouteRequest data-text="RouteRequest"}


*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=187)*
<p>Contains metadata on how to route a capability, and a token representing the
component that started the route.</p>
<p><code>metadata</code> is a dictionary, which contains data capabilities used by
component manager to track things like the type of the route (e.g. protocol,
storage, runner, ...), the rights on a directory route, and the scope on an
event stream route. Generally an empty dictionary is safe to pass to
component manager.</p>
<p>Either both fields must be set, or neither.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteRequest.metadata">
<td><h3 id="RouteRequest.metadata" class="add-link hide-from-toc">1</h3></td>
            <td><code>metadata</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Capabilities_CapabilityAssociateHandle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_CapabilityAssociateHandle_Result data-text="Capabilities_CapabilityAssociateHandle_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=496)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_CapabilityAssociateHandle_Result.response">
<td><h3 id="Capabilities_CapabilityAssociateHandle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_CapabilityAssociateHandle_Response'>Capabilities_CapabilityAssociateHandle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_CapabilityAssociateHandle_Result.err">
<td><h3 id="Capabilities_CapabilityAssociateHandle_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_CapabilityAssociateHandle_Result.framework_err">
<td><h3 id="Capabilities_CapabilityAssociateHandle_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_ConnectorCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_ConnectorCreate_Result data-text="Capabilities_ConnectorCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=229)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_ConnectorCreate_Result.response">
<td><h3 id="Capabilities_ConnectorCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorCreate_Response'>Capabilities_ConnectorCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorCreate_Result.err">
<td><h3 id="Capabilities_ConnectorCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorCreate_Result.framework_err">
<td><h3 id="Capabilities_ConnectorCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_ConnectorOpen_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_ConnectorOpen_Result data-text="Capabilities_ConnectorOpen_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=320)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_ConnectorOpen_Result.response">
<td><h3 id="Capabilities_ConnectorOpen_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorOpen_Response'>Capabilities_ConnectorOpen_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorOpen_Result.err">
<td><h3 id="Capabilities_ConnectorOpen_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorOpen_Result.framework_err">
<td><h3 id="Capabilities_ConnectorOpen_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_ConnectorRouterCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_ConnectorRouterCreate_Result data-text="Capabilities_ConnectorRouterCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=267)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_ConnectorRouterCreate_Result.response">
<td><h3 id="Capabilities_ConnectorRouterCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorRouterCreate_Response'>Capabilities_ConnectorRouterCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorRouterCreate_Result.err">
<td><h3 id="Capabilities_ConnectorRouterCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorRouterCreate_Result.framework_err">
<td><h3 id="Capabilities_ConnectorRouterCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_ConnectorRouterRoute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_ConnectorRouterRoute_Result data-text="Capabilities_ConnectorRouterRoute_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=417)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_ConnectorRouterRoute_Result.response">
<td><h3 id="Capabilities_ConnectorRouterRoute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_ConnectorRouterRoute_Response'>Capabilities_ConnectorRouterRoute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorRouterRoute_Result.err">
<td><h3 id="Capabilities_ConnectorRouterRoute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_ConnectorRouterRoute_Result.framework_err">
<td><h3 id="Capabilities_ConnectorRouterRoute_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DataCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DataCreate_Result data-text="Capabilities_DataCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=257)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DataCreate_Result.response">
<td><h3 id="Capabilities_DataCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataCreate_Response'>Capabilities_DataCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataCreate_Result.err">
<td><h3 id="Capabilities_DataCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataCreate_Result.framework_err">
<td><h3 id="Capabilities_DataCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DataGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DataGet_Result data-text="Capabilities_DataGet_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=397)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DataGet_Result.response">
<td><h3 id="Capabilities_DataGet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataGet_Result.err">
<td><h3 id="Capabilities_DataGet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataGet_Result.framework_err">
<td><h3 id="Capabilities_DataGet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DataRouterCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DataRouterCreate_Result data-text="Capabilities_DataRouterCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=297)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DataRouterCreate_Result.response">
<td><h3 id="Capabilities_DataRouterCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataRouterCreate_Response'>Capabilities_DataRouterCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataRouterCreate_Result.err">
<td><h3 id="Capabilities_DataRouterCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataRouterCreate_Result.framework_err">
<td><h3 id="Capabilities_DataRouterCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DataRouterRoute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DataRouterRoute_Result data-text="Capabilities_DataRouterRoute_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=482)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DataRouterRoute_Result.response">
<td><h3 id="Capabilities_DataRouterRoute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DataRouterRoute_Response'>Capabilities_DataRouterRoute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataRouterRoute_Result.err">
<td><h3 id="Capabilities_DataRouterRoute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DataRouterRoute_Result.framework_err">
<td><h3 id="Capabilities_DataRouterRoute_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DictionaryCreate_Result data-text="Capabilities_DictionaryCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=248)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryCreate_Result.response">
<td><h3 id="Capabilities_DictionaryCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryCreate_Response'>Capabilities_DictionaryCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryCreate_Result.err">
<td><h3 id="Capabilities_DictionaryCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryCreate_Result.framework_err">
<td><h3 id="Capabilities_DictionaryCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capabilities_DictionaryGet_Result data-text="Capabilities_DictionaryGet_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=362)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryGet_Result.response">
<td><h3 id="Capabilities_DictionaryGet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryGet_Response'>Capabilities_DictionaryGet_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryGet_Result.err">
<td><h3 id="Capabilities_DictionaryGet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryGet_Result.framework_err">
<td><h3 id="Capabilities_DictionaryGet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryInsert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DictionaryInsert_Result data-text="Capabilities_DictionaryInsert_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=346)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryInsert_Result.response">
<td><h3 id="Capabilities_DictionaryInsert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryInsert_Response'>Capabilities_DictionaryInsert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryInsert_Result.err">
<td><h3 id="Capabilities_DictionaryInsert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryInsert_Result.framework_err">
<td><h3 id="Capabilities_DictionaryInsert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryIterateKeys_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DictionaryIterateKeys_Result data-text="Capabilities_DictionaryIterateKeys_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=391)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryIterateKeys_Result.response">
<td><h3 id="Capabilities_DictionaryIterateKeys_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryIterateKeys_Response'>Capabilities_DictionaryIterateKeys_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryIterateKeys_Result.err">
<td><h3 id="Capabilities_DictionaryIterateKeys_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryIterateKeys_Result.framework_err">
<td><h3 id="Capabilities_DictionaryIterateKeys_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryRemove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capabilities_DictionaryRemove_Result data-text="Capabilities_DictionaryRemove_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=382)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryRemove_Result.response">
<td><h3 id="Capabilities_DictionaryRemove_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRemove_Response'>Capabilities_DictionaryRemove_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRemove_Result.err">
<td><h3 id="Capabilities_DictionaryRemove_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRemove_Result.framework_err">
<td><h3 id="Capabilities_DictionaryRemove_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryRouterCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DictionaryRouterCreate_Result data-text="Capabilities_DictionaryRouterCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=287)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryRouterCreate_Result.response">
<td><h3 id="Capabilities_DictionaryRouterCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRouterCreate_Response'>Capabilities_DictionaryRouterCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRouterCreate_Result.err">
<td><h3 id="Capabilities_DictionaryRouterCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRouterCreate_Result.framework_err">
<td><h3 id="Capabilities_DictionaryRouterCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DictionaryRouterRoute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DictionaryRouterRoute_Result data-text="Capabilities_DictionaryRouterRoute_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=461)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DictionaryRouterRoute_Result.response">
<td><h3 id="Capabilities_DictionaryRouterRoute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DictionaryRouterRoute_Response'>Capabilities_DictionaryRouterRoute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRouterRoute_Result.err">
<td><h3 id="Capabilities_DictionaryRouterRoute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DictionaryRouterRoute_Result.framework_err">
<td><h3 id="Capabilities_DictionaryRouterRoute_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DirConnectorCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DirConnectorCreate_Result data-text="Capabilities_DirConnectorCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=240)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DirConnectorCreate_Result.response">
<td><h3 id="Capabilities_DirConnectorCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorCreate_Response'>Capabilities_DirConnectorCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorCreate_Result.err">
<td><h3 id="Capabilities_DirConnectorCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorCreate_Result.framework_err">
<td><h3 id="Capabilities_DirConnectorCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DirConnectorOpen_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DirConnectorOpen_Result data-text="Capabilities_DirConnectorOpen_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=338)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DirConnectorOpen_Result.response">
<td><h3 id="Capabilities_DirConnectorOpen_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorOpen_Response'>Capabilities_DirConnectorOpen_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorOpen_Result.err">
<td><h3 id="Capabilities_DirConnectorOpen_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorOpen_Result.framework_err">
<td><h3 id="Capabilities_DirConnectorOpen_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DirConnectorRouterCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DirConnectorRouterCreate_Result data-text="Capabilities_DirConnectorRouterCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=277)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DirConnectorRouterCreate_Result.response">
<td><h3 id="Capabilities_DirConnectorRouterCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorRouterCreate_Response'>Capabilities_DirConnectorRouterCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorRouterCreate_Result.err">
<td><h3 id="Capabilities_DirConnectorRouterCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorRouterCreate_Result.framework_err">
<td><h3 id="Capabilities_DirConnectorRouterCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_DirConnectorRouterRoute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_DirConnectorRouterRoute_Result data-text="Capabilities_DirConnectorRouterRoute_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=439)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_DirConnectorRouterRoute_Result.response">
<td><h3 id="Capabilities_DirConnectorRouterRoute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_DirConnectorRouterRoute_Response'>Capabilities_DirConnectorRouterRoute_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorRouterRoute_Result.err">
<td><h3 id="Capabilities_DirConnectorRouterRoute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_DirConnectorRouterRoute_Result.framework_err">
<td><h3 id="Capabilities_DirConnectorRouterRoute_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Capabilities_InstanceTokenCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capabilities_InstanceTokenCreate_Result data-text="Capabilities_InstanceTokenCreate_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=307)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities_InstanceTokenCreate_Result.response">
<td><h3 id="Capabilities_InstanceTokenCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Capabilities_InstanceTokenCreate_Response'>Capabilities_InstanceTokenCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_InstanceTokenCreate_Result.err">
<td><h3 id="Capabilities_InstanceTokenCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilitiesError'>CapabilitiesError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capabilities_InstanceTokenCreate_Result.framework_err">
<td><h3 id="Capabilities_InstanceTokenCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityDeprecated [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityDeprecated data-text="CapabilityDeprecated"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=23)*
<p>A runtime capability in the component framework. These are the fundamental
types used by component manager to implement capability routing and access
control.</p>
<p>Each of these client ends is a reference to an object owned by component
manager.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityDeprecated.connector">
<td><h3 id="CapabilityDeprecated.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.dir_connector">
<td><h3 id="CapabilityDeprecated.dir_connector" class="add-link hide-from-toc">2</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.dictionary">
<td><h3 id="CapabilityDeprecated.dictionary" class="add-link hide-from-toc">3</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code>client_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.data">
<td><h3 id="CapabilityDeprecated.data" class="add-link hide-from-toc">4</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.connector_router">
<td><h3 id="CapabilityDeprecated.connector_router" class="add-link hide-from-toc">5</h3></td>
            <td><code>connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectorRouterDeprecated'>ConnectorRouterDeprecated</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.dir_connector_router">
<td><h3 id="CapabilityDeprecated.dir_connector_router" class="add-link hide-from-toc">6</h3></td>
            <td><code>dir_connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnectorRouterDeprecated'>DirConnectorRouterDeprecated</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.dictionary_router">
<td><h3 id="CapabilityDeprecated.dictionary_router" class="add-link hide-from-toc">7</h3></td>
            <td><code>dictionary_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DictionaryRouterDeprecated'>DictionaryRouterDeprecated</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityDeprecated.data_router">
<td><h3 id="CapabilityDeprecated.data_router" class="add-link hide-from-toc">8</h3></td>
            <td><code>data_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DataRouterDeprecated'>DataRouterDeprecated</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectorRouterDeprecated_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouterDeprecated_Route_Result data-text="ConnectorRouterDeprecated_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=152)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectorRouterDeprecated_Route_Result.response">
<td><h3 id="ConnectorRouterDeprecated_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConnectorRouterDeprecated_Route_Response'>ConnectorRouterDeprecated_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectorRouterDeprecated_Route_Result.err">
<td><h3 id="ConnectorRouterDeprecated_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectorRouterDeprecated_Route_Result.framework_err">
<td><h3 id="ConnectorRouterDeprecated_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConnectorRouter_Route_Result data-text="ConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectorRouter_Route_Result.response">
<td><h3 id="ConnectorRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConnectorRouter_Route_Response'>ConnectorRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectorRouter_Route_Result.err">
<td><h3 id="ConnectorRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectorRouter_Route_Result.framework_err">
<td><h3 id="ConnectorRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Data [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Data data-text="Data"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=27)*
<p>Static data which may be put in a dictionary or returned by a router. This
is useful for setting values in the metadata of a <code>RouteRequest</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Data.bytes">
<td><h3 id="Data.bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;:8192</code>
            </td>
            <td></td>
        </tr>
        <tr id="Data.string">
<td><h3 id="Data.string" class="add-link hide-from-toc">2</h3></td>
            <td><code>string</code></td>
            <td>
                <code>string:8192</code>
            </td>
            <td></td>
        </tr>
        <tr id="Data.int64">
<td><h3 id="Data.int64" class="add-link hide-from-toc">3</h3></td>
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Data.uint64">
<td><h3 id="Data.uint64" class="add-link hide-from-toc">4</h3></td>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### DataRouterDeprecated_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouterDeprecated_Route_Result data-text="DataRouterDeprecated_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=214)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataRouterDeprecated_Route_Result.response">
<td><h3 id="DataRouterDeprecated_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataRouterDeprecated_Route_Response'>DataRouterDeprecated_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataRouterDeprecated_Route_Result.err">
<td><h3 id="DataRouterDeprecated_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataRouterDeprecated_Route_Result.framework_err">
<td><h3 id="DataRouterDeprecated_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DataRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataRouter_Route_Result data-text="DataRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=152)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataRouter_Route_Result.response">
<td><h3 id="DataRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DataRouter_Route_Response'>DataRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataRouter_Route_Result.err">
<td><h3 id="DataRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataRouter_Route_Result.framework_err">
<td><h3 id="DataRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryRouterDeprecated_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouterDeprecated_Route_Result data-text="DictionaryRouterDeprecated_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=194)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryRouterDeprecated_Route_Result.response">
<td><h3 id="DictionaryRouterDeprecated_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryRouterDeprecated_Route_Response'>DictionaryRouterDeprecated_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryRouterDeprecated_Route_Result.err">
<td><h3 id="DictionaryRouterDeprecated_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryRouterDeprecated_Route_Result.framework_err">
<td><h3 id="DictionaryRouterDeprecated_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DictionaryRouter_Route_Result data-text="DictionaryRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=127)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryRouter_Route_Result.response">
<td><h3 id="DictionaryRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryRouter_Route_Response'>DictionaryRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryRouter_Route_Result.err">
<td><h3 id="DictionaryRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryRouter_Route_Result.framework_err">
<td><h3 id="DictionaryRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Get_Result data-text="Dictionary_Get_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Get_Result.response">
<td><h3 id="Dictionary_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Get_Response'>Dictionary_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Get_Result.framework_err">
<td><h3 id="Dictionary_Get_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_LegacyExport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_LegacyExport_Result data-text="Dictionary_LegacyExport_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=110)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_LegacyExport_Result.response">
<td><h3 id="Dictionary_LegacyExport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_LegacyExport_Response'>Dictionary_LegacyExport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_LegacyExport_Result.framework_err">
<td><h3 id="Dictionary_LegacyExport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Remove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Result data-text="Dictionary_Remove_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=98)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Remove_Result.response">
<td><h3 id="Dictionary_Remove_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Remove_Response'>Dictionary_Remove_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Remove_Result.framework_err">
<td><h3 id="Dictionary_Remove_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DirConnectorRouterDeprecated_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouterDeprecated_Route_Result data-text="DirConnectorRouterDeprecated_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=173)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirConnectorRouterDeprecated_Route_Result.response">
<td><h3 id="DirConnectorRouterDeprecated_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DirConnectorRouterDeprecated_Route_Response'>DirConnectorRouterDeprecated_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirConnectorRouterDeprecated_Route_Result.err">
<td><h3 id="DirConnectorRouterDeprecated_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirConnectorRouterDeprecated_Route_Result.framework_err">
<td><h3 id="DirConnectorRouterDeprecated_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DirConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DirConnectorRouter_Route_Result data-text="DirConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/capabilities.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirConnectorRouter_Route_Result.response">
<td><h3 id="DirConnectorRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DirConnectorRouter_Route_Response'>DirConnectorRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirConnectorRouter_Route_Result.err">
<td><h3 id="DirConnectorRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirConnectorRouter_Route_Result.framework_err">
<td><h3 id="DirConnectorRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DATA_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=14">MAX_DATA_LENGTH</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
