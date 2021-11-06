<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fxfs



## **PROTOCOLS**

## Crypt {#Crypt}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=11)*



### CreateKey {#Crypt.CreateKey}

<p>Creates a new key wrapped with the key identified by <code>wrapping_key_id</code>.  <code>owner</code> identifies
the owner of the key and must be supplied to <code>UnwrapKeys</code>.</p>


#### Request {#Crypt.CreateKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wrapping_key_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>owner</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Crypt.CreateKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Crypt_CreateKey_Result'>Crypt_CreateKey_Result</a></code>
            </td>
        </tr></table>

### UnwrapKeys {#Crypt.UnwrapKeys}

<p>Unwraps keys that are wrapped by the key identified by <code>wrapping_key_id</code>.  <code>owner</code> must be
the same as that passed to <code>CreateKey</code>.  This can fail due to permission reasons, but an
incorrect key or owner will not fail; it will just return an unwrapped key that won't
actually decrpyt the data.</p>


#### Request {#Crypt.UnwrapKeys_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>wrapping_key_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>owner</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
        </tr></table>


#### Response {#Crypt.UnwrapKeys_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Crypt_UnwrapKeys_Result'>Crypt_UnwrapKeys_Result</a></code>
            </td>
        </tr></table>

## Volume {#Volume}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=35)*



### Create {#Volume.Create}

<p>Creates a new volume identified by name.  <code>crypt</code> should provide all key access for the
given volume.  <code>outgoing_directory</code> will contain the root and other services exposed by the
volume.</p>


#### Request {#Volume.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>crypt</code></td>
            <td>
                <code><a class='link' href='#Crypt'>Crypt</a></code>
            </td>
        </tr><tr>
            <td><code>outgoing_directory</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Volume.Create_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Volume_Create_Result'>Volume_Create_Result</a></code>
            </td>
        </tr></table>

### Unlock {#Volume.Unlock}

<p>Unlocks the volume identified by name.  <code>crypt</code> should provide all key access for the given
volume.  <code>outgoing_directory</code> will contain the root and other services exposed by the
volume.</p>


#### Request {#Volume.Unlock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr><tr>
            <td><code>crypt</code></td>
            <td>
                <code><a class='link' href='#Crypt'>Crypt</a></code>
            </td>
        </tr><tr>
            <td><code>outgoing_directory</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Volume.Unlock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Volume_Unlock_Result'>Volume_Unlock_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Crypt_CreateKey_Response  {#Crypt_CreateKey_Response data-text="Crypt_CreateKey_Response"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Crypt_CreateKey_Response.wrapped_key">
            <td><code>wrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Crypt_CreateKey_Response.unwrapped_key">
            <td><code>unwrapped_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Crypt_UnwrapKeys_Response  {#Crypt_UnwrapKeys_Response data-text="Crypt_UnwrapKeys_Response"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=30)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Crypt_UnwrapKeys_Response.unwrapped_keys">
            <td><code>unwrapped_keys</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Volume_Create_Response  {#Volume_Create_Response data-text="Volume_Create_Response"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=52)*




&lt;EMPTY&gt;

### Volume_Unlock_Response  {#Volume_Unlock_Response data-text="Volume_Unlock_Response"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=43)*




&lt;EMPTY&gt;







## **UNIONS**

### Crypt_CreateKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Crypt_CreateKey_Result data-text="Crypt_CreateKey_Result"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=17)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Crypt_CreateKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Crypt_CreateKey_Response'>Crypt_CreateKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Crypt_CreateKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Crypt_UnwrapKeys_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Crypt_UnwrapKeys_Result data-text="Crypt_UnwrapKeys_Result"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=30)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Crypt_UnwrapKeys_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Crypt_UnwrapKeys_Response'>Crypt_UnwrapKeys_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Crypt_UnwrapKeys_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Volume_Create_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Volume_Create_Result data-text="Volume_Create_Result"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=52)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Volume_Create_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Volume_Create_Response'>Volume_Create_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Volume_Create_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Volume_Unlock_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Volume_Unlock_Result data-text="Volume_Unlock_Result"}
*Defined in [fuchsia.fxfs/fxfs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/fxfs/fidl/fxfs.fidl;l=43)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Volume_Unlock_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Volume_Unlock_Response'>Volume_Unlock_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Volume_Unlock_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







