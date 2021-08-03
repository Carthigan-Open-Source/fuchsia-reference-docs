<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.badblock



## **PROTOCOLS**

## BadBlock {#BadBlock}
*Defined in [fuchsia.hardware.badblock/bad-block.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.badblock/bad-block.fidl;l=10)*



### GetBadBlockList {#BadBlock.GetBadBlockList}

<p>Fills in |bad_blocks| with a list of bad blocks, up until
|bad_blocks_count|. The order of blocks is undefined.
|bad_blocks_actual| will be filled in with the actual number of bad
blocks. It is recommended to first make call with |bad_blocks_count|
equal to 0 in order to determine how large the |bad_blocks| is.</p>


#### Request {#BadBlock.GetBadBlockList_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BadBlock.GetBadBlockList_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>bad_blocks</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>

### MarkBlockBad {#BadBlock.MarkBlockBad}

<p>Sets |block| as bad. If block is already marked bad, it has no effect.</p>


#### Request {#BadBlock.MarkBlockBad_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>block</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#BadBlock.MarkBlockBad_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













