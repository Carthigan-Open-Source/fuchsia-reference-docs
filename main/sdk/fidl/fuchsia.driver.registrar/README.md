<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.registrar

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 17</span></div>


## **PROTOCOLS**

## DriverRegistrar {#DriverRegistrar}
*Defined in [fuchsia.driver.registrar/driver-registrar.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.registrar/driver-registrar.fidl;l=11)*
<p>Protocol for registering ephemeral driver packages.</p>


### Register {#DriverRegistrar.Register}

<p>Informs the driver framework of an ephemeral driver. The metadata will
be cached by the driver index to be used in future matching operations.</p>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_PROTOCOL_NOT_SUPPORTED</code> if the ephermeral driver config
<code>enable_ephemeral_drivers</code> is not enabled.</li>
<li><code>ZX_ERR_ACCESS_DENIED</code> if the device does not have permissions
to fetch the package.</li>
<li><code>ZX_ERR_ALREADY_EXISTS</code> if the driver component being registered
already exists in the boot or base drivers list.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the package does not exist or it is missing
a manifest or /pkg directory.</li>
<li><code>ZX_ERR_IO</code> if there is some other unspecified error during I/O.</li>
<li><code>ZX_ERR_ADDRESS_UNREACHABLE</code> if the package resolver does not
know about the repo or the url cannot be parsed.</li>
<li><code>ZX_ERR_INVALID_ARGS</code> if the component decl cannot be parsed.</li>
<li><code>ZX_ERR_NO_SPACE</code> if the device is out of space.</li>
<li><code>ZX_ERR_UNAVAILABLE</code> if the package resolver could not be reached.</li>
<li><code>ZX_ERR_INTERNAL</code> if an unspecified error was encountered.</li>
</ul>
</li>
</ul>



#### Request {#DriverRegistrar.Register_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>driver_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
</table>


#### Response {#DriverRegistrar.Register_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DriverRegistrar_Register_Result'>DriverRegistrar_Register_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DriverRegistrar_Register_Response  {#DriverRegistrar_Register_Response data-text="DriverRegistrar_Register_Response"}
*Defined in [fuchsia.driver.registrar/driver-registrar.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.registrar/driver-registrar.fidl;l=32)*

&lt;EMPTY&gt;




## **UNIONS**

### DriverRegistrar_Register_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DriverRegistrar_Register_Result data-text="DriverRegistrar_Register_Result"}
*Defined in [fuchsia.driver.registrar/driver-registrar.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.registrar/driver-registrar.fidl;l=32)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverRegistrar_Register_Result.response">
<td><h3 id="DriverRegistrar_Register_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverRegistrar_Register_Response'>DriverRegistrar_Register_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DriverRegistrar_Register_Result.err">
<td><h3 id="DriverRegistrar_Register_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DriverRegistrar_Register_Result.framework_err">
<td><h3 id="DriverRegistrar_Register_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



