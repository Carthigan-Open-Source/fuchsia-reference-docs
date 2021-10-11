<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.hcitest



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.hcitest/usb-hci.test.fidl;l=16)*



### Run {#Device.Run}

<p>Runs the tests</p>


#### Request {#Device.Run_Request}
&lt;EMPTY&gt;


#### Response {#Device.Run_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Run_Result'>Device_Run_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_Run_Response  {#Device_Run_Response data-text="Device_Run_Response"}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.hcitest/usb-hci.test.fidl;l=18)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_Run_Response.results">
            <td><code>results</code></td>
            <td>
                <code><a class='link' href='#TestResults'>TestResults</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestResults  {#TestResults data-text="TestResults"}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.hcitest/usb-hci.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestResults.received_bulk_packets">
            <td><code>received_bulk_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestResults.bulk_packet_size">
            <td><code>bulk_packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestResults.received_isoch_packets">
            <td><code>received_isoch_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestResults.isoch_packet_size">
            <td><code>isoch_packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestResults.got_correct_number_of_bytes_in_short_transfers">
            <td><code>got_correct_number_of_bytes_in_short_transfers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_Run_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Run_Result data-text="Device_Run_Result"}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.usb.hcitest/usb-hci.test.fidl;l=18)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Device_Run_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Run_Response'>Device_Run_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Run_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







