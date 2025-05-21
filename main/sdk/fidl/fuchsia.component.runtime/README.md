<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.runtime

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## CapabilityFactory {#CapabilityFactory}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=276)*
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
                <code>client_end:<a class='link' href='#ConnectorRouter'>ConnectorRouter</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#ConnectorRouter'>ConnectorRouter</a></code>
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
                <code>client_end:<a class='link' href='#DataRouter'>DataRouter</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DataRouter'>DataRouter</a></code>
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
                <code>client_end:<a class='link' href='#DictionaryRouter'>DictionaryRouter</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryRouter'>DictionaryRouter</a></code>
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
                <code>client_end:<a class='link' href='#DirReceiver'>DirReceiver</a></code>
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
                <code>client_end:<a class='link' href='#DirConnectorRouter'>DirConnectorRouter</a></code>
            </td>
        </tr>
        <tr>
            <td><code>router_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DirConnectorRouter'>DirConnectorRouter</a></code>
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=146)*
<p>A factory for <code>Connector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#ConnectorRouter.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#ConnectorRouter.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#ConnectorRouter.Route}

<p>Attempts to produce a <code>Connector</code> capability from this
<code>ConnectorRouter</code>. This will return:</p>
<ul>
<li>A <code>Connector</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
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
            <td><code>connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Connector'>Connector</a></code>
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

## DataRouter {#DataRouter}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=209)*
<p>A factory for <code>Data</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DataRouter.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DataRouter.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DataRouter.Route}

<p>Attempts to produce a <code>Data</code> capability from this
<code>DataRouter</code>. This will return:</p>
<ul>
<li>A <code>Data</code> value if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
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

## Dictionary {#Dictionary}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=83)*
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
                <code><a class='link' href='#Capability'>Capability</a></code>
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=126)*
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
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryKeyIterator_GetNext_Result'>DictionaryKeyIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryRouter {#DictionaryRouter}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=188)*
<p>A factory for <code>Dictionary</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DictionaryRouter.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DictionaryRouter.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DictionaryRouter.Route}

<p>Attempts to produce a <code>Dictionary</code> capability from this
<code>DictionaryRouter</code>. This will return:</p>
<ul>
<li>A <code>Dictionary</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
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
            <td><code>dictionary_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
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

## DirConnector {#DirConnector}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=61)*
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=167)*
<p>A factory for <code>DirConnector</code> capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone {#DirConnectorRouter.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#DirConnectorRouter.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Route {#DirConnectorRouter.Route}

<p>Attempts to produce a <code>DirConnector</code> capability from this
<code>DirConnectorRouter</code>. This will return:</p>
<ul>
<li>A <code>DirConnector</code> if the operation is successful.</li>
<li>An empty value if there is no issue found but the capability is not
being provided (for example, an optional route ended in an offer from
void).</li>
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
            <td><code>dir_connector_server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#DirConnector'>DirConnector</a></code>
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

## DirReceiver {#DirReceiver}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=73)*
<p>A <code>DirReceiver</code> represents the receiving end of a connection to a
capability.</p>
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
</table>


## Receiver {#Receiver}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=49)*
<p>A <code>Receiver</code> represents the receiving end of a connection to a capability.</p>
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

### ConnectorRouter_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouter_Route_Response data-text="ConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=160)*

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

### DataRouter_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouter_Route_Response data-text="DataRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=222)*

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
        <tr id="DataRouter_Route_Response.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryKeyIterator_GetNext_Response  {#DictionaryKeyIterator_GetNext_Response data-text="DictionaryKeyIterator_GetNext_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=129)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryKeyIterator_GetNext_Response.keys">
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryRouter_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouter_Route_Response data-text="DictionaryRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=202)*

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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=100)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Get_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_LegacyExport_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_LegacyExport_Response data-text="Dictionary_LegacyExport_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=120)*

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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=108)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Remove_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirConnectorRouter_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouter_Route_Response data-text="DirConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=181)*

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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=259)*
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

### RouterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouterError data-text="RouterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=240)*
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

*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=230)*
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

### RouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RouteRequest data-text="RouteRequest"}


*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=268)*
<p>Contains metadata on how to route a capability, and a token representing the
component that started the route.</p>
<p>Either both fields must be set, or neither.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteRequest.target">
<td><h3 id="RouteRequest.target" class="add-link hide-from-toc">1</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#WeakInstanceToken'>WeakInstanceToken</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RouteRequest.metadata">
<td><h3 id="RouteRequest.metadata" class="add-link hide-from-toc">2</h3></td>
            <td><code>metadata</code></td>
            <td>
                <code>client_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capability data-text="Capability"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=23)*
<p>A runtime capability in the component framework. These are the fundamental
types used by component manager to implement capability routing and access
control.</p>
<p>Each of these client ends is a reference to an object owned by component
manager.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capability.connector">
<td><h3 id="Capability.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_connector">
<td><h3 id="Capability.dir_connector" class="add-link hide-from-toc">2</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dictionary">
<td><h3 id="Capability.dictionary" class="add-link hide-from-toc">3</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code>client_end:<a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data">
<td><h3 id="Capability.data" class="add-link hide-from-toc">4</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.connector_router">
<td><h3 id="Capability.connector_router" class="add-link hide-from-toc">5</h3></td>
            <td><code>connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectorRouter'>ConnectorRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_connector_router">
<td><h3 id="Capability.dir_connector_router" class="add-link hide-from-toc">6</h3></td>
            <td><code>dir_connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnectorRouter'>DirConnectorRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dictionary_router">
<td><h3 id="Capability.dictionary_router" class="add-link hide-from-toc">7</h3></td>
            <td><code>dictionary_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DictionaryRouter'>DictionaryRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data_router">
<td><h3 id="Capability.data_router" class="add-link hide-from-toc">8</h3></td>
            <td><code>data_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DataRouter'>DataRouter</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouter_Route_Result data-text="ConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=160)*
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
                <code><a class='link' href='#RouterError'>RouterError</a></code>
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=137)*
<p>Static data which may be put in a dictionary. This is useful for setting
values in the metadata of a <code>RouteRequest</code>.</p>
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

### DataRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouter_Route_Result data-text="DataRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=222)*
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
                <code><a class='link' href='#RouterError'>RouterError</a></code>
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

### DictionaryKeyIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DictionaryKeyIterator_GetNext_Result data-text="DictionaryKeyIterator_GetNext_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=129)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryKeyIterator_GetNext_Result.response">
<td><h3 id="DictionaryKeyIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryKeyIterator_GetNext_Response'>DictionaryKeyIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryKeyIterator_GetNext_Result.framework_err">
<td><h3 id="DictionaryKeyIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouter_Route_Result data-text="DictionaryRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=202)*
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
                <code><a class='link' href='#RouterError'>RouterError</a></code>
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=100)*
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=120)*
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
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=108)*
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

### DirConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouter_Route_Result data-text="DirConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.runtime/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.runtime/factory.fidl;l=181)*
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
                <code><a class='link' href='#RouterError'>RouterError</a></code>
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
