<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.bluetooth.test

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Gatt {#Gatt}
*Defined in [fuchsia.bluetooth.test/gatt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.test/gatt.fidl;l=11)*


### ResolvePeerAttHandle {#Gatt.ResolvePeerAttHandle}

<p>Resolves a peer's attribute handle into a service and characteristic handle.</p>



#### Request {#Gatt.ResolvePeerAttHandle_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GattResolvePeerAttHandleRequest'>GattResolvePeerAttHandleRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Gatt.ResolvePeerAttHandle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gatt_ResolvePeerAttHandle_Result'>Gatt_ResolvePeerAttHandle_Result</a></code>
            </td>
        </tr>
</table>




## **TABLES**

### GattResolvePeerAttHandleRequest  {#GattResolvePeerAttHandleRequest data-text="GattResolvePeerAttHandleRequest"}


*Defined in [fuchsia.bluetooth.test/gatt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.test/gatt.fidl;l=13)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GattResolvePeerAttHandleRequest.id">
<td><h3 id="GattResolvePeerAttHandleRequest.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
            <td><p>Required. The ID of the peer that the attribute handle belongs to.</p>
</td>
        </tr>
        <tr id="GattResolvePeerAttHandleRequest.attribute_handle">
<td><h3 id="GattResolvePeerAttHandleRequest.attribute_handle" class="add-link hide-from-toc">2</h3></td>
            <td><code>attribute_handle</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Required. The peer's attribute handle to resolve.</p>
</td>
        </tr>
</table>

### Gatt_ResolvePeerAttHandle_Response  {#Gatt_ResolvePeerAttHandle_Response data-text="Gatt_ResolvePeerAttHandle_Response"}


*Defined in [fuchsia.bluetooth.test/gatt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.test/gatt.fidl;l=19)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Gatt_ResolvePeerAttHandle_Response.service_handle">
<td><h3 id="Gatt_ResolvePeerAttHandle_Response.service_handle" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_handle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#ServiceHandle'>ServiceHandle</a></code>
            </td>
            <td><p>The service handle that the peer's attribute handle is associated with.</p>
</td>
        </tr>
        <tr id="Gatt_ResolvePeerAttHandle_Response.characteristic_handle">
<td><h3 id="Gatt_ResolvePeerAttHandle_Response.characteristic_handle" class="add-link hide-from-toc">2</h3></td>
            <td><code>characteristic_handle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth.gatt2/'>fuchsia.bluetooth.gatt2</a>/<a class='link' href='../fuchsia.bluetooth.gatt2/#Handle'>Handle</a></code>
            </td>
            <td><p>The characteristic handle that the peer's attribute handle is associated with.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Gatt_ResolvePeerAttHandle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gatt_ResolvePeerAttHandle_Result data-text="Gatt_ResolvePeerAttHandle_Result"}
*Defined in [fuchsia.bluetooth.test/gatt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.test/gatt.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gatt_ResolvePeerAttHandle_Result.response">
<td><h3 id="Gatt_ResolvePeerAttHandle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gatt_ResolvePeerAttHandle_Response'>Gatt_ResolvePeerAttHandle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gatt_ResolvePeerAttHandle_Result.framework_err">
<td><h3 id="Gatt_ResolvePeerAttHandle_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



