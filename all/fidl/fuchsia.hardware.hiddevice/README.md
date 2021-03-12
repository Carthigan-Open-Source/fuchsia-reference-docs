[TOC]

# fuchsia.hardware.hiddevice


## **PROTOCOLS**

## HidDevice {#HidDevice}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=33)*


### GetDescriptor {#fuchsia.hardware.hiddevice/HidDevice.GetDescriptor}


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
        </tr><tr>
            <td><code>descriptor</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### GetHidDeviceInfo {#fuchsia.hardware.hiddevice/HidDevice.GetHidDeviceInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HidDeviceInfo'>HidDeviceInfo</a></code>
            </td>
        </tr></table>

### GetReport {#fuchsia.hardware.hiddevice/HidDevice.GetReport}

<p>Request a given report. Can be used to get FEATURE and INPUT reports. Getting an OUTPUT
report is an error. This should be used most frequently to get FEATURE reports,
since most devices will send normal INPUT reports through the Listener API.</p>

#### Request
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


#### Response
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

### RegisterListener {#fuchsia.hardware.hiddevice/HidDevice.RegisterListener}

<p>Register a listener to begin receiving HID Reports. At the moment only a single listener
is supported. It is an error to call this without unregistering.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#HidReportListener'>HidReportListener</a></code>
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

### SetReport {#fuchsia.hardware.hiddevice/HidDevice.SetReport}

<p>Set a given report. Only FEATURE and OUTPUT type reports can be set. Setting an INPUT
report is an error.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### UnregisterListener {#fuchsia.hardware.hiddevice/HidDevice.UnregisterListener}

<p>Unregister the listener.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## HidReportListener {#HidReportListener}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=20)*


### ReceiveReport {#fuchsia.hardware.hiddevice/HidReportListener.ReceiveReport}

<p>Sends a single report to the listener. This comes with a timestamp that was gotten
from the computer's monotonic clock.</p>

#### Request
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

### HidDeviceInfo {#HidDeviceInfo}
*Defined in [fuchsia.hardware.hiddevice/hiddevice.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HidDeviceInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HidDeviceInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HidDeviceInfo.version">
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### HidReportType {#HidReportType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hiddevice/hiddevice.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HidReportType.INPUT">
            <td><code>INPUT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="HidReportType.OUTPUT">
            <td><code>OUTPUT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="HidReportType.FEATURE">
            <td><code>FEATURE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HID_MAX_DESC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=15">HID_MAX_DESC_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="HID_MAX_REPORT_IDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=17">HID_MAX_REPORT_IDS</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="HID_MAX_REPORT_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.hiddevice/hiddevice.banjo;l=16">HID_MAX_REPORT_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    
</table>



