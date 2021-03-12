[TOC]

# fuchsia.hardware.mipicsi


## **PROTOCOLS**

## MipiCsi {#MipiCsi}
*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=53)*


### DeInit {#fuchsia.hardware.mipicsi/MipiCsi.DeInit}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Init {#fuchsia.hardware.mipicsi/MipiCsi.Init}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mipi_info</code></td>
            <td>
                <code><a class='link' href='#MipiInfo'>MipiInfo</a></code>
            </td>
        </tr><tr>
            <td><code>adap_info</code></td>
            <td>
                <code><a class='link' href='#MipiAdapInfo'>MipiAdapInfo</a></code>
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

### MipiAdapInfo {#MipiAdapInfo}
*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MipiAdapInfo.resolution">
            <td><code>resolution</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Dimensions'>Dimensions</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiAdapInfo.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#MipiImageFormat'>MipiImageFormat</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiAdapInfo.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#MipiModes'>MipiModes</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiAdapInfo.path">
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='#MipiPath'>MipiPath</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MipiInfo {#MipiInfo}
*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MipiInfo.channel">
            <td><code>channel</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiInfo.lanes">
            <td><code>lanes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiInfo.ui_value">
            <td><code>ui_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MipiInfo.csi_version">
            <td><code>csi_version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### MipiImageFormat {#MipiImageFormat}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=21)*

<p>Values for Image Formats.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MipiImageFormat.AM_RAW6">
            <td><code>AM_RAW6</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MipiImageFormat.AM_RAW7">
            <td><code>AM_RAW7</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="MipiImageFormat.AM_RAW8">
            <td><code>AM_RAW8</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="MipiImageFormat.AM_RAW10">
            <td><code>AM_RAW10</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="MipiImageFormat.AM_RAW12">
            <td><code>AM_RAW12</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="MipiImageFormat.AM_RAW14">
            <td><code>AM_RAW14</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>

### MipiModes {#MipiModes}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=31)*

<p>Values for different MIPI modes.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MipiModes.DDR_MODE">
            <td><code>DDR_MODE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="MipiModes.DIR_MODE">
            <td><code>DIR_MODE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MipiModes.DOL_MODE">
            <td><code>DOL_MODE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### MipiPath {#MipiPath}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.mipicsi/mipicsi.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mipicsi/mipicsi.banjo;l=40)*

<p>Values for virtual channel.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MipiPath.PATH0">
            <td><code>PATH0</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="MipiPath.PATH1">
            <td><code>PATH1</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











