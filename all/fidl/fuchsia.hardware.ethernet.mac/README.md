<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.ethernet.mac



## **PROTOCOLS**

## EthMac {#EthMac}
*Defined in [fuchsia.hardware.ethernet.mac/ethernet-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.fidl;l=22)*



### MdioRead {#EthMac.MdioRead}



#### Request {#EthMac.MdioRead_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#EthMac.MdioRead_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### MdioWrite {#EthMac.MdioWrite}



#### Request {#EthMac.MdioWrite_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#EthMac.MdioWrite_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterCallbacks {#EthMac.RegisterCallbacks}



#### Request {#EthMac.RegisterCallbacks_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#EthMacCallbacks'>EthMacCallbacks</a></code>
            </td>
        </tr></table>


#### Response {#EthMac.RegisterCallbacks_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## EthMacCallbacks {#EthMacCallbacks}
*Defined in [fuchsia.hardware.ethernet.mac/ethernet-mac.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.fidl;l=12)*



### ConfigPhy {#EthMacCallbacks.ConfigPhy}



#### Request {#EthMacCallbacks.ConfigPhy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mac</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
        </tr></table>


#### Response {#EthMacCallbacks.ConfigPhy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAC_ARRAY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.fidl;l=8">MAC_ARRAY_LENGTH</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



