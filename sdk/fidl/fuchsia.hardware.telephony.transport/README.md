[TOC]

# fuchsia.hardware.telephony.transport


## **PROTOCOLS**

## Qmi {#Qmi}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#10)*


### SetChannel {#SetChannel}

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

### SetNetwork {#SetNetwork}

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

### SetSnoopChannel {#SetSnoopChannel}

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

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#12)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>transport</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Qmi_SetChannel_Response {#Qmi_SetChannel_Response}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#12)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#12)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetChannel_Result'>Qmi_SetChannel_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#16)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>connected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#19)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.telephony.snoop/'>fuchsia.telephony.snoop</a>/<a class='link' href='../fuchsia.telephony.snoop/#Publisher'>Publisher</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Qmi_SetSnoopChannel_Response {#Qmi_SetSnoopChannel_Response}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#19)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#19)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetSnoopChannel_Result'>Qmi_SetSnoopChannel_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Qmi_SetChannel_Result {#Qmi_SetChannel_Result}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#12)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetChannel_Response'>Qmi_SetChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Qmi_SetSnoopChannel_Result {#Qmi_SetSnoopChannel_Result}
*Defined in [fuchsia.hardware.telephony.transport/qmi.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-telephony-transport/qmi.fidl#19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Qmi_SetSnoopChannel_Response'>Qmi_SetSnoopChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>









