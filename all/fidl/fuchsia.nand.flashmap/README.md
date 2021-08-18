<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.nand.flashmap



## **PROTOCOLS**

## Flashmap {#Flashmap}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=42)*

<p>A protocol that allows clients to read, write, and erase areas of a NAND
flash device whose layout is defined by a coreboot flashmap.
https://doc.coreboot.org/lib/flashmap.html</p>


### Erase {#Flashmap.Erase}

<p>Erase the given region of flash. If |offset| or |size| are not erase-block-aligned, then
the erase will fail.</p>
<ul>
<li>ZX_ERR_NOT_FOUND - if the area |name| was not found.</li>
<li>ZX_ERR_OUT_OF_RANGE - if the requested range of data lies outside the
bounds of the area.</li>
<li>ZX_ERR_INTERNAL - if an internal error occurred, e.g. failure to send
FIDL requests to the underlying flash device.</li>
<li>ZX_ERR_INVALID_ARGS - if |offset| or |range| were not
erase-block-aligned.</li>
<li>Any errors that are returned by the underlying NAND implementation.</li>
</ul>


#### Request {#Flashmap.Erase_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>range</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Flashmap.Erase_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Erase_Result'>Flashmap_Erase_Result</a></code>
            </td>
        </tr></table>

### GetAreas {#Flashmap.GetAreas}

<p>Get all the areas in the flashmap.</p>


#### Request {#Flashmap.GetAreas_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Flashmap.GetAreas_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>areas</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Area'>Area</a>&gt;[255]</code>
            </td>
        </tr></table>

### GetEraseBlockSize {#Flashmap.GetEraseBlockSize}

<p>Get the smallest unit of flash that can be erased, in bytes.</p>


#### Request {#Flashmap.GetEraseBlockSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Flashmap.GetEraseBlockSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>erase_block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Read {#Flashmap.Read}

<p>Read |size| bytes from |offset| in area |name| and return it in |range|.
Returns:</p>
<ul>
<li>ZX_ERR_NOT_FOUND - if the area |name| was not found.</li>
<li>ZX_ERR_OUT_OF_RANGE - if the requested range of data lies outside the
bounds of the area.</li>
<li>ZX_ERR_INTERNAL - if an internal error occurred, e.g. failure to send
FIDL requests to the underlying flash device.</li>
<li>Any errors that are returned by the underlying NAND implementation.</li>
</ul>


#### Request {#Flashmap.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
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


#### Response {#Flashmap.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Read_Result'>Flashmap_Read_Result</a></code>
            </td>
        </tr></table>

### Write {#Flashmap.Write}

<p>Write |data| into area |name| at |offset| (within the area).
This function will read back the written data, and fail if it was not
written correctly.</p>
<ul>
<li>ZX_ERR_NOT_FOUND - if the area |name| was not found.</li>
<li>ZX_ERR_OUT_OF_RANGE - if the requested range of data lies outside the
bounds of the area.</li>
<li>ZX_ERR_INTERNAL - if an internal error occurred, e.g. failure to send
FIDL requests to the underlying flash device.</li>
<li>ZX_ERR_IO_DATA_INTEGRITY - if data read back after writing did not
match what was written.</li>
<li>Any errors that are returned by the underlying NAND implementation.</li>
</ul>


#### Request {#Flashmap.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#Flashmap.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Write_Result'>Flashmap_Write_Result</a></code>
            </td>
        </tr></table>

## Manager {#Manager}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=104)*



### Start {#Manager.Start}

<p>Find and parse the flashmap on NAND device |device| and start serving a |Flashmap| on
|server|.</p>


#### Request {#Manager.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.nand/'>fuchsia.nand</a>/<a class='link' href='../fuchsia.nand/#Broker'>Broker</a></code>
            </td>
        </tr><tr>
            <td><code>server</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Flashmap'>Flashmap</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Area  {#Area data-text="Area"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=28)*

<p>A single area of the flash.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Area.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Start address of this area on the flash, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="Area.size">
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size of this area, in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="Area.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Name of the area, used to identify it.</p>

</td>
            <td>No default</td>
        </tr><tr id="Area.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#AreaFlags'>AreaFlags</a></code>
            </td>
            <td><p>Bitfield of flags for this area.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Flashmap_Erase_Response  {#Flashmap_Erase_Response data-text="Flashmap_Erase_Response"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Flashmap_Read_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Flashmap_Read_Response data-text="Flashmap_Read_Response"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=65)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Flashmap_Read_Response.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Flashmap_Write_Response  {#Flashmap_Write_Response data-text="Flashmap_Write_Response"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=84)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Flashmap_Erase_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Flashmap_Erase_Result data-text="Flashmap_Erase_Result"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=100)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Flashmap_Erase_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Erase_Response'>Flashmap_Erase_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Flashmap_Erase_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Flashmap_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Flashmap_Read_Result data-text="Flashmap_Read_Result"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Flashmap_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Read_Response'>Flashmap_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Flashmap_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Flashmap_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Flashmap_Write_Result data-text="Flashmap_Write_Result"}
*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=84)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Flashmap_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Flashmap_Write_Response'>Flashmap_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Flashmap_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### AreaFlags [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AreaFlags}
Type: <code>uint16</code>

*Defined in [fuchsia.nand.flashmap/flashmap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=15)*

<p>Flags for an area.
https://doc.coreboot.org/lib/flashmap.html#area-flags</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AreaFlags.STATIC">
            <td>STATIC</td>
            <td>1</td>
            <td><p>Not really used.</p>

</td>
        </tr><tr id="AreaFlags.COMPRESSED">
            <td>COMPRESSED</td>
            <td>2</td>
            <td><p>Not really used.</p>

</td>
        </tr><tr id="AreaFlags.RO">
            <td>RO</td>
            <td>4</td>
            <td><p>Not really used.</p>

</td>
        </tr><tr id="AreaFlags.PRESERVE">
            <td>PRESERVE</td>
            <td>8</td>
            <td><p>Indicates that the contents of this area should be preserved when the
firmware is being rewritten.</p>

</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=10">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_AREAS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.nand.flashmap/flashmap.fidl;l=11">MAX_NUM_AREAS</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



