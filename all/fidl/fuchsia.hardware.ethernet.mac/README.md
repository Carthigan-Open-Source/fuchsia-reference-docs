[TOC]

# fuchsia.hardware.ethernet.mac


## **PROTOCOLS**

## EthMac {#EthMac}
*Defined in [fuchsia.hardware.ethernet.mac/ethernet-mac.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.banjo;l=17)*


### MdioRead {#fuchsia.hardware.ethernet.mac/EthMac.MdioRead}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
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

### MdioWrite {#fuchsia.hardware.ethernet.mac/EthMac.MdioWrite}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RegisterCallbacks {#fuchsia.hardware.ethernet.mac/EthMac.RegisterCallbacks}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#EthMacCallbacks'>EthMacCallbacks</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## EthMacCallbacks {#EthMacCallbacks}
*Defined in [fuchsia.hardware.ethernet.mac/ethernet-mac.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.banjo;l=12)*


### ConfigPhy {#fuchsia.hardware.ethernet.mac/EthMacCallbacks.ConfigPhy}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mac</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
        </tr></table>


#### Response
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.ethernet.mac/ethernet-mac.banjo;l=9">MAC_ARRAY_LENGTH</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



