<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.nvram



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.nvram/nvram.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=12)*

<p>A device that contains some small amount of non-volatile storage.</p>


### GetSize {#Device.GetSize}

<p>Get the size of the NVRAM NVRAM.</p>


#### Request {#Device.GetSize_Request}
&lt;EMPTY&gt;


#### Response {#Device.GetSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Read {#Device.Read}

<p>Read |size| bytes of data starting at |offset|.
Returns ZX_ERR_OUT_OF_RANGE if the data extends past the end of the
nvram.</p>


#### Request {#Device.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Result'>Device_Read_Result</a></code>
            </td>
        </tr></table>

### Write {#Device.Write}

<p>Write |data| starting at |offset|.
Returns ZX_ERR_OUT_OF_RANGE if the data extends past the end of the
nvram.</p>


#### Request {#Device.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
        </tr></table>


#### Response {#Device.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Result'>Device_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_Read_Response  {#Device_Read_Response data-text="Device_Read_Response"}
*Defined in [fuchsia.hardware.nvram/nvram.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=24)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_Write_Response  {#Device_Write_Response data-text="Device_Write_Response"}
*Defined in [fuchsia.hardware.nvram/nvram.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=34)*




&lt;EMPTY&gt;







## **UNIONS**

### Device_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Read_Result data-text="Device_Read_Result"}
*Defined in [fuchsia.hardware.nvram/nvram.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=24)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_Read_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Response'>Device_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Read_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Write_Result data-text="Device_Write_Result"}
*Defined in [fuchsia.hardware.nvram/nvram.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=34)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_Write_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Response'>Device_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Write_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="NVRAM_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nvram/nvram.fidl;l=9">NVRAM_MAX</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum amount of data that can be transferred in a single transaction.</p>

</td>
        </tr>
    
</table>



