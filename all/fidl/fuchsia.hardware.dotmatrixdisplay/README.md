<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.dotmatrixdisplay



## **PROTOCOLS**

## DotmatrixDisplay {#DotmatrixDisplay}
*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=41)*

<p>Protocol for Dotmatrix display drivers. A Dotmatrix display is any
externally connected display that is written to pixel by pixel. These are
typically connected to over USB, I2C, or SPI, and they have a small number
of pixels. The display could be monochromatic or have RGB values. This
protocol is NOT for a display with lots of pixels or extra hardware like an
HDMI or DP display.</p>


### GetConfig {#DotmatrixDisplay.GetConfig}

<p>Get the configuration to display the screen.</p>


#### Request {#DotmatrixDisplay.GetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DotmatrixDisplay.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DotmatrixDisplayConfig'>DotmatrixDisplayConfig</a></code>
            </td>
        </tr></table>

### SetScreen {#DotmatrixDisplay.SetScreen}

<p>Set the screen memory. Calling this function will update the display.</p>


#### Request {#DotmatrixDisplay.SetScreen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>screen_buffer</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#DotmatrixDisplay.SetScreen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## DotmatrixDisplay {#DotmatrixDisplay}
*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=43)*

<p>Protocol for Dotmatrix display drivers. A Dotmatrix display is any
externally connected display that is written to pixel by pixel. These are
typically connected to over USB, I2C, or SPI, and they have a small number
of pixels. The display could be monochromatic or have RGB values. This
protocol is NOT for a display with lots of pixels or extra hardware like an
HDMI or DP display.</p>


### GetConfig {#DotmatrixDisplay.GetConfig}

<p>Get the configuration to display the screen.</p>


#### Request {#DotmatrixDisplay.GetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DotmatrixDisplay.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#DotmatrixDisplayConfig'>DotmatrixDisplayConfig</a></code>
            </td>
        </tr></table>

### SetScreen {#DotmatrixDisplay.SetScreen}

<p>Set the screen memory. Calling this function will update the display.</p>


#### Request {#DotmatrixDisplay.SetScreen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>screen_buffer</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
        </tr></table>


#### Response {#DotmatrixDisplay.SetScreen_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DotmatrixDisplayConfig  {#DotmatrixDisplayConfig data-text="DotmatrixDisplayConfig"}
*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=24)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DotmatrixDisplayConfig.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The screen's width in pixels.</p>

</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The screen's height in pixels.</p>

</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#PixelFormat'>PixelFormat</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.layout">
            <td><code>layout</code></td>
            <td>
                <code><a class='link' href='#ScreenLayout'>ScreenLayout</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DotmatrixDisplayConfig  {#DotmatrixDisplayConfig data-text="DotmatrixDisplayConfig"}
*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=27)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DotmatrixDisplayConfig.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The screen's width in pixels.</p>

</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The screen's height in pixels.</p>

</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.format">
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#PixelFormat'>PixelFormat</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DotmatrixDisplayConfig.layout">
            <td><code>layout</code></td>
            <td>
                <code><a class='link' href='#ScreenLayout'>ScreenLayout</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PixelFormat [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PixelFormat}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=9)*

<p>This describes the format for each pixel in the screen.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PixelFormat.MONOCHROME">
            <td><code>MONOCHROME</code></td>
            <td><code>0</code></td>
            <td><p>Pixels have on or off value (0 or 1). There is one bit per pixel.</p>

</td>
        </tr></table>

### PixelFormat [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PixelFormat}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=11)*

<p>This describes the format for each pixel in the screen.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PixelFormat.MONOCHROME">
            <td><code>MONOCHROME</code></td>
            <td><code>0</code></td>
            <td><p>Pixels have on or off value (0 or 1). There is one bit per pixel.</p>

</td>
        </tr></table>

### ScreenLayout [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScreenLayout}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=15)*

<p>Describes the layout of the pixels within the screen vector.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScreenLayout.COLUMN_TB_ROW_LR">
            <td><code>COLUMN_TB_ROW_LR</code></td>
            <td><code>0</code></td>
            <td><p>The vector is laid out with columns top-to-bottom. The columns
are organized into rows that go left-to-right.</p>

</td>
        </tr><tr id="ScreenLayout.ROW_LR_COLUMN_TB">
            <td><code>ROW_LR_COLUMN_TB</code></td>
            <td><code>1</code></td>
            <td><p>The vector is laid out with rows left-to-right. The rows
are organized into columns that go top-to-bottom.</p>

</td>
        </tr></table>

### ScreenLayout [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScreenLayout}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=17)*

<p>Describes the layout of the pixels within the screen vector.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScreenLayout.COLUMN_TB_ROW_LR">
            <td><code>COLUMN_TB_ROW_LR</code></td>
            <td><code>1</code></td>
            <td><p>The vector is laid out with columns top-to-bottom. The columns
are organized into rows that go left-to-right.</p>

</td>
        </tr><tr id="ScreenLayout.ROW_LR_COLUMN_TB">
            <td><code>ROW_LR_COLUMN_TB</code></td>
            <td><code>2</code></td>
            <td><p>The vector is laid out with rows left-to-right. The rows
are organized into columns that go top-to-bottom.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_BUFFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.dotmatrixdisplay/dotmatrixdisplay.fidl;l=8">MAX_BUFFER_SIZE</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



