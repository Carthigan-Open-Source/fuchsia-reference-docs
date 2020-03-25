[TOC]

# fuchsia.hardware.usb.hcitest


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-usb-hcitest/usb-hci.test.fidl#17)*


### Run {#Run}

<p>Runs the tests</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Run_Result'>Device_Run_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_Run_Response {#Device_Run_Response}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-usb-hcitest/usb-hci.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>results</code></td>
            <td>
                <code><a class='link' href='#TestResults'>TestResults</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestResults {#TestResults}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-usb-hcitest/usb-hci.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>received_bulk_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bulk_packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>received_isoch_packets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>isoch_packet_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>got_correct_number_of_bytes_in_short_transfers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_Run_Result {#Device_Run_Result}
*Defined in [fuchsia.hardware.usb.hcitest/usb-hci.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-usb-hcitest/usb-hci.test.fidl#19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Run_Response'>Device_Run_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







