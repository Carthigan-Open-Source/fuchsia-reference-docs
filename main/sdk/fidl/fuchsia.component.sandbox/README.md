<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.sandbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## **PROTOCOLS**

## CapabilityStore {#CapabilityStore}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=174)*
<p>Protocol that represents the concept of a &quot;capability store&quot;, a repository
for [Capability]s that are held by the component framework runtime.</p>
<p>[CapabilityStore] serves as the main bridge between the component runtime and clients
that enables them to operate on and exchange [Capability]s. A [CapabilityStore] instance
contains a set of [Capability]s, each of which has a [CapabilityId] assigned by the client.</p>
<p>Normally, a program would not exchange a [CapabilityStore] or [CapabilityId] with other
programs -- a [CapabilityStore] connection and its enclosed capabilities are intended to
be &quot;local&quot; to a program. Instead, if a program wishes to exchange a [Capability] with other
programs, it should [Export] the [Capability] out of the store, send the [Capability] to the
target program, which can then [Import] the capability into its own store.</p>
<p>[CapabilityStore] is also used to manage capability lifetimes. The lifetime of a capability is
scoped to the [CapabilityStore] in which it resides; i.e. to drop the [CapabilityStore]
connections to release the capabilities instead it. In addition, [CapabilityStore] supports a
[Drop] API to drop an individual [Capability] reference. (Note that it is possible for a
some capabilities, like [DictionaryRef], to have multiple references, in which case all of
the references must be dropped for the underlying resource to be released.)</p>
<p>A note about semantics: the [CapabilityStore] APIs do not return [CapabilityId]s, because
[CapabilityId]s are assigned by the client. Instead, when a method would semantically return
a capability, this is expressed by taking the destination [CapabilityId] as an output parameter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### ConnectorCreate {#CapabilityStore.ConnectorCreate}

<p>Creates a [Connector] from a [Receiver]. Incoming connections to the [Connector] will be
dispatched to this [Receiver].</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>id</code> already exists in this store.</li>
</ul>



#### Request {#CapabilityStore.ConnectorCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.ConnectorCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_ConnectorCreate_Result'>CapabilityStore_ConnectorCreate_Result</a></code>
            </td>
        </tr>
</table>

### ConnectorOpen {#CapabilityStore.ConnectorOpen}

<p>Open a connection from the provided [Connector] capability that will be dispatched to
the [Receiver] on the other end.</p>
<p>If there is an error, it will be reported as a zx.Status epitaph on <code>server_end</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a connector capability.</li>
</ul>



#### Request {#CapabilityStore.ConnectorOpen_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.ConnectorOpen_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_ConnectorOpen_Result'>CapabilityStore_ConnectorOpen_Result</a></code>
            </td>
        </tr>
</table>

### CreateServiceAggregate {#CapabilityStore.CreateServiceAggregate}

<p>Creates a new DirConnector that forwards open requests to a set of
sources.</p>



#### Request {#CapabilityStore.CreateServiceAggregate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>sources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AggregateSource'>AggregateSource</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.CreateServiceAggregate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_CreateServiceAggregate_Result'>CapabilityStore_CreateServiceAggregate_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryCopy {#CapabilityStore.DictionaryCopy}

<p>Create a new dictionary that contains a duplicate of all the entries in
the dictionary with <code>id</code>, assigning <code>dest_id</code> to the new dictionary.
The runtime of this method is linear in the number of top-level entries
in the dictionary.</p>
<p>For example, if the dictionary contains nested dictionaries, the newly
created dictionary will contain references to those same nested
dictionaries because the entries are duplicated rather than deep-copied.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>dest_id</code> already exists in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
<li><code>NOT_DUPLICATABLE</code> if one of the capabilities in <code>id</code> could not be duplicated.</li>
</ul>



#### Request {#CapabilityStore.DictionaryCopy_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dest_id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryCopy_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryCopy_Result'>CapabilityStore_DictionaryCopy_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryCreate {#CapabilityStore.DictionaryCreate}

<p>Creates a new empty dictionary in this <a class='link' href='#CapabilityStore'>CapabilityStore</a> with client-assigned <code>id</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>id</code> already exists in this store.</li>
</ul>



#### Request {#CapabilityStore.DictionaryCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryCreate_Result'>CapabilityStore_DictionaryCreate_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryDrain {#CapabilityStore.DictionaryDrain}

<p>Removes all the entries in this dictionary, returning them in <code>contents</code> if provided.
If <code>contents</code> is not provided, all the items are discarded without enumerating them.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
</ul>



#### Request {#CapabilityStore.DictionaryDrain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryDrainIterator'>DictionaryDrainIterator</a>?</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryDrain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryDrain_Result'>CapabilityStore_DictionaryDrain_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryEnumerate {#CapabilityStore.DictionaryEnumerate}

<p>Enumerates the items (keys and values) in the dictionary with <code>id</code>.</p>
<p>Creates a duplicate of each value (capability). If a value could not be duplicated,
the value will be null.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
</ul>



#### Request {#CapabilityStore.DictionaryEnumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryEnumerateIterator'>DictionaryEnumerateIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryEnumerate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryEnumerate_Result'>CapabilityStore_DictionaryEnumerate_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryGet {#CapabilityStore.DictionaryGet}

<p>Get a duplicate of a capability from the dictionary with <code>id</code>, which is
loaded into <code>dest_id</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a recognized capability id in this store.</li>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>dest_id</code> already exists in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
<li><code>INVALID_KEY</code> if <code>item.key</code> was invalid.</li>
<li><code>ITEM_NOT_FOUND</code> if the dictionary does not contain <code>key</code>.</li>
<li><code>NOT_DUPLICATABLE</code> if the capability could not be duplicated.</li>
</ul>



#### Request {#CapabilityStore.DictionaryGet_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dest_id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryGet_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryGet_Result'>CapabilityStore_DictionaryGet_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryInsert {#CapabilityStore.DictionaryInsert}

<p>Inserts <code>item</code> into the dictionary with <code>id</code>. <code>item.value</code> is moved into the dictionary and
its id is released if this call succeeds.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
<li><code>INVALID_KEY</code> if <code>item.key</code> was invalid.</li>
<li><code>ITEM_ALREADY_EXISTS</code> if the dictionary already contains an item with <code>item.key</code>.</li>
</ul>



#### Request {#CapabilityStore.DictionaryInsert_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>item</code></td>
            <td>
                <code><a class='link' href='#DictionaryItem'>DictionaryItem</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryInsert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryInsert_Result'>CapabilityStore_DictionaryInsert_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryKeys {#CapabilityStore.DictionaryKeys}

<p>Enumerates the keys in the dictionary with <code>id</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
</ul>



#### Request {#CapabilityStore.DictionaryKeys_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#DictionaryKeysIterator'>DictionaryKeysIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryKeys_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryKeys_Result'>CapabilityStore_DictionaryKeys_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryLegacyExport {#CapabilityStore.DictionaryLegacyExport}

<p>Binds a channel to the dictionary with <code>id</code>. The channel can
be re-imported into a [CapabilityStore] with [DictionaryImportLegacy].</p>
<p>This is a legacy API to support backward compatibility with APIs that take a [Dictionary]
channel.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
</ul>



#### Request {#CapabilityStore.DictionaryLegacyExport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryLegacyExport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryLegacyExport_Result'>CapabilityStore_DictionaryLegacyExport_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryLegacyImport {#CapabilityStore.DictionaryLegacyImport}

<p>Imports a dictionary in the form of a channel.</p>
<p>This is a legacy API to support backward compatibility with APIs that take a [Dictionary]
channel.</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>id</code> already exists in this store.</li>
<li><code>BAD_CAPABILITY</code> if <code>client_end</code> was not a valid dictionary channel.</li>
</ul>



#### Request {#CapabilityStore.DictionaryLegacyImport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>client_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryLegacyImport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryLegacyImport_Result'>CapabilityStore_DictionaryLegacyImport_Result</a></code>
            </td>
        </tr>
</table>

### DictionaryRemove {#CapabilityStore.DictionaryRemove}

<p>Removes a key from the dictionary with <code>id</code>. If <code>dest_id</code> is present, loads the value
into it, otherwise discards the value.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>dest_id</code> already exists in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a dictionary.</li>
<li><code>INVALID_KEY</code> if <code>key</code> was invalid.</li>
<li><code>ITEM_NOT_FOUND</code> if the dictionary does not contain the key.</li>
</ul>



#### Request {#CapabilityStore.DictionaryRemove_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dest_id</code></td>
            <td>
                <code><a class='link' href='#WrappedCapabilityId'>WrappedCapabilityId</a>?</code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DictionaryRemove_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryRemove_Result'>CapabilityStore_DictionaryRemove_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorCreate {#CapabilityStore.DirConnectorCreate}

<p>Creates a [DirConnector] from a [DirReceiver]. Incoming connections to the [DirConnector]
will be dispatched to this [DirReceiver].</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>id</code> already exists in this store.</li>
</ul>



#### Request {#CapabilityStore.DirConnectorCreate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>receiver</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirReceiver'>DirReceiver</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DirConnectorCreate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DirConnectorCreate_Result'>CapabilityStore_DirConnectorCreate_Result</a></code>
            </td>
        </tr>
</table>

### DirConnectorOpen {#CapabilityStore.DirConnectorOpen}

<p>Open a connection from the provided [DirConnector] capability that will
be dispatched to the [DirReceiver] on the other end. The <code>id</code> and
<code>server_end</code> arguments are required, and the <code>flags</code> and <code>path</code>
arguments are optional (a path of <code>.</code> will be used if one is not
otherwise set).</p>
<p>If there was an error making the connection, it will be reported as a zx.Status
epitaph on <code>server_end</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>WRONG_TYPE</code> if <code>id</code> was not a connector capability.</li>
</ul>



#### Request {#CapabilityStore.DirConnectorOpen_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreDirConnectorOpenRequest'>CapabilityStoreDirConnectorOpenRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.DirConnectorOpen_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DirConnectorOpen_Result'>CapabilityStore_DirConnectorOpen_Result</a></code>
            </td>
        </tr>
</table>

### Drop {#CapabilityStore.Drop}

<p>Drops the capability with <code>id</code> from this <a class='link' href='#CapabilityStore'>CapabilityStore</a>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
</ul>



#### Request {#CapabilityStore.Drop_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.Drop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Drop_Result'>CapabilityStore_Drop_Result</a></code>
            </td>
        </tr>
</table>

### Duplicate {#CapabilityStore.Duplicate}

<p>Duplicates the capability with <code>id</code> to <code>dest_id</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>dest_id</code> already exists in this store.</li>
<li><code>NOT_DUPLICATABLE</code> if <code>id</code> could not be duplicated.</li>
</ul>



#### Request {#CapabilityStore.Duplicate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dest_id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.Duplicate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Duplicate_Result'>CapabilityStore_Duplicate_Result</a></code>
            </td>
        </tr>
</table>

### Export {#CapabilityStore.Export}

<p>Exports the capability with the client-assigned identifier <code>id</code> to
<code>capability</code>. This operation removes the capability from the store. If
this is not desired, [Duplicate] the capability first.</p>
<p>Errors:</p>
<ul>
<li><code>ID_NOT_FOUND</code> if <code>id</code> was not a valid capability id in this store.</li>
</ul>



#### Request {#CapabilityStore.Export_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.Export_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Export_Result'>CapabilityStore_Export_Result</a></code>
            </td>
        </tr>
</table>

### Import {#CapabilityStore.Import}

<p>Imports <code>capability</code> into this store with the client-assigned <code>id</code>.</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if a capability with <code>id</code> already exists in this store.</li>
<li><code>BAD_CAPABILITY</code> if <code>capability</code> was not a valid [Capability].</li>
</ul>



#### Request {#CapabilityStore.Import_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#NewCapabilityId'>NewCapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr>
</table>


#### Response {#CapabilityStore.Import_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Import_Result'>CapabilityStore_Import_Result</a></code>
            </td>
        </tr>
</table>

## ConnectorRouter {#ConnectorRouter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=587)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#ConnectorRouter.Route}




#### Request {#ConnectorRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=624)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DataRouter.Route}




#### Request {#DataRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=124)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## DictionaryDrainIterator {#DictionaryDrainIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=523)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryDrainIterator.GetNext}

<p>Returns the next batch of results for a [Dictionary.Drain] call, returning up to
<code>limit</code> results. <code>limit</code> can be at most [MAX_DICTIONARY_ITERATOR_CHUNK].</p>
<p>Each returned capability will be assigned a monotonically increasing [CapabilityId] starting
from <code>start_id</code>.</p>
<p>In addition to the <code>items</code>, returns <code>end_id</code>, which is one more than the highest id reserved
by [GetNext]. <code>end_id</code> can be used as the <code>start_id</code> for the next call to [GetNext].</p>
<p>If [GetNext] returns an error, the server will also close the channel.</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if some id in the range <code>[start_id, limit)</code> already exists in this
store.</li>
<li><code>INVALID_ARGS</code> if <code>limit</code> was <code>0</code> or greater than <code>MAX_DICTIONARY_ITERATOR_CHUNK</code>.</li>
</ul>



#### Request {#DictionaryDrainIterator.GetNext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>limit</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#DictionaryDrainIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryDrainIterator_GetNext_Result'>DictionaryDrainIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryEnumerateIterator {#DictionaryEnumerateIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=492)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryEnumerateIterator.GetNext}

<p>Returns the next batch of results for a [Dictionary.Enumerate] call, returning up to
<code>limit</code> results. <code>limit</code> can be at most [MAX_DICTIONARY_ITERATOR_CHUNK].</p>
<p>The value of each of <code>items</code> is a duplicate of the original capability
([CapabilityStore.Duplicate]), unless it could not be duplicated, it which case it will
be null.</p>
<p>Each returned capability will be assigned a monotonically increasing [CapabilityId] starting
from <code>start_id</code>.</p>
<p>In addition to the <code>items</code>, returns <code>end_id</code>, which is one more than the highest id reserved
by [GetNext]. <code>end_id</code> can be used as the <code>start_id</code> for the next call to [GetNext].</p>
<p>If [GetNext] returns an error, the server will also close the channel.</p>
<p>Errors:</p>
<ul>
<li><code>ID_ALREADY_EXISTS</code> if some id in the range <code>[start_id, limit)</code> already exists in this
store.</li>
<li><code>INVALID_ARGS</code> if <code>limit</code> was <code>0</code> or greater than <code>MAX_DICTIONARY_ITERATOR_CHUNK</code>.</li>
</ul>



#### Request {#DictionaryEnumerateIterator.GetNext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>limit</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#DictionaryEnumerateIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryEnumerateIterator_GetNext_Result'>DictionaryEnumerateIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryKeysIterator {#DictionaryKeysIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=485)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryKeysIterator.GetNext}




#### Request {#DictionaryKeysIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DictionaryKeysIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryKeysIterator_GetNext_Result'>DictionaryKeysIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryRouter {#DictionaryRouter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=596)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DictionaryRouter.Route}




#### Request {#DictionaryRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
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

## DirConnectorRouter {#DirConnectorRouter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=633)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DirConnectorRouter.Route}




#### Request {#DirConnectorRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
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

## DirEntryRouter {#DirEntryRouter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=615)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DirEntryRouter.Route}




#### Request {#DirEntryRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DirEntryRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DirEntryRouter_Route_Result'>DirEntryRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## DirReceiver {#DirReceiver}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=653)*
<p>A receiver is served by components and allows them to receive directory channels
framework.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Receive {#DirReceiver.Receive}

<p>Sends a directory channel to this receiver.</p>
<p>The server should implement this method by forwarding <code>channel</code> to a vfs instance
of the language appropriate <code>vfs</code> library.</p>



#### Request {#DirReceiver.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DirReceiverReceiveRequest'>DirReceiverReceiveRequest</a></code>
            </td>
        </tr>
</table>


## DirectoryRouter {#DirectoryRouter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=606)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#DirectoryRouter.Route}




#### Request {#DirectoryRouter.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#DirectoryRouter.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DirectoryRouter_Route_Result'>DirectoryRouter_Route_Result</a></code>
            </td>
        </tr>
</table>

## Receiver {#Receiver}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=644)*
<p>A receiver is served by components and allows them to receive channels
from the framework.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Receive {#Receiver.Receive}

<p>Sends a channel to this receiver.</p>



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

### CapabilityStore_ConnectorCreate_Response  {#CapabilityStore_ConnectorCreate_Response data-text="CapabilityStore_ConnectorCreate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=229)*

&lt;EMPTY&gt;

### CapabilityStore_ConnectorOpen_Response  {#CapabilityStore_ConnectorOpen_Response data-text="CapabilityStore_ConnectorOpen_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=243)*

&lt;EMPTY&gt;

### CapabilityStore_CreateServiceAggregate_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStore_CreateServiceAggregate_Response data-text="CapabilityStore_CreateServiceAggregate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=421)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CapabilityStore_CreateServiceAggregate_Response.aggregate_dir_connector">
            <td><code>aggregate_dir_connector</code></td>
            <td>
                <code><a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CapabilityStore_DictionaryCopy_Response  {#CapabilityStore_DictionaryCopy_Response data-text="CapabilityStore_DictionaryCopy_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=378)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryCreate_Response  {#CapabilityStore_DictionaryCreate_Response data-text="CapabilityStore_DictionaryCreate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=283)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryDrain_Response  {#CapabilityStore_DictionaryDrain_Response data-text="CapabilityStore_DictionaryDrain_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=415)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryEnumerate_Response  {#CapabilityStore_DictionaryEnumerate_Response data-text="CapabilityStore_DictionaryEnumerate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=403)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryGet_Response  {#CapabilityStore_DictionaryGet_Response data-text="CapabilityStore_DictionaryGet_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=342)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryInsert_Response  {#CapabilityStore_DictionaryInsert_Response data-text="CapabilityStore_DictionaryInsert_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=325)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryKeys_Response  {#CapabilityStore_DictionaryKeys_Response data-text="CapabilityStore_DictionaryKeys_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=389)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryLegacyExport_Response  {#CapabilityStore_DictionaryLegacyExport_Response data-text="CapabilityStore_DictionaryLegacyExport_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=311)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryLegacyImport_Response  {#CapabilityStore_DictionaryLegacyImport_Response data-text="CapabilityStore_DictionaryLegacyImport_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=297)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryRemove_Response  {#CapabilityStore_DictionaryRemove_Response data-text="CapabilityStore_DictionaryRemove_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=358)*

&lt;EMPTY&gt;

### CapabilityStore_DirConnectorCreate_Response  {#CapabilityStore_DirConnectorCreate_Response data-text="CapabilityStore_DirConnectorCreate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=254)*

&lt;EMPTY&gt;

### CapabilityStore_DirConnectorOpen_Response  {#CapabilityStore_DirConnectorOpen_Response data-text="CapabilityStore_DirConnectorOpen_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=274)*

&lt;EMPTY&gt;

### CapabilityStore_Drop_Response  {#CapabilityStore_Drop_Response data-text="CapabilityStore_Drop_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=194)*

&lt;EMPTY&gt;

### CapabilityStore_Duplicate_Response  {#CapabilityStore_Duplicate_Response data-text="CapabilityStore_Duplicate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=185)*

&lt;EMPTY&gt;

### CapabilityStore_Export_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStore_Export_Response data-text="CapabilityStore_Export_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=205)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CapabilityStore_Export_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CapabilityStore_Import_Response  {#CapabilityStore_Import_Response data-text="CapabilityStore_Import_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=218)*

&lt;EMPTY&gt;

### Connector [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Connector data-text="Connector"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=32)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Connector.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryDrainIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryDrainIterator_GetNext_Response data-text="DictionaryDrainIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=543)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryDrainIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryItem'>DictionaryItem</a>&gt;:128</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryDrainIterator_GetNext_Response.end_id">
            <td><code>end_id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryEnumerateIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryEnumerateIterator_GetNext_Response data-text="DictionaryEnumerateIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=516)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryOptionalItem'>DictionaryOptionalItem</a>&gt;:128</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Response.end_id">
            <td><code>end_id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryItem  {#DictionaryItem data-text="DictionaryItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=83)*
<p>A key-value pair in a <a class='link' href='#DictionaryRef'>DictionaryRef</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryItem.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryItem.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryKeysIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryKeysIterator_GetNext_Response data-text="DictionaryKeysIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=486)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryKeysIterator_GetNext_Response.keys">
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryKey'>DictionaryKey</a>&gt;:128</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryOptionalItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryOptionalItem data-text="DictionaryOptionalItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=92)*
<p>A key-value pair in a <a class='link' href='#DictionaryRef'>DictionaryRef</a>, where the value may be elided.
This is useful for APIs that may wish to omit the value, for example if it could not be
duplicated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryOptionalItem.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryOptionalItem.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#WrappedCapabilityId'>WrappedCapabilityId</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryRef [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRef data-text="DictionaryRef"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=47)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryRef.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirConnector [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnector data-text="DirConnector"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=37)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DirConnector.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirEntry data-text="DirEntry"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=42)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DirEntry.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InstanceToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InstanceToken data-text="InstanceToken"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=552)*
<p>Represents an instance in the component tree, either a component
instance or component manager's instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InstanceToken.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProtocolPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtocolPayload data-text="ProtocolPayload"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=667)*
<p>Contains a protocol open request.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProtocolPayload.channel">
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Unavailable  {#Unavailable data-text="Unavailable"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=583)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

&lt;EMPTY&gt;

### Unit  {#Unit data-text="Unit"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=52)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

&lt;EMPTY&gt;

### WrappedCapabilityId  {#WrappedCapabilityId data-text="WrappedCapabilityId"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=142)*
<p>A [CapabilityId] wrapped in a struct. This is useful for putting a [CapabilityId] in a <code>box&lt;&gt;</code>,
which FIDL does not allow for pure integral types.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WrappedCapabilityId.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Availability [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Availability data-text="Availability"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/availability.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/availability.fidl;l=17)*
<p>Describes the expected availability of the capability.</p>
<p>Some capabilities may not be present on all system configurations. In those
cases, the availability will be declared as <code>OPTIONAL</code> along the chains of
exposes/offers/uses, and the capability would be routed from <code>void</code> on
system configurations where it does not make sense to route or provide a
particular capability (e.g. graphical capabilities on a headless system).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Availability.REQUIRED">
<td><h3 id="Availability.REQUIRED" class="add-link hide-from-toc">REQUIRED</h3></td>
            <td><code>1</code></td>
            <td><p>The capability must be available. Failure to route the capability is an
error.</p>
</td>
        </tr>
        <tr id="Availability.OPTIONAL">
<td><h3 id="Availability.OPTIONAL" class="add-link hide-from-toc">OPTIONAL</h3></td>
            <td><code>2</code></td>
            <td><p>Inside a use declaration: the component can function if it fails to
obtain the capability.</p>
<p>Inside an offer/expose declaration: the capability may not be available
in some system configurations. As a corollary, the target component must
not have a required dependency on the capability.</p>
</td>
        </tr>
        <tr id="Availability.SAME_AS_TARGET">
<td><h3 id="Availability.SAME_AS_TARGET" class="add-link hide-from-toc">SAME_AS_TARGET</h3></td>
            <td><code>3</code></td>
            <td><p>If the target of the corresponding offer or expose declaration requires
the capability, then the behavior is equivalent to required. If the
target has an optional dependency on the capability, then the behavior
is equivalent to optional. This is useful for container components that
would like to change their routing availability based on ones inside.</p>
<p>This value is not allowed inside a use declaration.</p>
</td>
        </tr>
        <tr id="Availability.TRANSITIONAL">
<td><h3 id="Availability.TRANSITIONAL" class="add-link hide-from-toc">TRANSITIONAL</h3></td>
            <td><code>4</code></td>
            <td><p>The source may omit the route completely without even having to route
from <code>void</code>.</p>
<p><a class='link' href='#TRANSITIONAL'>TRANSITIONAL</a> is used for soft transitions that introduce new
capabilities.</p>
</td>
        </tr>
</table>

### CapabilityStoreError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CapabilityStoreError data-text="CapabilityStoreError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=428)*
<p>Error returned from methods in [CapabilityStore].</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityStoreError.ID_NOT_FOUND">
<td><h3 id="CapabilityStoreError.ID_NOT_FOUND" class="add-link hide-from-toc">ID_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>A capability was not found matching the given key or [CapabilityId].</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.ID_ALREADY_EXISTS">
<td><h3 id="CapabilityStoreError.ID_ALREADY_EXISTS" class="add-link hide-from-toc">ID_ALREADY_EXISTS</h3></td>
            <td><code>2</code></td>
            <td><p>A capability already exists matching the given key or [CapabilityId].</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.BAD_CAPABILITY">
<td><h3 id="CapabilityStoreError.BAD_CAPABILITY" class="add-link hide-from-toc">BAD_CAPABILITY</h3></td>
            <td><code>3</code></td>
            <td><p>A [Capability] was not valid. For example, a <code>Capability.Dictionary</code>
contained an invalid [DictionaryRef].</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.WRONG_TYPE">
<td><h3 id="CapabilityStoreError.WRONG_TYPE" class="add-link hide-from-toc">WRONG_TYPE</h3></td>
            <td><code>4</code></td>
            <td><p>A [CapabilityId] had the wrong type for the requested operation.</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.NOT_DUPLICATABLE">
<td><h3 id="CapabilityStoreError.NOT_DUPLICATABLE" class="add-link hide-from-toc">NOT_DUPLICATABLE</h3></td>
            <td><code>5</code></td>
            <td><p>A capability that needed to be duplicated to perform this operation could
not be.</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.ITEM_NOT_FOUND">
<td><h3 id="CapabilityStoreError.ITEM_NOT_FOUND" class="add-link hide-from-toc">ITEM_NOT_FOUND</h3></td>
            <td><code>6</code></td>
            <td><p>An item in a dictionary was not found matching the given key.</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.ITEM_ALREADY_EXISTS">
<td><h3 id="CapabilityStoreError.ITEM_ALREADY_EXISTS" class="add-link hide-from-toc">ITEM_ALREADY_EXISTS</h3></td>
            <td><code>7</code></td>
            <td><p>An item in a dictionary already exists with the given key.</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.INVALID_KEY">
<td><h3 id="CapabilityStoreError.INVALID_KEY" class="add-link hide-from-toc">INVALID_KEY</h3></td>
            <td><code>8</code></td>
            <td><p>The key is invalid. The constraints for valid keys are documented at
https://fuchsia.dev/reference/cml#names.</p>
</td>
        </tr>
        <tr id="CapabilityStoreError.INVALID_ARGS">
<td><h3 id="CapabilityStoreError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>9</code></td>
            <td><p>One or more arguments were invalid.</p>
</td>
        </tr>
</table>

### DictionaryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DictionaryError data-text="DictionaryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=99)*
<p>Error returned from [CapabilityStore/Dictionary*] methods.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DictionaryError.NOT_FOUND">
<td><h3 id="DictionaryError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>The Dictionary does not contain an item with the given key.</p>
</td>
        </tr>
        <tr id="DictionaryError.ALREADY_EXISTS">
<td><h3 id="DictionaryError.ALREADY_EXISTS" class="add-link hide-from-toc">ALREADY_EXISTS</h3></td>
            <td><code>2</code></td>
            <td><p>The Dictionary already contains an item with the given key.</p>
</td>
        </tr>
        <tr id="DictionaryError.BAD_CAPABILITY">
<td><h3 id="DictionaryError.BAD_CAPABILITY" class="add-link hide-from-toc">BAD_CAPABILITY</h3></td>
            <td><code>3</code></td>
            <td><p>The Capability is invalid.</p>
<p>Capabilities must be created by sandbox, via
<code>fuchsia.component.sandbox/CapabilityStore</code> or returned from other
Component Framework APIs.</p>
</td>
        </tr>
        <tr id="DictionaryError.INVALID_KEY">
<td><h3 id="DictionaryError.INVALID_KEY" class="add-link hide-from-toc">INVALID_KEY</h3></td>
            <td><code>4</code></td>
            <td><p>The key is invalid. The constraints for valid keys are documented at
https://fuchsia.dev/reference/cml#names.</p>
</td>
        </tr>
        <tr id="DictionaryError.NOT_CLONEABLE">
<td><h3 id="DictionaryError.NOT_CLONEABLE" class="add-link hide-from-toc">NOT_CLONEABLE</h3></td>
            <td><code>5</code></td>
            <td><p>A capability that needed to be cloned to perform this operation could
not be cloned.</p>
</td>
        </tr>
</table>

### RouterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouterError data-text="RouterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=568)*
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
</table>


## **TABLES**

### AggregateSource [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AggregateSource data-text="AggregateSource"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=461)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AggregateSource.dir_connector">
<td><h3 id="AggregateSource.dir_connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code><a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AggregateSource.source_instance_filter">
<td><h3 id="AggregateSource.source_instance_filter" class="add-link hide-from-toc">2</h3></td>
            <td><code>source_instance_filter</code></td>
            <td>
                <code>vector&lt;string:255&gt;</code>
            </td>
            <td><p>(Optional) The list of allowlisted instances to be offered. Instances
of the service not in this list will not be accessible by the target
component. If this is not set that means all instances from the source
service are offered.</p>
</td>
        </tr>
        <tr id="AggregateSource.renamed_instances">
<td><h3 id="AggregateSource.renamed_instances" class="add-link hide-from-toc">3</h3></td>
            <td><code>renamed_instances</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#NameMapping'>NameMapping</a>&gt;</code>
            </td>
            <td><p>(Optional) The list of allowlisted instances to be offered, with
renames.</p>
<p>If this is set and nonempty, the set of instances in the target service
will be restricted to the instances in this list, renaming <code>source_name</code>
to <code>target_name</code>.</p>
<p>If it is set and nonempty, <code>source_instance_filter</code> will further
restrict the set of instances to those whose <code>target_name</code> appears in
that list. There is generally no reason to set both, but we support it
for compatibility.</p>
</td>
        </tr>
</table>

### CapabilityStoreDirConnectorOpenRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStoreDirConnectorOpenRequest data-text="CapabilityStoreDirConnectorOpenRequest"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=269)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStoreDirConnectorOpenRequest.id">
<td><h3 id="CapabilityStoreDirConnectorOpenRequest.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStoreDirConnectorOpenRequest.server_end">
<td><h3 id="CapabilityStoreDirConnectorOpenRequest.server_end" class="add-link hide-from-toc">2</h3></td>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStoreDirConnectorOpenRequest.flags">
<td><h3 id="CapabilityStoreDirConnectorOpenRequest.flags" class="add-link hide-from-toc">3</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Flags'>Flags</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStoreDirConnectorOpenRequest.path">
<td><h3 id="CapabilityStoreDirConnectorOpenRequest.path" class="add-link hide-from-toc">4</h3></td>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Path'>Path</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DirReceiverReceiveRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirReceiverReceiveRequest data-text="DirReceiverReceiveRequest"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=658)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DirReceiverReceiveRequest.channel">
<td><h3 id="DirReceiverReceiveRequest.channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="DirReceiverReceiveRequest.flags">
<td><h3 id="DirReceiverReceiveRequest.flags" class="add-link hide-from-toc">2</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Flags'>Flags</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirReceiverReceiveRequest.subdir">
<td><h3 id="DirReceiverReceiveRequest.subdir" class="add-link hide-from-toc">3</h3></td>
            <td><code>subdir</code></td>
            <td>
                <code>string:4095</code>
            </td>
            <td></td>
        </tr>
</table>

### RouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RouteRequest data-text="RouteRequest"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=558)*
<p>A request for a route.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteRequest.requesting">
<td><h3 id="RouteRequest.requesting" class="add-link hide-from-toc">1</h3></td>
            <td><code>requesting</code></td>
            <td>
                <code><a class='link' href='#InstanceToken'>InstanceToken</a></code>
            </td>
            <td><p>The component that is requesting the capability. May be omitted for a default request
(see <code>*Router.Route</code>).</p>
</td>
        </tr>
        <tr id="RouteRequest.metadata">
<td><h3 id="RouteRequest.metadata" class="add-link hide-from-toc">2</h3></td>
            <td><code>metadata</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>Metadata associated with this capability request. May be omitted for a default request
(see <code>*Router.Route</code>).</p>
</td>
        </tr>
</table>


## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capability data-text="Capability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=55)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capability.unit">
<td><h3 id="Capability.unit" class="add-link hide-from-toc">1</h3></td>
            <td><code>unit</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.handle">
<td><h3 id="Capability.handle" class="add-link hide-from-toc">2</h3></td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data">
<td><h3 id="Capability.data" class="add-link hide-from-toc">3</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dictionary">
<td><h3 id="Capability.dictionary" class="add-link hide-from-toc">4</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.connector">
<td><h3 id="Capability.connector" class="add-link hide-from-toc">5</h3></td>
            <td><code>connector</code></td>
            <td>
                <code><a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_connector">
<td><h3 id="Capability.dir_connector" class="add-link hide-from-toc">6</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code><a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.directory">
<td><h3 id="Capability.directory" class="add-link hide-from-toc">7</h3></td>
            <td><code>directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_entry">
<td><h3 id="Capability.dir_entry" class="add-link hide-from-toc">8</h3></td>
            <td><code>dir_entry</code></td>
            <td>
                <code><a class='link' href='#DirEntry'>DirEntry</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.connector_router">
<td><h3 id="Capability.connector_router" class="add-link hide-from-toc">9</h3></td>
            <td><code>connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConnectorRouter'>ConnectorRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dictionary_router">
<td><h3 id="Capability.dictionary_router" class="add-link hide-from-toc">10</h3></td>
            <td><code>dictionary_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DictionaryRouter'>DictionaryRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_entry_router">
<td><h3 id="Capability.dir_entry_router" class="add-link hide-from-toc">11</h3></td>
            <td><code>dir_entry_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirEntryRouter'>DirEntryRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data_router">
<td><h3 id="Capability.data_router" class="add-link hide-from-toc">12</h3></td>
            <td><code>data_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DataRouter'>DataRouter</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dir_connector_router">
<td><h3 id="Capability.dir_connector_router" class="add-link hide-from-toc">13</h3></td>
            <td><code>dir_connector_router</code></td>
            <td>
                <code>client_end:<a class='link' href='#DirConnectorRouter'>DirConnectorRouter</a></code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_ConnectorCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_ConnectorCreate_Result data-text="CapabilityStore_ConnectorCreate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=229)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_ConnectorCreate_Result.response">
<td><h3 id="CapabilityStore_ConnectorCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_ConnectorCreate_Response'>CapabilityStore_ConnectorCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_ConnectorCreate_Result.err">
<td><h3 id="CapabilityStore_ConnectorCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_ConnectorCreate_Result.framework_err">
<td><h3 id="CapabilityStore_ConnectorCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_ConnectorOpen_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_ConnectorOpen_Result data-text="CapabilityStore_ConnectorOpen_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=243)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_ConnectorOpen_Result.response">
<td><h3 id="CapabilityStore_ConnectorOpen_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_ConnectorOpen_Response'>CapabilityStore_ConnectorOpen_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_ConnectorOpen_Result.err">
<td><h3 id="CapabilityStore_ConnectorOpen_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_ConnectorOpen_Result.framework_err">
<td><h3 id="CapabilityStore_ConnectorOpen_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_CreateServiceAggregate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStore_CreateServiceAggregate_Result data-text="CapabilityStore_CreateServiceAggregate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=421)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_CreateServiceAggregate_Result.response">
<td><h3 id="CapabilityStore_CreateServiceAggregate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_CreateServiceAggregate_Response'>CapabilityStore_CreateServiceAggregate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_CreateServiceAggregate_Result.err">
<td><h3 id="CapabilityStore_CreateServiceAggregate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_CreateServiceAggregate_Result.framework_err">
<td><h3 id="CapabilityStore_CreateServiceAggregate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryCopy_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryCopy_Result data-text="CapabilityStore_DictionaryCopy_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=378)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryCopy_Result.response">
<td><h3 id="CapabilityStore_DictionaryCopy_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryCopy_Response'>CapabilityStore_DictionaryCopy_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryCopy_Result.err">
<td><h3 id="CapabilityStore_DictionaryCopy_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryCopy_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryCopy_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryCreate_Result data-text="CapabilityStore_DictionaryCreate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=283)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryCreate_Result.response">
<td><h3 id="CapabilityStore_DictionaryCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryCreate_Response'>CapabilityStore_DictionaryCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryCreate_Result.err">
<td><h3 id="CapabilityStore_DictionaryCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryCreate_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryDrain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryDrain_Result data-text="CapabilityStore_DictionaryDrain_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=415)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryDrain_Result.response">
<td><h3 id="CapabilityStore_DictionaryDrain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryDrain_Response'>CapabilityStore_DictionaryDrain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryDrain_Result.err">
<td><h3 id="CapabilityStore_DictionaryDrain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryDrain_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryDrain_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryEnumerate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryEnumerate_Result data-text="CapabilityStore_DictionaryEnumerate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=403)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryEnumerate_Result.response">
<td><h3 id="CapabilityStore_DictionaryEnumerate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryEnumerate_Response'>CapabilityStore_DictionaryEnumerate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryEnumerate_Result.err">
<td><h3 id="CapabilityStore_DictionaryEnumerate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryEnumerate_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryEnumerate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryGet_Result data-text="CapabilityStore_DictionaryGet_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=342)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryGet_Result.response">
<td><h3 id="CapabilityStore_DictionaryGet_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryGet_Response'>CapabilityStore_DictionaryGet_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryGet_Result.err">
<td><h3 id="CapabilityStore_DictionaryGet_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryGet_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryGet_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryInsert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryInsert_Result data-text="CapabilityStore_DictionaryInsert_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=325)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryInsert_Result.response">
<td><h3 id="CapabilityStore_DictionaryInsert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryInsert_Response'>CapabilityStore_DictionaryInsert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryInsert_Result.err">
<td><h3 id="CapabilityStore_DictionaryInsert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryInsert_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryInsert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryKeys_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryKeys_Result data-text="CapabilityStore_DictionaryKeys_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=389)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryKeys_Result.response">
<td><h3 id="CapabilityStore_DictionaryKeys_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryKeys_Response'>CapabilityStore_DictionaryKeys_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryKeys_Result.err">
<td><h3 id="CapabilityStore_DictionaryKeys_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryKeys_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryKeys_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryLegacyExport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryLegacyExport_Result data-text="CapabilityStore_DictionaryLegacyExport_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=311)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryLegacyExport_Result.response">
<td><h3 id="CapabilityStore_DictionaryLegacyExport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryLegacyExport_Response'>CapabilityStore_DictionaryLegacyExport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryLegacyExport_Result.err">
<td><h3 id="CapabilityStore_DictionaryLegacyExport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryLegacyExport_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryLegacyExport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryLegacyImport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryLegacyImport_Result data-text="CapabilityStore_DictionaryLegacyImport_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=297)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryLegacyImport_Result.response">
<td><h3 id="CapabilityStore_DictionaryLegacyImport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryLegacyImport_Response'>CapabilityStore_DictionaryLegacyImport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryLegacyImport_Result.err">
<td><h3 id="CapabilityStore_DictionaryLegacyImport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryLegacyImport_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryLegacyImport_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DictionaryRemove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryRemove_Result data-text="CapabilityStore_DictionaryRemove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=358)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DictionaryRemove_Result.response">
<td><h3 id="CapabilityStore_DictionaryRemove_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DictionaryRemove_Response'>CapabilityStore_DictionaryRemove_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryRemove_Result.err">
<td><h3 id="CapabilityStore_DictionaryRemove_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DictionaryRemove_Result.framework_err">
<td><h3 id="CapabilityStore_DictionaryRemove_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DirConnectorCreate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DirConnectorCreate_Result data-text="CapabilityStore_DirConnectorCreate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=254)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DirConnectorCreate_Result.response">
<td><h3 id="CapabilityStore_DirConnectorCreate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DirConnectorCreate_Response'>CapabilityStore_DirConnectorCreate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DirConnectorCreate_Result.err">
<td><h3 id="CapabilityStore_DirConnectorCreate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DirConnectorCreate_Result.framework_err">
<td><h3 id="CapabilityStore_DirConnectorCreate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_DirConnectorOpen_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DirConnectorOpen_Result data-text="CapabilityStore_DirConnectorOpen_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=274)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_DirConnectorOpen_Result.response">
<td><h3 id="CapabilityStore_DirConnectorOpen_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_DirConnectorOpen_Response'>CapabilityStore_DirConnectorOpen_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DirConnectorOpen_Result.err">
<td><h3 id="CapabilityStore_DirConnectorOpen_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_DirConnectorOpen_Result.framework_err">
<td><h3 id="CapabilityStore_DirConnectorOpen_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_Drop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_Drop_Result data-text="CapabilityStore_Drop_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=194)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_Drop_Result.response">
<td><h3 id="CapabilityStore_Drop_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Drop_Response'>CapabilityStore_Drop_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Drop_Result.err">
<td><h3 id="CapabilityStore_Drop_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Drop_Result.framework_err">
<td><h3 id="CapabilityStore_Drop_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_Duplicate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_Duplicate_Result data-text="CapabilityStore_Duplicate_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=185)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_Duplicate_Result.response">
<td><h3 id="CapabilityStore_Duplicate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Duplicate_Response'>CapabilityStore_Duplicate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Duplicate_Result.err">
<td><h3 id="CapabilityStore_Duplicate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Duplicate_Result.framework_err">
<td><h3 id="CapabilityStore_Duplicate_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_Export_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStore_Export_Result data-text="CapabilityStore_Export_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=205)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_Export_Result.response">
<td><h3 id="CapabilityStore_Export_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Export_Response'>CapabilityStore_Export_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Export_Result.err">
<td><h3 id="CapabilityStore_Export_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Export_Result.framework_err">
<td><h3 id="CapabilityStore_Export_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CapabilityStore_Import_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_Import_Result data-text="CapabilityStore_Import_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=218)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityStore_Import_Result.response">
<td><h3 id="CapabilityStore_Import_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CapabilityStore_Import_Response'>CapabilityStore_Import_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Import_Result.err">
<td><h3 id="CapabilityStore_Import_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CapabilityStore_Import_Result.framework_err">
<td><h3 id="CapabilityStore_Import_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectorRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouter_Route_Response data-text="ConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=588)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectorRouter_Route_Response.connector">
<td><h3 id="ConnectorRouter_Route_Response.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code><a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectorRouter_Route_Response.unavailable">
<td><h3 id="ConnectorRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConnectorRouter_Route_Result data-text="ConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=588)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=24)*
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

### DataRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouter_Route_Response data-text="DataRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=625)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataRouter_Route_Response.data">
<td><h3 id="DataRouter_Route_Response.data" class="add-link hide-from-toc">1</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DataRouter_Route_Response.unavailable">
<td><h3 id="DataRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DataRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DataRouter_Route_Result data-text="DataRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=625)*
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

### DictionaryDrainIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryDrainIterator_GetNext_Result data-text="DictionaryDrainIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=543)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryDrainIterator_GetNext_Result.response">
<td><h3 id="DictionaryDrainIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryDrainIterator_GetNext_Response'>DictionaryDrainIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryDrainIterator_GetNext_Result.err">
<td><h3 id="DictionaryDrainIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryDrainIterator_GetNext_Result.framework_err">
<td><h3 id="DictionaryDrainIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryEnumerateIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryEnumerateIterator_GetNext_Result data-text="DictionaryEnumerateIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=516)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Result.response">
<td><h3 id="DictionaryEnumerateIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryEnumerateIterator_GetNext_Response'>DictionaryEnumerateIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Result.err">
<td><h3 id="DictionaryEnumerateIterator_GetNext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CapabilityStoreError'>CapabilityStoreError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Result.framework_err">
<td><h3 id="DictionaryEnumerateIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryKeysIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryKeysIterator_GetNext_Result data-text="DictionaryKeysIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=486)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryKeysIterator_GetNext_Result.response">
<td><h3 id="DictionaryKeysIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryKeysIterator_GetNext_Response'>DictionaryKeysIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryKeysIterator_GetNext_Result.framework_err">
<td><h3 id="DictionaryKeysIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouter_Route_Response data-text="DictionaryRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=597)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryRouter_Route_Response.dictionary">
<td><h3 id="DictionaryRouter_Route_Response.dictionary" class="add-link hide-from-toc">1</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryRouter_Route_Response.unavailable">
<td><h3 id="DictionaryRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRouter_Route_Result data-text="DictionaryRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=597)*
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

### DirConnectorRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouter_Route_Response data-text="DirConnectorRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=634)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirConnectorRouter_Route_Response.dir_connector">
<td><h3 id="DirConnectorRouter_Route_Response.dir_connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>dir_connector</code></td>
            <td>
                <code><a class='link' href='#DirConnector'>DirConnector</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirConnectorRouter_Route_Response.unavailable">
<td><h3 id="DirConnectorRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DirConnectorRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirConnectorRouter_Route_Result data-text="DirConnectorRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=634)*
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

### DirEntryRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirEntryRouter_Route_Response data-text="DirEntryRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=616)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirEntryRouter_Route_Response.dir_entry">
<td><h3 id="DirEntryRouter_Route_Response.dir_entry" class="add-link hide-from-toc">1</h3></td>
            <td><code>dir_entry</code></td>
            <td>
                <code><a class='link' href='#DirEntry'>DirEntry</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirEntryRouter_Route_Response.unavailable">
<td><h3 id="DirEntryRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DirEntryRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirEntryRouter_Route_Result data-text="DirEntryRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=616)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirEntryRouter_Route_Result.response">
<td><h3 id="DirEntryRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DirEntryRouter_Route_Response'>DirEntryRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirEntryRouter_Route_Result.err">
<td><h3 id="DirEntryRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirEntryRouter_Route_Result.framework_err">
<td><h3 id="DirEntryRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DirectoryRouter_Route_Response [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryRouter_Route_Response data-text="DirectoryRouter_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=607)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirectoryRouter_Route_Response.directory">
<td><h3 id="DirectoryRouter_Route_Response.directory" class="add-link hide-from-toc">1</h3></td>
            <td><code>directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirectoryRouter_Route_Response.unavailable">
<td><h3 id="DirectoryRouter_Route_Response.unavailable" class="add-link hide-from-toc">2</h3></td>
            <td><code>unavailable</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DirectoryRouter_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryRouter_Route_Result data-text="DirectoryRouter_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=607)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DirectoryRouter_Route_Result.response">
<td><h3 id="DirectoryRouter_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DirectoryRouter_Route_Response'>DirectoryRouter_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirectoryRouter_Route_Result.err">
<td><h3 id="DirectoryRouter_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DirectoryRouter_Route_Result.framework_err">
<td><h3 id="DirectoryRouter_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=12">MAX_DATA_LENGTH</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a [Data].</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DICTIONARY_ITERATOR_CHUNK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=21">MAX_DICTIONARY_ITERATOR_CHUNK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of items returned by dictionary iterator.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=74">MAX_NAME_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length of a dictionary key. This should coincide with
fuchsia.component.MAX_NAME_LENGTH.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CapabilityId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=132">CapabilityId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A client-assigned id of a [Capability] in a [CapabilityStore].</p>
<p>The id is relative to the [CapabilityStore]. In the case where two
[CapabilityStore]s have a capability / assigned to the same id, there is
no relation between them</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DictionaryKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=79">DictionaryKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td><p>The key of a <a class='link' href='#DictionaryItem'>DictionaryItem</a>. The constraints for valid keys are documented at
https://fuchsia.dev/reference/cml#names.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="NewCapabilityId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=137">NewCapabilityId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A client-assigned id of a new [Capability] in a [CapabilityStore]. Same as [CapabilityId],
but used to distinguish output parameters in [CapabilityStore] methods.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Token">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=17">Token</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A token represents a bedrock object. Tokens are reference counted, dropping
all counts of the token removes the object.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="WrappedNewCapabilityId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=147">WrappedNewCapabilityId</a></td>
            <td>
                <code>fuchsia.component.sandbox/WrappedCapabilityId</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
