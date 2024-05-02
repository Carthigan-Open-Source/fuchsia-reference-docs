<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.sandbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## **PROTOCOLS**

## Dictionary {#Dictionary}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=85)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### Clone {#Dictionary.Clone}

<p>Creates a new connection to the same underlying dictionary.</p>
<p>Use <code>Copy</code> to a new dictionary with clones of all the exiting entries.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Clone_Request}

&lt;EMPTY&gt;


#### Response {#Dictionary.Clone_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Clone_Result'>Dictionary_Clone_Result</a></code>
            </td>
        </tr>
</table>

### Copy {#Dictionary.Copy}

<p>Create a new dictionary that contains a clone of all the entries in
this dictionary.</p>
<p>For example, if this dictionary contains nested dictionaries, the newly
created dictionary will contain references to those same nested
dictionaries because the entries are cloned rather than copied.</p>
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
            <td><code>contents</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictionaryIterator'>DictionaryIterator</a>&gt;?</code>
            </td>
        </tr>
</table>


### Enumerate {#Dictionary.Enumerate}

<p>Enumerates the entries in this dictionary.</p>
<p>Creates a clone of each item during enumeration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Enumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>contents</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictionaryIterator'>DictionaryIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Get {#Dictionary.Get}

<p>Get a clone of a capability from this dictionary.</p>
<ul>
<li>error <code>DictionaryError.NOT_FOUND</code> if the dictionary does not contain the key.</li>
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

### Read {#Dictionary.Read}

<p>Returns all items in this dictionary, sorted by key in natural order.</p>
<p>This operation creates shallow clones of values.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Dictionary.Read_Request}

&lt;EMPTY&gt;


#### Response {#Dictionary.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Read_Result'>Dictionary_Read_Result</a></code>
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

## DictionaryGetter {#DictionaryGetter}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=264)*
<p>Components can use [DictionaryGetter] to provide a [Dictionary] by serving</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Get {#DictionaryGetter.Get}

<p>Returns the [Dictionary].</p>
<p>Note: Consecutive calls to [Get] are not required to return the same [Dictionary].</p>



#### Request {#DictionaryGetter.Get_Request}

&lt;EMPTY&gt;


#### Response {#DictionaryGetter.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryGetter_Get_Result'>DictionaryGetter_Get_Result</a></code>
            </td>
        </tr>
</table>

## DictionaryIterator {#DictionaryIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=160)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetNext {#DictionaryIterator.GetNext}




#### Request {#DictionaryIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DictionaryIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictionaryIterator_GetNext_Result'>DictionaryIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## Factory {#Factory}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=235)*
<p>Entrypoint for instantiation of sandbox types.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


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

### CreateDirectory {#Factory.CreateDirectory}

<p>Creates a <a class='link' href='#Directory'>Directory</a> capability from a <a class='link' href='#client_end:fuchsia.io.Directory'>client_end:fuchsia.io.Directory</a>, and
registers it as a sandbox capability.</p>



#### Request {#Factory.CreateDirectory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_end</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateDirectory_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDirectory_Result'>Factory_CreateDirectory_Result</a></code>
            </td>
        </tr>
</table>

### CreateSender {#Factory.CreateSender}

<p>Creates a <code>Sender</code> from a client served <code>Receiver</code>.</p>



#### Request {#Factory.CreateSender_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>receiver</code></td>
            <td>
                <code><a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateSender_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateSender_Result'>Factory_CreateSender_Result</a></code>
            </td>
        </tr>
</table>

## HandleCapability {#HandleCapability}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=17)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone2 {#HandleCapability.Clone2}




#### Request {#HandleCapability.Clone2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a>&gt;</code>
            </td>
        </tr>
</table>


### GetHandle {#HandleCapability.GetHandle}




#### Request {#HandleCapability.GetHandle_Request}

&lt;EMPTY&gt;


#### Response {#HandleCapability.GetHandle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#HandleCapability_GetHandle_Result'>HandleCapability_GetHandle_Result</a></code>
            </td>
        </tr>
</table>

## Receiver {#Receiver}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=221)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=211)*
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

## Sender {#Sender}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=170)*
<p>A sender allows a client to send a channel to the framework
so that it can be connected.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Clone2 {#Sender.Clone2}




#### Request {#Sender.Clone2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a>&gt;</code>
            </td>
        </tr>
</table>


### Send {#Sender.Send}

<p>Sends a channel over this sender.</p>



#### Request {#Sender.Send_Request}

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

### ComponentToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentToken data-text="ComponentToken"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=180)*
<p>This represents a component within the framework.
There are currently no methods here as this is used as a token.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ComponentToken.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryGetter_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryGetter_Get_Response data-text="DictionaryGetter_Get_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=268)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryGetter_Get_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictionaryItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryItem data-text="DictionaryItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=57)*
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

### DictionaryIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryIterator_GetNext_Response data-text="DictionaryIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=161)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryItem'>DictionaryItem</a>&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Clone_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Clone_Response data-text="Dictionary_Clone_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=126)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Clone_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Copy_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Copy_Response data-text="Dictionary_Copy_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=137)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Copy_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Get_Response data-text="Dictionary_Get_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=99)*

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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=91)*

&lt;EMPTY&gt;

### Dictionary_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Read_Response data-text="Dictionary_Read_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=118)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dictionary_Read_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryItem'>DictionaryItem</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dictionary_Remove_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Response data-text="Dictionary_Remove_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=109)*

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

### Factory_CreateDictionary_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDictionary_Response data-text="Factory_CreateDictionary_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=244)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Factory_CreateDictionary_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Factory_CreateDirectory_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDirectory_Response data-text="Factory_CreateDirectory_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=255)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Factory_CreateDirectory_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Factory_CreateSender_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateSender_Response data-text="Factory_CreateSender_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=239)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Factory_CreateSender_Response.sender">
            <td><code>sender</code></td>
            <td>
                <code><a class='link' href='#Sender'>Sender</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleCapability_GetHandle_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleCapability_GetHandle_Response data-text="HandleCapability_GetHandle_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=19)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HandleCapability_GetHandle_Response.handle">
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProtocolPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtocolPayload data-text="ProtocolPayload"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=228)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=212)*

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

### UnitCapability  {#UnitCapability data-text="UnitCapability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=36)*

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

### BedrockError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BedrockError data-text="BedrockError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=194)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BedrockError.ROUTING">
<td><h3 id="BedrockError.ROUTING" class="add-link hide-from-toc">ROUTING</h3></td>
            <td><code>1</code></td>
            <td><p>Routing the capability failed.</p>
</td>
        </tr>
        <tr id="BedrockError.LIFECYCLE">
<td><h3 id="BedrockError.LIFECYCLE" class="add-link hide-from-toc">LIFECYCLE</h3></td>
            <td><code>2</code></td>
            <td><p>A lifecycle transition failed for some capability in the
routing chain.</p>
</td>
        </tr>
        <tr id="BedrockError.OPEN">
<td><h3 id="BedrockError.OPEN" class="add-link hide-from-toc">OPEN</h3></td>
            <td><code>3</code></td>
            <td><p>Could not open the capability in the provider component.</p>
</td>
        </tr>
        <tr id="BedrockError.INVALID_ARGS">
<td><h3 id="BedrockError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>4</code></td>
            <td><p>The arguments provided to the function are invalid.</p>
</td>
        </tr>
</table>

### DictionaryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DictionaryError data-text="DictionaryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=64)*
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
<p>Capabilites must be created by sandbox, via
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
</table>

### HandleCapabilityError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HandleCapabilityError data-text="HandleCapabilityError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=21)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HandleCapabilityError.UNAVAILABLE">
<td><h3 id="HandleCapabilityError.UNAVAILABLE" class="add-link hide-from-toc">UNAVAILABLE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### RouteRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RouteRequest data-text="RouteRequest"}


*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=186)*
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
                <code><a class='link' href='#ComponentToken'>ComponentToken</a></code>
            </td>
            <td><p>The component that is requesting the capability.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capability data-text="Capability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=35)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Capability.unit">
<td><h3 id="Capability.unit" class="add-link hide-from-toc">1</h3></td>
            <td><code>unit</code></td>
            <td>
                <code><a class='link' href='#UnitCapability'>UnitCapability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.handle">
<td><h3 id="Capability.handle" class="add-link hide-from-toc">2</h3></td>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleCapability'>HandleCapability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data">
<td><h3 id="Capability.data" class="add-link hide-from-toc">3</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#DataCapability'>DataCapability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dictionary">
<td><h3 id="Capability.dictionary" class="add-link hide-from-toc">4</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.sender">
<td><h3 id="Capability.sender" class="add-link hide-from-toc">5</h3></td>
            <td><code>sender</code></td>
            <td>
                <code><a class='link' href='#Sender'>Sender</a></code>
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
</table>

### DataCapability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataCapability data-text="DataCapability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=27)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DataCapability.bytes">
<td><h3 id="DataCapability.bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataCapability.string">
<td><h3 id="DataCapability.string" class="add-link hide-from-toc">2</h3></td>
            <td><code>string</code></td>
            <td>
                <code>string[8192]</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataCapability.int64">
<td><h3 id="DataCapability.int64" class="add-link hide-from-toc">3</h3></td>
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="DataCapability.uint64">
<td><h3 id="DataCapability.uint64" class="add-link hide-from-toc">4</h3></td>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryGetter_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryGetter_Get_Result data-text="DictionaryGetter_Get_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=268)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryGetter_Get_Result.response">
<td><h3 id="DictionaryGetter_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryGetter_Get_Response'>DictionaryGetter_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryGetter_Get_Result.framework_err">
<td><h3 id="DictionaryGetter_Get_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictionaryIterator_GetNext_Result data-text="DictionaryIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=161)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryIterator_GetNext_Result.response">
<td><h3 id="DictionaryIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictionaryIterator_GetNext_Response'>DictionaryIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryIterator_GetNext_Result.framework_err">
<td><h3 id="DictionaryIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Clone_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Clone_Result data-text="Dictionary_Clone_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Clone_Result.response">
<td><h3 id="Dictionary_Clone_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Clone_Response'>Dictionary_Clone_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Clone_Result.framework_err">
<td><h3 id="Dictionary_Clone_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Copy_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Copy_Result data-text="Dictionary_Copy_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=137)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=99)*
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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=91)*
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

### Dictionary_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Read_Result data-text="Dictionary_Read_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=118)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary_Read_Result.response">
<td><h3 id="Dictionary_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dictionary_Read_Response'>Dictionary_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dictionary_Read_Result.framework_err">
<td><h3 id="Dictionary_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dictionary_Remove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dictionary_Remove_Result data-text="Dictionary_Remove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=109)*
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

### Factory_CreateDictionary_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDictionary_Result data-text="Factory_CreateDictionary_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=244)*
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

### Factory_CreateDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateDirectory_Result data-text="Factory_CreateDirectory_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=255)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Factory_CreateDirectory_Result.response">
<td><h3 id="Factory_CreateDirectory_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDirectory_Response'>Factory_CreateDirectory_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Factory_CreateDirectory_Result.framework_err">
<td><h3 id="Factory_CreateDirectory_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Factory_CreateSender_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Factory_CreateSender_Result data-text="Factory_CreateSender_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=239)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Factory_CreateSender_Result.response">
<td><h3 id="Factory_CreateSender_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateSender_Response'>Factory_CreateSender_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Factory_CreateSender_Result.framework_err">
<td><h3 id="Factory_CreateSender_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### HandleCapability_GetHandle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleCapability_GetHandle_Result data-text="HandleCapability_GetHandle_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HandleCapability_GetHandle_Result.response">
<td><h3 id="HandleCapability_GetHandle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HandleCapability_GetHandle_Response'>HandleCapability_GetHandle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="HandleCapability_GetHandle_Result.err">
<td><h3 id="HandleCapability_GetHandle_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#HandleCapabilityError'>HandleCapabilityError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Router_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Router_Route_Result data-text="Router_Route_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=212)*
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
                <code><a class='link' href='#BedrockError'>BedrockError</a></code>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=11">MAX_DATA_LENGTH</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a [DataCapability].</p>
</td>
        </tr>
        <tr id="MAX_DICTIONARY_ITEMS_CHUNK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=14">MAX_DICTIONARY_ITEMS_CHUNK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of items returned by [DictionaryIterator].</p>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=48">MAX_NAME_LENGTH</a></td>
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
        <tr id="DictionaryKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=53">DictionaryKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td><p>The key of a <a class='link' href='#DictionaryItem'>DictionaryItem</a>. The constraints for valid keys are documented at
https://fuchsia.dev/reference/cml#names.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
