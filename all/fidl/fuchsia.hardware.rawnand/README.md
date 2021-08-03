<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.rawnand



## **PROTOCOLS**

## RawNand {#RawNand}
*Defined in [fuchsia.hardware.rawnand/rawnand.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.rawnand/rawnand.fidl;l=11)*



### EraseBlock {#RawNand.EraseBlock}

<p>Erase NAND block.</p>
<p>Should return ZX_ERR_IO <em>only</em> when error ocurred due to underlying hardware.</p>


#### Request {#RawNand.EraseBlock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nandpage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#RawNand.EraseBlock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetNandInfo {#RawNand.GetNandInfo}



#### Request {#RawNand.GetNandInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RawNand.GetNandInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.nandinfo/'>fuchsia.hardware.nandinfo</a>/<a class='link' href='../fuchsia.hardware.nandinfo/#NandInfo'>NandInfo</a></code>
            </td>
        </tr></table>

### ReadPageHwecc {#RawNand.ReadPageHwecc}

<p>Read one NAND page and its out-of-band data with hardware ECC.</p>


#### Request {#RawNand.ReadPageHwecc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nandpage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#RawNand.ReadPageHwecc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>oob</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>ecc_correct</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### WritePageHwecc {#RawNand.WritePageHwecc}

<p>Write one NAND page and its out-of-band data with hardware ECC.</p>
<p>Should return ZX_ERR_IO <em>only</em> when an error ocurred due to underlying hardware.</p>


#### Request {#RawNand.WritePageHwecc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>oob</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>nandpage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#RawNand.WritePageHwecc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













