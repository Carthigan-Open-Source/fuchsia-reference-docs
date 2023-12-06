<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.sandbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Dict {#Dict}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=77)*


### Clone2 {#Dict.Clone2}




#### Request {#Dict.Clone2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a>&gt;</code>
            </td>
        </tr>
</table>


### Copy {#Dict.Copy}

<p>Create a new dictionary that contains a clone of all the entries in
this dictionary.</p>
<p>For example, if this dictionary contains nested dictionaries, the newly
created dictionary will contain references to those same nested
dictionaries because the entries are cloned rather than copied.</p>



#### Request {#Dict.Copy_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Dict'>Dict</a>&gt;</code>
            </td>
        </tr>
</table>


### Drain {#Dict.Drain}

<p>Removes all the entries in this dictionary.</p>
<p>If <code>contents</code> is not provided, all the items are discarded without
enumerating them.</p>



#### Request {#Dict.Drain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>contents</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictIterator'>DictIterator</a>&gt;?</code>
            </td>
        </tr>
</table>


### Enumerate {#Dict.Enumerate}

<p>Enumerates the entries in this dictionary.</p>
<p>Creates a clone of each item during enumeration.</p>



#### Request {#Dict.Enumerate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>contents</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#DictIterator'>DictIterator</a>&gt;</code>
            </td>
        </tr>
</table>


### Get {#Dict.Get}

<p>Get a clone of a capability from this dictionary.</p>
<ul>
<li>error <code>DictError.NOT_FOUND</code> if the dict does not contain the key.</li>
</ul>



#### Request {#Dict.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictKey'>DictKey</a></code>
            </td>
        </tr>
</table>


#### Response {#Dict.Get_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dict_Get_Result'>Dict_Get_Result</a></code>
            </td>
        </tr>
</table>

### Insert {#Dict.Insert}

<p>Inserts a key-value pair into the dict.</p>
<ul>
<li>error <code>DictError.ALREADY_EXISTS</code> if the dict already contains an
item with the same key.</li>
</ul>



#### Request {#Dict.Insert_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictKey'>DictKey</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr>
</table>


#### Response {#Dict.Insert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dict_Insert_Result'>Dict_Insert_Result</a></code>
            </td>
        </tr>
</table>

### Read {#Dict.Read}

<p>Returns all items in this dict, sorted by key in natural order.</p>
<p>This operation creates shallow clones of values.</p>



#### Request {#Dict.Read_Request}

&lt;EMPTY&gt;


#### Response {#Dict.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dict_Read_Result'>Dict_Read_Result</a></code>
            </td>
        </tr>
</table>

### Remove {#Dict.Remove}

<p>Removes a key from the dict, returning the <a class='link' href='#Capability'>Capability</a> value.</p>
<ul>
<li>error <code>DictError.NOT_FOUND</code> if the dict does not contain the key.</li>
</ul>



#### Request {#Dict.Remove_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictKey'>DictKey</a></code>
            </td>
        </tr>
</table>


#### Response {#Dict.Remove_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Dict_Remove_Result'>Dict_Remove_Result</a></code>
            </td>
        </tr>
</table>

## DictIterator {#DictIterator}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=141)*


### GetNext {#DictIterator.GetNext}




#### Request {#DictIterator.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#DictIterator.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DictIterator_GetNext_Result'>DictIterator_GetNext_Result</a></code>
            </td>
        </tr>
</table>

## Factory {#Factory}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=170)*
<p>Entrypoint for instantiation of sandbox types.</p>


### CreateConnector {#Factory.CreateConnector}

<p>Creates a connector (pair of <a class='link' href='#Sender'>Sender</a> and <a class='link' href='#Receiver'>Receiver</a>).</p>



#### Request {#Factory.CreateConnector_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>sender</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Sender'>Sender</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>receiver</code></td>
            <td>
                <code><a class='link' href='#Receiver'>Receiver</a></code>
            </td>
        </tr>
</table>


### CreateDict {#Factory.CreateDict}

<p>Creates a <a class='link' href='#Dict'>Dict</a> initialized with <code>items</code>.</p>



#### Request {#Factory.CreateDict_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictItem'>DictItem</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Dict'>Dict</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Factory.CreateDict_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDict_Result'>Factory_CreateDict_Result</a></code>
            </td>
        </tr>
</table>

## HandleCapability {#HandleCapability}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=16)*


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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=159)*


### Clone2 {#Receiver.Clone2}




#### Request {#Receiver.Clone2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a>&gt;</code>
            </td>
        </tr>
</table>


### Receive {#Receiver.Receive}

<p>Receives a Capability.</p>



#### Request {#Receiver.Receive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr>
</table>


## Sender {#Sender}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=148)*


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


### Open {#Sender.Open}

<p>Opens a new object relative to this directory object.</p>
<p><code>path</code> may contain multiple segments, separated by &quot;/&quot; characters, and should never be
empty; i.e. &quot;&quot; is an invalid path. A trailing slash implies OpenFlags.DIRECTORY. Components
must not be empty (i.e. &quot;foo//bar&quot; is invalid). &quot;..&quot; is disallowed anywhere in the path. &quot;.&quot;
is only allowed if the path is exactly &quot;.&quot;, but not otherwise. A leading '/' is allowed (and
is treated the same way as if not present, i.e. &quot;/foo/bar' and &quot;foo/bar&quot; are the same).</p>
<p>If an unknown value is sent for flags the connection should be closed.</p>
<p><code>OpenFlags.RIGHT_*</code> flags provided in <code>flags</code> will restrict access rights on
the <code>object</code> channel which will be connected to the opened entity.</p>
<p>Rights are never increased. When you open a nested entity within a directory, you may only
request the same rights as what the directory connection already has, or a subset of those.
Exceeding those rights causes an access denied error to be transmitted in the
<code>OnOpen</code> event if applicable, and the <code>object</code> connection closed.</p>
<p><code>mode</code> is ignored.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>



#### Request {#Sender.Open_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OpenFlags'>OpenFlags</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ModeType'>ModeType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>path</code></td>
            <td>
                <code>string[4095]</code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr>
</table>


### Send {#Sender.Send}

<p>Sends a Capability over this sender.</p>



#### Request {#Sender.Send_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### DictItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictItem data-text="DictItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=55)*
<p>A key-value pair in a <a class='link' href='#Dict'>Dict</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictItem.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#DictKey'>DictKey</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DictItem.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DictIterator_GetNext_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictIterator_GetNext_Response data-text="DictIterator_GetNext_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=142)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictIterator_GetNext_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictItem'>DictItem</a>&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dict_Get_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Get_Response data-text="Dict_Get_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=94)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dict_Get_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dict_Insert_Response  {#Dict_Insert_Response data-text="Dict_Insert_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=87)*

&lt;EMPTY&gt;

### Dict_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Read_Response data-text="Dict_Read_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=111)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dict_Read_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictItem'>DictItem</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Dict_Remove_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Remove_Response data-text="Dict_Remove_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=103)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Dict_Remove_Response.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Factory_CreateDict_Response  {#Factory_CreateDict_Response data-text="Factory_CreateDict_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=182)*

&lt;EMPTY&gt;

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

### OptionalCapability [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OptionalCapability data-text="OptionalCapability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=33)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OptionalCapability.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnitCapability  {#UnitCapability data-text="UnitCapability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=38)*

&lt;EMPTY&gt;


## **ENUMS**

### DictError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DictError data-text="DictError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=61)*
<p>Error returned from methods in <a class='link' href='#Dict'>Dict</a>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DictError.NOT_FOUND">
<td><h3 id="DictError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>The Dict does not contain an item with the given key.</p>
</td>
        </tr>
        <tr id="DictError.ALREADY_EXISTS">
<td><h3 id="DictError.ALREADY_EXISTS" class="add-link hide-from-toc">ALREADY_EXISTS</h3></td>
            <td><code>2</code></td>
            <td><p>The Dict already contains an item with the given key.</p>
</td>
        </tr>
        <tr id="DictError.BAD_CAPABILITY">
<td><h3 id="DictError.BAD_CAPABILITY" class="add-link hide-from-toc">BAD_CAPABILITY</h3></td>
            <td><code>3</code></td>
            <td><p>The Capability is invalid.</p>
<p>Capabilites must be created by sandbox, via
<code>fuchsia.component.sandbox.Factory</code> or returned from other
Component Framework APIs.</p>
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



## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Capability data-text="Capability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=37)*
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
        <tr id="Capability.opaque">
<td><h3 id="Capability.opaque" class="add-link hide-from-toc">2</h3></td>
            <td><code>opaque</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.handle">
<td><h3 id="Capability.handle" class="add-link hide-from-toc">3</h3></td>
            <td><code>handle</code></td>
            <td>
                <code><a class='link' href='#HandleCapability'>HandleCapability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.data">
<td><h3 id="Capability.data" class="add-link hide-from-toc">4</h3></td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#DataCapability'>DataCapability</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.cloneable">
<td><h3 id="Capability.cloneable" class="add-link hide-from-toc">5</h3></td>
            <td><code>cloneable</code></td>
            <td>
                <code><a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.dict">
<td><h3 id="Capability.dict" class="add-link hide-from-toc">6</h3></td>
            <td><code>dict</code></td>
            <td>
                <code><a class='link' href='#Dict'>Dict</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.sender">
<td><h3 id="Capability.sender" class="add-link hide-from-toc">7</h3></td>
            <td><code>sender</code></td>
            <td>
                <code><a class='link' href='#Sender'>Sender</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.receiver">
<td><h3 id="Capability.receiver" class="add-link hide-from-toc">8</h3></td>
            <td><code>receiver</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Receiver'>Receiver</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.open">
<td><h3 id="Capability.open" class="add-link hide-from-toc">9</h3></td>
            <td><code>open</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Openable'>Openable</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.directory">
<td><h3 id="Capability.directory" class="add-link hide-from-toc">10</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Capability.optional">
<td><h3 id="Capability.optional" class="add-link hide-from-toc">11</h3></td>
            <td><code>optional</code></td>
            <td>
                <code><a class='link' href='#OptionalCapability'>OptionalCapability</a></code>
            </td>
            <td></td>
        </tr>
</table>

### DataCapability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DataCapability data-text="DataCapability"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=26)*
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

### DictIterator_GetNext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictIterator_GetNext_Result data-text="DictIterator_GetNext_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=142)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictIterator_GetNext_Result.response">
<td><h3 id="DictIterator_GetNext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DictIterator_GetNext_Response'>DictIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictIterator_GetNext_Result.">
<td><h3 id="DictIterator_GetNext_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="DictIterator_GetNext_Result.framework_err">
<td><h3 id="DictIterator_GetNext_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dict_Get_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Get_Result data-text="Dict_Get_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=94)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dict_Get_Result.response">
<td><h3 id="Dict_Get_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dict_Get_Response'>Dict_Get_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Get_Result.err">
<td><h3 id="Dict_Get_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictError'>DictError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Get_Result.framework_err">
<td><h3 id="Dict_Get_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dict_Insert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dict_Insert_Result data-text="Dict_Insert_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dict_Insert_Result.response">
<td><h3 id="Dict_Insert_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dict_Insert_Response'>Dict_Insert_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Insert_Result.err">
<td><h3 id="Dict_Insert_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictError'>DictError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Insert_Result.framework_err">
<td><h3 id="Dict_Insert_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dict_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Read_Result data-text="Dict_Read_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=111)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dict_Read_Result.response">
<td><h3 id="Dict_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dict_Read_Response'>Dict_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Read_Result.">
<td><h3 id="Dict_Read_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Read_Result.framework_err">
<td><h3 id="Dict_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Dict_Remove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Remove_Result data-text="Dict_Remove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=103)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Dict_Remove_Result.response">
<td><h3 id="Dict_Remove_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Dict_Remove_Response'>Dict_Remove_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Remove_Result.err">
<td><h3 id="Dict_Remove_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictError'>DictError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Dict_Remove_Result.framework_err">
<td><h3 id="Dict_Remove_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Factory_CreateDict_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Factory_CreateDict_Result data-text="Factory_CreateDict_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=182)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Factory_CreateDict_Result.response">
<td><h3 id="Factory_CreateDict_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Factory_CreateDict_Response'>Factory_CreateDict_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Factory_CreateDict_Result.err">
<td><h3 id="Factory_CreateDict_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictError'>DictError</a></code>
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
        <tr id="MAX_DICT_ITEMS_CHUNK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=14">MAX_DICT_ITEMS_CHUNK</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of items returned by [DictIterator].</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DictKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=52">DictKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fidl/'>fidl</a>/<a class='link' href='../fidl/#MAX'>MAX</a></code>]</td>
            <td><p>The key of a <a class='link' href='#DictItem'>DictItem</a>.</p>
</td>
        </tr>
</table>
