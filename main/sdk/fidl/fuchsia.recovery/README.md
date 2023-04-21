<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.recovery

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## FactoryReset {#FactoryReset}
*Defined in [fuchsia.recovery/factory_reset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.recovery/factory_reset.fidl;l=11)*
<p>A protocol for intitiating a factory reset.</p>


### Reset {#FactoryReset.Reset}

<p>Request an immediate factory reset. If unsuccessful will return an
error.</p>



#### Request {#FactoryReset.Reset_Request}

&lt;EMPTY&gt;


#### Response {#FactoryReset.Reset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>







