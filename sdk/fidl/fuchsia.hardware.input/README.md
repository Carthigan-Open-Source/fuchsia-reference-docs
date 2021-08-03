<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.input



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=62)*



### GetBootProtocol {#Device.GetBootProtocol}

<p>Get the HID boot interface protocol this device supports</p>


#### Request {#Device.GetBootProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetBootProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#BootProtocol'>BootProtocol</a></code>
            </td>
        </tr></table>

### GetDeviceIds {#Device.GetDeviceIds}

<p>Get the Device's IDs. If this is a real HID device, the IDs will come from the device.
If it is a mock HID decice, the IDs will either be 0's or user defined.</p>


#### Request {#Device.GetDeviceIds_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetDeviceIds_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ids</code></td>
            <td>
                <code><a class='link' href='#DeviceIds'>DeviceIds</a></code>
            </td>
        </tr></table>

### GetDeviceReportsReader {#Device.GetDeviceReportsReader}

<p>Open a new DeviceReportsReader on this device. Opening a DeviceReportsReader
allocates a new FIFO for receiving input reports.</p>


#### Request {#Device.GetDeviceReportsReader_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reader</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceReportsReader'>DeviceReportsReader</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Device.GetDeviceReportsReader_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_GetDeviceReportsReader_Result'>Device_GetDeviceReportsReader_Result</a></code>
            </td>
        </tr></table>

### GetReport {#Device.GetReport}

<p>Send a request to the hardware for a given report described by type and id.
Returns the hardware's response. This interface is not intended
to be used for continuous polling of the reports.</p>


#### Request {#Device.GetReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ReportType'>ReportType</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#ReportId'>ReportId</a></code>
            </td>
        </tr></table>


#### Response {#Device.GetReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### GetReportDesc {#Device.GetReportDesc}

<p>Get the report descriptor</p>


#### Request {#Device.GetReportDesc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetReportDesc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desc</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### GetReportsEvent {#Device.GetReportsEvent}

<p>Receive an event that will signal on <code>ZX_USER_SIGNAL_0</code> when there are reports in the
Device's report FIFO. This signal will be de-asserted when there are no
reports in the Device's report FIFO. This event can be re-used each time
the client wishes to know if there are reports in the FIFO.</p>


#### Request {#Device.GetReportsEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetReportsEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### ReadReport {#Device.ReadReport}

<p>Read one report out of the report FIFO. Only a single report will be
returned in this API. <code>time</code> is the time the report was created, from
the view of the monotonic clock.
If status is ZX_ERR_SHOULD_WAIT the client can wait on the event
from <code>GetReportsEvent</code>.</p>


#### Request {#Device.ReadReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ReadReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr><tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### ReadReports {#Device.ReadReports}

<p>Read up to MAX_REPORT_DATA bytes of reports that have been sent from a device.
This is the interface that is supposed to be used for continuous polling.
Multiple reports can be returned from this API at a time, it is up to the client
to do the parsing of the reports with the correct sizes and offset.
It is guaranteed that only whole reports will be sent.
If there are no reports, this will return ZX_ERR_SHOULD_WAIT, and the client can
wait on the event from <code>GetReportsEvent</code>.</p>


#### Request {#Device.ReadReports_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.ReadReports_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>

### SetReport {#Device.SetReport}

<p>Set a single report of the given (type, id) pair.</p>


#### Request {#Device.SetReport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ReportType'>ReportType</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#ReportId'>ReportId</a></code>
            </td>
        </tr><tr>
            <td><code>report</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>


#### Response {#Device.SetReport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTraceId {#Device.SetTraceId}

<p>Set the trace ID that is used for HID report flow events.</p>


#### Request {#Device.SetTraceId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## DeviceReportsReader {#DeviceReportsReader}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=49)*

<p>Each <code>DeviceReportsReader</code> has its own FIFO of reports in the driver.
Calling <code>ReadReports</code> drains the Report FIFO. If the Report FIFO
fills up between calls to <code>ReadReports</code> the channel will be closed.</p>


### ReadReports {#DeviceReportsReader.ReadReports}

<p>This is a Hanging-Get function to read the reports in the
Report FIFO. This will block until there is at least one
report available.
If there is already one outstanding Hanging-Get, calling this
again will return ZX_ERR_ALREADY_BOUND.</p>


#### Request {#DeviceReportsReader.ReadReports_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DeviceReportsReader.ReadReports_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceReportsReader_ReadReports_Result'>DeviceReportsReader_ReadReports_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DeviceIds  {#DeviceIds data-text="DeviceIds"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=32)*

<p>DeviceIds lets a clients determine the vendor and product id for a device.
If the device is real HID device, then the id information
will come from the device itself. Mock HID devices may assign the
ids in the driver. If the mock HID driver does not assign ids, zeros
will be used instead.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceIds.vendor_id">
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceIds.product_id">
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DeviceIds.version">
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceReportsReader_ReadReports_Response  {#DeviceReportsReader_ReadReports_Response data-text="DeviceReportsReader_ReadReports_Response"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=55)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceReportsReader_ReadReports_Response.reports">
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Report'>Report</a>&gt;[50]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Device_GetDeviceReportsReader_Response  {#Device_GetDeviceReportsReader_Response data-text="Device_GetDeviceReportsReader_Response"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=83)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Report  {#Report data-text="Report"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=39)*

<p>A single HID Report.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Report.time">
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The time the report was created, from the view of the monotonic clock.</p>

</td>
            <td>No default</td>
        </tr><tr id="Report.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td><p>The HID report data. This is guaranteed to always be a full HID report.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BootProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BootProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BootProtocol.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BootProtocol.KBD">
            <td><code>KBD</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BootProtocol.MOUSE">
            <td><code>MOUSE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ReportType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ReportType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ReportType.INPUT">
            <td><code>INPUT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ReportType.OUTPUT">
            <td><code>OUTPUT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ReportType.FEATURE">
            <td><code>FEATURE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### DeviceReportsReader_ReadReports_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceReportsReader_ReadReports_Result data-text="DeviceReportsReader_ReadReports_Result"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceReportsReader_ReadReports_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceReportsReader_ReadReports_Response'>DeviceReportsReader_ReadReports_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceReportsReader_ReadReports_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_GetDeviceReportsReader_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_GetDeviceReportsReader_Result data-text="Device_GetDeviceReportsReader_Result"}
*Defined in [fuchsia.hardware.input/input.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetDeviceReportsReader_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetDeviceReportsReader_Response'>Device_GetDeviceReportsReader_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_GetDeviceReportsReader_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_DESC_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=16">MAX_DESC_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_REPORTS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=19">MAX_REPORTS_COUNT</a></td>
            <td>
                    <code>50</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_REPORT_DATA">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=18">MAX_REPORT_DATA</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_REPORT_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=17">MAX_REPORT_LEN</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ReportId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.input/input.fidl;l=8">ReportId</a></td>
            <td>
                <code>uint8</code></td>
            <td>
</td>
        </tr></table>

