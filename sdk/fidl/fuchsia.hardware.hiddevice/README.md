<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.hiddevice



## **PROTOCOLS**

## HidDevice {#HidDevice}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=37)*



### GetDescriptor {#HidDevice.GetDescriptor}



#### Request {#HidDevice.GetDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HidDevice.GetDescriptor_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>descriptor</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### GetHidDeviceInfo {#HidDevice.GetHidDeviceInfo}



#### Request {#HidDevice.GetHidDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HidDevice.GetHidDeviceInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HidDeviceInfo'>HidDeviceInfo</a></code>
            </td>
        </tr></table>

### GetReport {#HidDevice.GetReport}

<p>Request a given report. Can be used to get FEATURE and INPUT reports. Getting an OUTPUT
report is an error. This should be used most frequently to get FEATURE reports,
since most devices will send normal INPUT reports through the Listener API.</p>


#### Request {#HidDevice.GetReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rpt_type</code></td>
            <td>
                <code><a class='link' href='#HidReportType'>HidReportType</a></code>
            </td>
        </tr><tr>
            <td><code>rpt_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#HidDevice.GetReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### RegisterListener {#HidDevice.RegisterListener}

<p>Register a listener to begin receiving HID Reports. At the moment only a single listener
is supported. It is an error to call this without unregistering.</p>


#### Request {#HidDevice.RegisterListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#HidReportListener'>HidReportListener</a></code>
            </td>
        </tr></table>


#### Response {#HidDevice.RegisterListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetReport {#HidDevice.SetReport}

<p>Set a given report. Only FEATURE and OUTPUT type reports can be set. Setting an INPUT
report is an error.</p>


#### Request {#HidDevice.SetReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rpt_type</code></td>
            <td>
                <code><a class='link' href='#HidReportType'>HidReportType</a></code>
            </td>
        </tr><tr>
            <td><code>rpt_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>


#### Response {#HidDevice.SetReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterListener {#HidDevice.UnregisterListener}

<p>Unregister the listener.</p>


#### Request {#HidDevice.UnregisterListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## HidReportListener {#HidReportListener}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=20)*



### ReceiveReport {#HidReportListener.ReceiveReport}

<p>Sends a single report to the listener. This comes with a timestamp that was gotten
from the computer's monotonic clock.</p>


#### Request {#HidReportListener.ReceiveReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>report</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr><tr>
            <td><code>report_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### HidDeviceInfo  {#HidDeviceInfo data-text="HidDeviceInfo"}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=29)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HidDeviceInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidDeviceInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidDeviceInfo.version">
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### HidReportType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HidReportType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hiddevice/hiddevice.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HidReportType.INPUT">
            <td><code>INPUT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="HidReportType.OUTPUT">
            <td><code>OUTPUT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="HidReportType.FEATURE">
            <td><code>FEATURE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HID_MAX_DESC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=14">HID_MAX_DESC_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="HID_MAX_REPORT_IDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=16">HID_MAX_REPORT_IDS</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="HID_MAX_REPORT_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.fidl;l=15">HID_MAX_REPORT_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



