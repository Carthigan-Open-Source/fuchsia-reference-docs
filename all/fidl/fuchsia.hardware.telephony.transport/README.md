[TOC]

# fuchsia.hardware.telephony.transport


## **PROTOCOLS**

## Qmi {#Qmi}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.telephony.transport/qmi.fidl;l=10)*


### SetChannel {#fuchsia.hardware.telephony.transport/Qmi.SetChannel}

<p>Give a channel handle that transports bi-directional QMI messages</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transport</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetChannel_Result'>Qmi_SetChannel_Result</a></code>
            </td>
        </tr></table>

### SetNetwork {#fuchsia.hardware.telephony.transport/Qmi.SetNetwork}

<p>Configure the network used by the transport
Currently only sets network up/down</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetSnoopChannel {#fuchsia.hardware.telephony.transport/Qmi.SetSnoopChannel}

<p>Pass an interface for QMI message snooping</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.telephony.snoop/'>fuchsia.telephony.snoop</a>/<a class='link' href='../fuchsia.telephony.snoop/#Publisher'>Publisher</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetSnoopChannel_Result'>Qmi_SetSnoopChannel_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Qmi_SetChannel_Response {#Qmi_SetChannel_Response}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.telephony.transport/qmi.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Qmi_SetSnoopChannel_Response {#Qmi_SetSnoopChannel_Response}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.telephony.transport/qmi.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Qmi_SetChannel_Result {#Qmi_SetChannel_Result}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.telephony.transport/qmi.fidl;l=12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Qmi_SetChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetChannel_Response'>Qmi_SetChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Qmi_SetChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Qmi_SetSnoopChannel_Result {#Qmi_SetSnoopChannel_Result}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.telephony.transport/qmi.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Qmi_SetSnoopChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetSnoopChannel_Response'>Qmi_SetSnoopChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Qmi_SetSnoopChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







