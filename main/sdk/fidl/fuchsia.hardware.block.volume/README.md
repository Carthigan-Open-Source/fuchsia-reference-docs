<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.block.volume

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Node {#Node}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=12)*


### AddChild {#Node.AddChild}

<p>Adds a child node to this node.</p>
<p>The driver framework will locate an appropriate driver to bind the child to.</p>



#### Request {#Node.AddChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeController'>NodeController</a></code>
            </td>
        </tr>
</table>


#### Response {#Node.AddChild_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Result'>Node_AddChild_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Node_AddChild_Response  {#Node_AddChild_Response data-text="Node_AddChild_Response"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=19)*

&lt;EMPTY&gt;




## **UNIONS**

### Node_AddChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_AddChild_Result data-text="Node_AddChild_Result"}
*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_AddChild_Result.response">
<td><h3 id="Node_AddChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Response'>Node_AddChild_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_AddChild_Result.err">
<td><h3 id="Node_AddChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeError'>NodeError</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.block.volume/volume.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=22)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="volume">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=23">volume</a></td>
            <td>
                <code>fuchsia.storage.block/Block</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="inline_encryption">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=24">inline_encryption</a></td>
            <td>
                <code>fuchsia.hardware.inlineencryption/Device</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="node">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=25">node</a></td>
            <td>
                <code>fuchsia.hardware.block.volume/Node</code>
            </td>
            <td>Channel</td>
        </tr>
        <tr id="token">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.volume/volume.fidl;l=26">token</a></td>
            <td>
                <code>fuchsia.driver.token/NodeToken</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
