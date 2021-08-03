<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.hidbus



## **PROTOCOLS**

## Hidbus {#Hidbus}
*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=61)*



### GetDescriptor {#Hidbus.GetDescriptor}



#### Request {#Hidbus.GetDescriptor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc_type</code></td>
            <td>
                <code><a class='link' href='#HidDescriptionType'>HidDescriptionType</a></code>
            </td>
        </tr></table>


#### Response {#Hidbus.GetDescriptor_Response}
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
        </tr></table>

### GetIdle {#Hidbus.GetIdle}



#### Request {#Hidbus.GetIdle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rpt_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Hidbus.GetIdle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>duration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### GetProtocol {#Hidbus.GetProtocol}



#### Request {#Hidbus.GetProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Hidbus.GetProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#HidProtocol'>HidProtocol</a></code>
            </td>
        </tr></table>

### GetReport {#Hidbus.GetReport}



#### Request {#Hidbus.GetReport_Request}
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


#### Response {#Hidbus.GetReport_Response}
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
        </tr></table>

### Query {#Hidbus.Query}

<p>Obtain information about the hidbus device and supported features.
Safe to call at any time.</p>


#### Request {#Hidbus.Query_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Hidbus.Query_Response}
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
                <code><a class='link' href='#HidInfo'>HidInfo</a></code>
            </td>
        </tr></table>

### SetIdle {#Hidbus.SetIdle}



#### Request {#Hidbus.SetIdle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rpt_id</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>duration</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Hidbus.SetIdle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetProtocol {#Hidbus.SetProtocol}



#### Request {#Hidbus.SetProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#HidProtocol'>HidProtocol</a></code>
            </td>
        </tr></table>


#### Response {#Hidbus.SetProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetReport {#Hidbus.SetReport}



#### Request {#Hidbus.SetReport_Request}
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
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Hidbus.SetReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#Hidbus.Start}

<p>Start the hidbus device. The device may begin queueing hid reports via
ifc-&gt;io_queue before this function returns. It is an error to start an
already-started hidbus device.</p>


#### Request {#Hidbus.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ifc</code></td>
            <td>
                <code><a class='link' href='#HidbusIfc'>HidbusIfc</a></code>
            </td>
        </tr></table>


#### Response {#Hidbus.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#Hidbus.Stop}

<p>Stop the hidbus device. Safe to call if the hidbus is already stopped.</p>


#### Request {#Hidbus.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Hidbus.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## HidbusIfc {#HidbusIfc}
*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=47)*



### IoQueue {#HidbusIfc.IoQueue}

<p>Queues a report received by the hidbus device.
Timestamp should be whenever the report was created. Ideally it should
come from the driver's IRQ callback. If the driver doesn't have
something like that it should fill this with <code>zx_clock_get_monotonic()</code></p>


#### Request {#HidbusIfc.IoQueue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response {#HidbusIfc.IoQueue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### HidInfo  {#HidInfo data-text="HidInfo"}
*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HidInfo.dev_num">
            <td><code>dev_num</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidInfo.device_class">
            <td><code>device_class</code></td>
            <td>
                <code><a class='link' href='#HidDeviceClass'>HidDeviceClass</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidInfo.boot_device">
            <td><code>boot_device</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidInfo.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidInfo.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HidInfo.version">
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

### HidDescriptionType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HidDescriptionType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HidDescriptionType.REPORT">
            <td><code>REPORT</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr></table>

### HidDeviceClass [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HidDeviceClass}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HidDeviceClass.OTHER">
            <td><code>OTHER</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="HidDeviceClass.KBD">
            <td><code>KBD</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="HidDeviceClass.POINTER">
            <td><code>POINTER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="HidDeviceClass.KBD_POINTER">
            <td><code>KBD_POINTER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### HidProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HidProtocol}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HidProtocol.BOOT">
            <td><code>BOOT</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="HidProtocol.REPORT">
            <td><code>REPORT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### HidReportType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HidReportType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.hidbus/hidbus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=14)*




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
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HID_DEVICE_CLASS_FIRST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=32">HID_DEVICE_CLASS_FIRST</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="HID_DEVICE_CLASS_LAS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=33">HID_DEVICE_CLASS_LAS</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="HID_MAX_DESC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.hidbus/hidbus.fidl;l=8">HID_MAX_DESC_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



