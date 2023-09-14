<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component.sandbox

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Dict {#Dict}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=35)*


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

<p>Returns all items in this dict. Requires that all capabilities in the dict
are cloneable. This will clone each capability in the dict and return handles
to the cloned capabilities.</p>
<ul>
<li>error <code>DictError.NOT_CLONEABLE</code> if any of the capabilities in the dict
could not be cloned.</li>
</ul>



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

## Factory {#Factory}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=83)*
<p>Entrypoint for instantiation of sandbox types.</p>


### CreateConnector {#Factory.CreateConnector}

<p>Create a connector (pair of <code>Sender</code> and <code>Receiver</code>).</p>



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

<p>Create a dictionary initialized with <code>items</code>.</p>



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

## Receiver {#Receiver}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=74)*


### Receive {#Receiver.Receive}

<p>Receives a single Capability handle.</p>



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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=67)*


### Send {#Sender.Send}

<p>Sends a single Capability handle over this sender.</p>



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


#### Response {#Sender.Send_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Sender_Send_Result'>Sender_Send_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DictItem [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DictItem data-text="DictItem"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=15)*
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

### Dict_Insert_Response  {#Dict_Insert_Response data-text="Dict_Insert_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=40)*

&lt;EMPTY&gt;

### Dict_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Read_Response data-text="Dict_Read_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=57)*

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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=47)*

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
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=94)*

&lt;EMPTY&gt;

### Sender_Send_Response  {#Sender_Send_Response data-text="Sender_Send_Response"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=71)*

&lt;EMPTY&gt;


## **ENUMS**

### DictError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DictError data-text="DictError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=21)*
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
        <tr id="DictError.BAD_HANDLE">
<td><h3 id="DictError.BAD_HANDLE" class="add-link hide-from-toc">BAD_HANDLE</h3></td>
            <td><code>3</code></td>
            <td><p>The <code>Capability</code> handle was invalid.</p>
</td>
        </tr>
        <tr id="DictError.NOT_CLONEABLE">
<td><h3 id="DictError.NOT_CLONEABLE" class="add-link hide-from-toc">NOT_CLONEABLE</h3></td>
            <td><code>4</code></td>
            <td><p>A capability could not be cloned.</p>
</td>
        </tr>
</table>

### SenderError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SenderError data-text="SenderError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=62)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SenderError.BAD_HANDLE">
<td><h3 id="SenderError.BAD_HANDLE" class="add-link hide-from-toc">BAD_HANDLE</h3></td>
            <td><code>1</code></td>
            <td><p>The <code>Capability</code> handle was invalid.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Dict_Insert_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Dict_Insert_Result data-text="Dict_Insert_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=40)*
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
</table>

### Dict_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Read_Result data-text="Dict_Read_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=57)*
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
        <tr id="Dict_Read_Result.err">
<td><h3 id="Dict_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DictError'>DictError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Dict_Remove_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Dict_Remove_Result data-text="Dict_Remove_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=47)*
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
</table>

### Factory_CreateDict_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Factory_CreateDict_Result data-text="Factory_CreateDict_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=94)*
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

### Sender_Send_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Sender_Send_Result data-text="Sender_Send_Result"}
*Defined in [fuchsia.component.sandbox/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Sender_Send_Result.response">
<td><h3 id="Sender_Send_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Sender_Send_Response'>Sender_Send_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Sender_Send_Result.err">
<td><h3 id="Sender_Send_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SenderError'>SenderError</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Capability">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=9">Capability</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A capability of unknown type.</p>
</td>
        </tr>
        <tr id="DictKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.sandbox/sandbox.fidl;l=12">DictKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fidl/'>fidl</a>/<a class='link' href='../fidl/#MAX'>MAX</a></code>]</td>
            <td><p>The key of a <a class='link' href='#DictItem'>DictItem</a>.</p>
</td>
        </tr>
</table>
