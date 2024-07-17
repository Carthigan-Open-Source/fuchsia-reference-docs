<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.sandbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## **PROTOCOLS**

## CapabilityStore {#CapabilityStore}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=235)*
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
some capabilities, like [Dictionary], to have multiple references, in which case all of
the references must be dropped for the underlying resource to be released.)</p>
<p>A note about semantics: the [CapabilityStore] APIs do not return [CapabilityId]s, because
[CapabilityId]s are assigned by the client. Instead, when a method would semantically return
a capability, this is expressed by taking the destination [CapabilityId] as an output parameter.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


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
                <code><a class='link' href='#DictionaryItem2'>DictionaryItem2</a></code>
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
                <code>server_end&lt;<a class='link' href='#DictionaryKeysIterator'>DictionaryKeysIterator</a>&gt;</code>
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

### DictionaryOpen {#CapabilityStore.DictionaryOpen}

<p>Binds a [Dictionary] channel to the dictionary with <code>id</code>. Legacy API for
compatibilty with [Dictionary].</p>



#### Request {#CapabilityStore.DictionaryOpen_Request}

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
                <code>server_end&lt;<a class='link' href='#Dictionary'>Dictionary</a>&gt;</code>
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
                <code><a class='link' href='#OptionalCapabilityId'>OptionalCapabilityId</a>?</code>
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

## Dictionary {#Dictionary}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=117)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### Copy {#Dictionary.Copy}

<p>Create a new dictionary that contains a clone of all the entries in
this dictionary.</p>
<p>For example, if this dictionary contains nested dictionaries, the newly
created dictionary will contain references to those same nested
dictionaries because the entries are cloned rather than copied.</p>
<ul>
<li>error <code>DictionaryError.NOT_CLONEABLE</code> if one of the capabilities in the
dictionary could not be cloned.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Copy_Request}

&lt;EMPTY&gt;


#### Response {#Dictionary.Copy_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Copy_Result'>Dictionary_Copy_Result</a></code>
            </td>
        </tr>
</table>

### Drain {#Dictionary.Drain}

<p>Removes all the entries in this dictionary.</p>
<p>If <code>contents</code> is not provided, all the items are discarded without
enumerating them.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Drain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictionaryDrainIterator'>DictionaryDrainIterator</a>&gt;?</code>
            </td>
        </tr>
</table>


### Enumerate {#Dictionary.Enumerate}

<p>Enumerates the items in this dictionary.</p>
<p>Creates a clone of each item during enumeration. If a capability was not cloneable,
the value will be null.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Enumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictionaryEnumerateIterator'>DictionaryEnumerateIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Get {#Dictionary.Get}

<p>Get a clone of a capability from this dictionary.</p>
<ul>
<li>error <code>DictionaryError.NOT_FOUND</code> if the dictionary does not contain the key.</li>
<li>error <code>DictionaryError.NOT_CLONEABLE</code> if the capability could not be cloned.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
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

<p>Inserts a key-value pair into the dictionary.</p>
<ul>
<li>error <code>DictionaryError.ALREADY_EXISTS</code> if the dictionary already contains an
item with the same key.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Insert_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr>
</table>


#### Response {#Dictionary.Insert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Insert_Result'>Dictionary_Insert_Result</a></code>
            </td>
        </tr>
</table>

### Keys {#Dictionary.Keys}

<p>Enumerates the keys in this dictionary.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Keys_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictionaryKeysIterator'>DictionaryKeysIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Remove {#Dictionary.Remove}

<p>Removes a key from the dictionary, returning the <a class='link' href='#Capability'>Capability</a> value.</p>
<ul>
<li>error <code>DictionaryError.NOT_FOUND</code> if the dictionary does not contain the key.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Remove_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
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

## DictionaryDrainIterator {#DictionaryDrainIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=423)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryDrainIterator.GetNext}




#### Request {#DictionaryDrainIterator.GetNext_Request}

&lt;EMPTY&gt;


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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=409)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryEnumerateIterator.GetNext}




#### Request {#DictionaryEnumerateIterator.GetNext_Request}

&lt;EMPTY&gt;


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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=416)*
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

## Factory {#Factory}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=494)*
<p>The <a class='link' href='#Factory'>Factory</a> protocol handles:</p>
<ul>
<li>Instantiation of sandbox types.</li>
<li>Controlling sandbox objects given tokens.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateConnector {#Factory.CreateConnector}

<p>Creates a <code>Connector</code> from a client served <code>Receiver</code>.</p>



#### Request {#Factory.CreateConnector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>receiver</code></td>
            <td>
                <code><a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateConnector_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateConnector_Result'>Factory_CreateConnector_Result</a></code>
            </td>
        </tr>
</table>

### CreateDictionary {#Factory.CreateDictionary}

<p>Creates a new empty <a class='link' href='#Dictionary'>Dictionary</a>.</p>



#### Request {#Factory.CreateDictionary_Request}

&lt;EMPTY&gt;


#### Response {#Factory.CreateDictionary_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDictionary_Result'>Factory_CreateDictionary_Result</a></code>
            </td>
        </tr>
</table>

### OpenConnector {#Factory.OpenConnector}

<p>Open a connection from the provided [Connector] capability.</p>
<p>If there is an error, it will be reported as a zx.Status epitaph on <code>server_end</code>.
Errors:</p>
<ul>
<li><code>INVALID_ARGS</code>: <code>capability</code> is not a recognized [Connector].</li>
</ul>



#### Request {#Factory.OpenConnector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Connector'>Connector</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


### OpenDictionary {#Factory.OpenDictionary}

<p>Binds a fuchsia.component.sandbox/Dictionary channel to a <code>dictionary</code>
token.</p>



#### Request {#Factory.OpenDictionary_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Dictionary'>Dictionary</a>&gt;</code>
            </td>
        </tr>
</table>


## Receiver {#Receiver}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=467)*
<p>A receiver is served by clients and allows them to receive channels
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


## Router {#Router}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=457)*
<p>A router allows a client to request a capability.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Route {#Router.Route}




#### Request {#Router.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteRequest'>RouteRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Router.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Router_Route_Result'>Router_Route_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CapabilityStore_DictionaryCopy_Response  {#CapabilityStore_DictionaryCopy_Response data-text="CapabilityStore_DictionaryCopy_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=363)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryCreate_Response  {#CapabilityStore_DictionaryCreate_Response data-text="CapabilityStore_DictionaryCreate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=289)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryGet_Response  {#CapabilityStore_DictionaryGet_Response data-text="CapabilityStore_DictionaryGet_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=327)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryInsert_Response  {#CapabilityStore_DictionaryInsert_Response data-text="CapabilityStore_DictionaryInsert_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=310)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryKeys_Response  {#CapabilityStore_DictionaryKeys_Response data-text="CapabilityStore_DictionaryKeys_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=374)*

&lt;EMPTY&gt;

### CapabilityStore_DictionaryRemove_Response  {#CapabilityStore_DictionaryRemove_Response data-text="CapabilityStore_DictionaryRemove_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=343)*

&lt;EMPTY&gt;

### CapabilityStore_Drop_Response  {#CapabilityStore_Drop_Response data-text="CapabilityStore_Drop_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=255)*

&lt;EMPTY&gt;

### CapabilityStore_Duplicate_Response  {#CapabilityStore_Duplicate_Response data-text="CapabilityStore_Duplicate_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=246)*

&lt;EMPTY&gt;

### CapabilityStore_Export_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityStore_Export_Response data-text="CapabilityStore_Export_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=266)*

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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=279)*

&lt;EMPTY&gt;

### Connector [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Connector data-text="Connector"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=29)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=424)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryDrainIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryItem'>DictionaryItem</a>&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryEnumerateIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryEnumerateIterator_GetNext_Response data-text="DictionaryEnumerateIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=410)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryEnumerateIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryFallibleItem'>DictionaryFallibleItem</a>&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryFallibleItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryFallibleItem data-text="DictionaryFallibleItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=82)*
<p>A key-value pair in a <a class='link' href='#Dictionary'>Dictionary</a>, where the value may be an error. This is useful for APIs
that wish to selectively report errors for particular items.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryFallibleItem.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryFallibleItem.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#DictionaryValueResult'>DictionaryValueResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryItem data-text="DictionaryItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=67)*
<p>A key-value pair in a <a class='link' href='#Dictionary'>Dictionary</a>.</p>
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
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryItem2  {#DictionaryItem2 data-text="DictionaryItem2"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=74)*
<p>A key-value pair in a <a class='link' href='#Dictionary'>Dictionary</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryItem2.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictionaryKey'>DictionaryKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryItem2.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryKeysIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryKeysIterator_GetNext_Response data-text="DictionaryKeysIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=417)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryKeysIterator_GetNext_Response.keys">
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryRef [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryRef data-text="DictionaryRef"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=39)*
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

### Dictionary_Copy_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Copy_Response data-text="Dictionary_Copy_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=156)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Copy_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Get_Response data-text="Dictionary_Get_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=132)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Get_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Insert_Response  {#Dictionary_Insert_Response data-text="Dictionary_Insert_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=123)*

&lt;EMPTY&gt;

### Dictionary_Remove_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Response data-text="Dictionary_Remove_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=142)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Remove_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DirEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirEntry data-text="DirEntry"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=34)*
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

### Factory_CreateConnector_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateConnector_Response data-text="Factory_CreateConnector_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=509)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Factory_CreateConnector_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Connector'>Connector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Factory_CreateDictionary_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDictionary_Response data-text="Factory_CreateDictionary_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=514)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Factory_CreateDictionary_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InstanceToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InstanceToken data-text="InstanceToken"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=432)*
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

### OptionalCapabilityId  {#OptionalCapabilityId data-text="OptionalCapabilityId"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=203)*
<p>A [CapabilityId] that is optional. This is its own type because FIDL does not allow
<code>optional</code> on integral types.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OptionalCapabilityId.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#CapabilityId'>CapabilityId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProtocolPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtocolPayload data-text="ProtocolPayload"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=474)*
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

### Router_Route_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Router_Route_Response data-text="Router_Route_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=458)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Router_Route_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Unit  {#Unit data-text="Unit"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=45)*

&lt;EMPTY&gt;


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

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=379)*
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
</table>

### DictionaryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DictionaryError data-text="DictionaryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=92)*
<p>Error returned from methods in <a class='link' href='#Dictionary'>Dictionary</a>.</p>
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
<code>fuchsia.component.sandbox.Factory</code> or returned from other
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

### FactoryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FactoryError data-text="FactoryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=479)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FactoryError.INVALID_ARGS">
<td><h3 id="FactoryError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>An invalid argument was passed.</p>
</td>
        </tr>
        <tr id="FactoryError.UNAVAILABLE">
<td><h3 id="FactoryError.UNAVAILABLE" class="add-link hide-from-toc">UNAVAILABLE</h3></td>
            <td><code>2</code></td>
            <td><p>The requested resource was unavailable.</p>
</td>
        </tr>
</table>

### RouterError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouterError data-text="RouterError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=446)*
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
</table>


## **TABLES**

### RouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RouteRequest data-text="RouteRequest"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=438)*
<p>A request for a route.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteRequest.availability">
<td><h3 id="RouteRequest.availability" class="add-link hide-from-toc">1</h3></td>
            <td><code>availability</code></td>
            <td>
                <code><a class='link' href='#Availability'>Availability</a></code>
            </td>
            <td><p>The requested availability for this capability.</p>
</td>
        </tr>
        <tr id="RouteRequest.requesting">
<td><h3 id="RouteRequest.requesting" class="add-link hide-from-toc">2</h3></td>
            <td><code>requesting</code></td>
            <td>
                <code><a class='link' href='#InstanceToken'>InstanceToken</a></code>
            </td>
            <td><p>The component that is requesting the capability.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capability data-text="Capability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=44)*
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
        <tr id="Capability.directory">
<td><h3 id="Capability.directory" class="add-link hide-from-toc">6</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.router">
<td><h3 id="Capability.router" class="add-link hide-from-toc">7</h3></td>
            <td><code>router</code></td>
            <td>
                <code><a class='link' href='#Router'>Router</a></code>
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
</table>

### CapabilityStore_DictionaryCopy_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryCopy_Result data-text="CapabilityStore_DictionaryCopy_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=363)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=289)*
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

### CapabilityStore_DictionaryGet_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryGet_Result data-text="CapabilityStore_DictionaryGet_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=327)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=310)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=374)*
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

### CapabilityStore_DictionaryRemove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_DictionaryRemove_Result data-text="CapabilityStore_DictionaryRemove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=343)*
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

### CapabilityStore_Drop_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CapabilityStore_Drop_Result data-text="CapabilityStore_Drop_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=255)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=246)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=266)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=279)*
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

### Data [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Data data-text="Data"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=21)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Data.bytes">
<td><h3 id="Data.bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
        </tr>
        <tr id="Data.string">
<td><h3 id="Data.string" class="add-link hide-from-toc">2</h3></td>
            <td><code>string</code></td>
            <td>
                <code>string[8192]</code>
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

### DictionaryDrainIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryDrainIterator_GetNext_Result data-text="DictionaryDrainIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=424)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=410)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=417)*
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

### DictionaryValueResult [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryValueResult data-text="DictionaryValueResult"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=84)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryValueResult.ok">
<td><h3 id="DictionaryValueResult.ok" class="add-link hide-from-toc">1</h3></td>
            <td><code>ok</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryValueResult.error">
<td><h3 id="DictionaryValueResult.error" class="add-link hide-from-toc">2</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#DictionaryError'>DictionaryError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Copy_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Copy_Result data-text="Dictionary_Copy_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=156)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Copy_Result.response">
<td><h3 id="Dictionary_Copy_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Copy_Response'>Dictionary_Copy_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Copy_Result.err">
<td><h3 id="Dictionary_Copy_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictionaryError'>DictionaryError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Copy_Result.framework_err">
<td><h3 id="Dictionary_Copy_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Get_Result data-text="Dictionary_Get_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=132)*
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
        <tr id="Dictionary_Get_Result.err">
<td><h3 id="Dictionary_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictionaryError'>DictionaryError</a></code>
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

### Dictionary_Insert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dictionary_Insert_Result data-text="Dictionary_Insert_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=123)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Insert_Result.response">
<td><h3 id="Dictionary_Insert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Insert_Response'>Dictionary_Insert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Insert_Result.err">
<td><h3 id="Dictionary_Insert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictionaryError'>DictionaryError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Insert_Result.framework_err">
<td><h3 id="Dictionary_Insert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Remove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Result data-text="Dictionary_Remove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=142)*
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
        <tr id="Dictionary_Remove_Result.err">
<td><h3 id="Dictionary_Remove_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictionaryError'>DictionaryError</a></code>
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

### Factory_CreateConnector_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateConnector_Result data-text="Factory_CreateConnector_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=509)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Factory_CreateConnector_Result.response">
<td><h3 id="Factory_CreateConnector_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateConnector_Response'>Factory_CreateConnector_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Factory_CreateConnector_Result.framework_err">
<td><h3 id="Factory_CreateConnector_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Factory_CreateDictionary_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDictionary_Result data-text="Factory_CreateDictionary_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=514)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Factory_CreateDictionary_Result.response">
<td><h3 id="Factory_CreateDictionary_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDictionary_Response'>Factory_CreateDictionary_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Factory_CreateDictionary_Result.framework_err">
<td><h3 id="Factory_CreateDictionary_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Router_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Router_Route_Result data-text="Router_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=458)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Router_Route_Result.response">
<td><h3 id="Router_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Router_Route_Response'>Router_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Router_Route_Result.err">
<td><h3 id="Router_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouterError'>RouterError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Router_Route_Result.framework_err">
<td><h3 id="Router_Route_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=10">MAX_DATA_LENGTH</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a [Data].</p>
</td>
        </tr>
        <tr id="MAX_DICTIONARY_ITERATOR_CHUNK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=18">MAX_DICTIONARY_ITERATOR_CHUNK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of items returned by dictionary iterator.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=58">MAX_NAME_LENGTH</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=192">CapabilityId</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=63">DictionaryKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td><p>The key of a <a class='link' href='#DictionaryItem'>DictionaryItem</a>. The constraints for valid keys are documented at
https://fuchsia.dev/reference/cml#names.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="NewCapabilityId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=197">NewCapabilityId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A client-assigned id of a new [Capability] in a [CapabilityStore]. Same as [CapabilityId],
but used to distinguish output parameters in [CapabilityStore] methods.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="OptionalNewCapabilityId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=208">OptionalNewCapabilityId</a></td>
            <td>
                <code>fuchsia.component.sandbox/OptionalCapabilityId</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Token">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=14">Token</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A token represents a bedrock object. Tokens are reference counted, dropping
all counts of the token removes the object.</p>
</td>
        </tr>
</table>
