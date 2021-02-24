[TOC]

# fuchsia.telephony.snoop


## **PROTOCOLS**

## Publisher {#Publisher}
*Defined in [fuchsia.telephony.snoop/tel-snoop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.snoop/tel-snoop.fidl;l=27)*

<p>Protocol for forwarding messages to Snooper.</p>

### SendMessage {#fuchsia.telephony.snoop/Publisher.SendMessage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>msg</code></td>
            <td>
                <code><a class='link' href='#Message'>Message</a></code>
            </td>
        </tr></table>



## Snooper {#Snooper}
*Defined in [fuchsia.telephony.snoop/tel-snoop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.snoop/tel-snoop.fidl;l=33)*

<p>Protocol for forwarding Message from Snooper.</p>

### GetDeviceNum {#fuchsia.telephony.snoop/Snooper.GetDeviceNum}

<p>Get number of devices that connect to Snooper.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnMessage {#fuchsia.telephony.snoop/Snooper.OnMessage}

<p>Snoop message which receives by Snooper client.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>msg</code></td>
            <td>
                <code><a class='link' href='#Message'>Message</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### QmiMessage {#QmiMessage}
*Defined in [fuchsia.telephony.snoop/tel-snoop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.snoop/tel-snoop.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QmiMessage.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="QmiMessage.direction">
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#Direction'>Direction</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="QmiMessage.is_partial_copy">
            <td><code>is_partial_copy</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="QmiMessage.opaque_bytes">
            <td><code>opaque_bytes</code></td>
            <td>
                <code>uint8[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Direction {#Direction}
Type: <code>uint32</code>

*Defined in [fuchsia.telephony.snoop/tel-snoop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.snoop/tel-snoop.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Direction.FROM_MODEM">
            <td><code>FROM_MODEM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Direction.TO_MODEM">
            <td><code>TO_MODEM</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Message {#Message}
*Defined in [fuchsia.telephony.snoop/tel-snoop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.snoop/tel-snoop.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Message.qmi_message">
            <td><code>qmi_message</code></td>
            <td>
                <code><a class='link' href='#QmiMessage'>QmiMessage</a></code>
            </td>
            <td></td>
        </tr></table>







