<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.telephony.ril



## **PROTOCOLS**

## NetworkConnection {#NetworkConnection}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=30)*



### Stop {#NetworkConnection.Stop}



#### Request {#NetworkConnection.Stop_Request}
&lt;EMPTY&gt;


#### Response {#NetworkConnection.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## RadioInterfaceLayer {#RadioInterfaceLayer}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=64)*

<p>The Standard Fuchsia RIL (FRIL)</p>


### GetDeviceIdentity {#RadioInterfaceLayer.GetDeviceIdentity}

<p>Retrieve the identity of the modem (currently <code>imei</code> only).</p>


#### Request {#RadioInterfaceLayer.GetDeviceIdentity_Request}
&lt;EMPTY&gt;


#### Response {#RadioInterfaceLayer.GetDeviceIdentity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetDeviceIdentity_Result'>RadioInterfaceLayer_GetDeviceIdentity_Result</a></code>
            </td>
        </tr></table>

### GetNetworkSettings {#RadioInterfaceLayer.GetNetworkSettings}

<p>Network settings known to the modem.</p>


#### Request {#RadioInterfaceLayer.GetNetworkSettings_Request}
&lt;EMPTY&gt;


#### Response {#RadioInterfaceLayer.GetNetworkSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetNetworkSettings_Result'>RadioInterfaceLayer_GetNetworkSettings_Result</a></code>
            </td>
        </tr></table>

### GetSignalStrength {#RadioInterfaceLayer.GetSignalStrength}

<p>Signal Strength (dBm) for LTE networks (total received wideband power).</p>


#### Request {#RadioInterfaceLayer.GetSignalStrength_Request}
&lt;EMPTY&gt;


#### Response {#RadioInterfaceLayer.GetSignalStrength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetSignalStrength_Result'>RadioInterfaceLayer_GetSignalStrength_Result</a></code>
            </td>
        </tr></table>

### RadioPowerStatus {#RadioInterfaceLayer.RadioPowerStatus}

<p>Power state of the radio. Currently on On or Off.</p>


#### Request {#RadioInterfaceLayer.RadioPowerStatus_Request}
&lt;EMPTY&gt;


#### Response {#RadioInterfaceLayer.RadioPowerStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RadioPowerStatus_Result'>RadioInterfaceLayer_RadioPowerStatus_Result</a></code>
            </td>
        </tr></table>

### RawCommand {#RadioInterfaceLayer.RawCommand}

<p>Raw string to send to modem for development.</p>


#### Request {#RadioInterfaceLayer.RawCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#RadioInterfaceLayer.RawCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RawCommand_Result'>RadioInterfaceLayer_RawCommand_Result</a></code>
            </td>
        </tr></table>

### StartNetwork {#RadioInterfaceLayer.StartNetwork}

<p>Activate a network connection.</p>


#### Request {#RadioInterfaceLayer.StartNetwork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>apn</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#RadioInterfaceLayer.StartNetwork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_StartNetwork_Result'>RadioInterfaceLayer_StartNetwork_Result</a></code>
            </td>
        </tr></table>

## Setup {#Setup}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=47)*

<p>The Standard Fuchsia RIL (FRIL)</p>


### ConnectTransport {#Setup.ConnectTransport}

<p>Hand a transport <code>channel</code> to the RIL service connecting it to the modem. Most
modems will require this to be the first method called, since they are dependent
on this. If a connection is already active, it will return false. If the channel
is set successfully, it will return true.</p>
<p>Called globaly per-modem, not per client connection.</p>
<p>Implementation Detail: current services speak QMI but others will most likely speak other
binary formats.</p>


#### Request {#Setup.ConnectTransport_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Setup.ConnectTransport_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Setup_ConnectTransport_Result'>Setup_ConnectTransport_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### NetworkSettings  {#NetworkSettings data-text="NetworkSettings"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=37)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetworkSettings.ip_v4_addr">
            <td><code>ip_v4_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_subnet">
            <td><code>ip_v4_subnet</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_gateway">
            <td><code>ip_v4_gateway</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_dns">
            <td><code>ip_v4_dns</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetDeviceIdentity_Response  {#RadioInterfaceLayer_GetDeviceIdentity_Response data-text="RadioInterfaceLayer_GetDeviceIdentity_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=66)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Response.imei">
            <td><code>imei</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetNetworkSettings_Response  {#RadioInterfaceLayer_GetNetworkSettings_Response data-text="RadioInterfaceLayer_GetNetworkSettings_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=83)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Response.settings">
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#NetworkSettings'>NetworkSettings</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetSignalStrength_Response  {#RadioInterfaceLayer_GetSignalStrength_Response data-text="RadioInterfaceLayer_GetSignalStrength_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=88)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetSignalStrength_Response.dbm">
            <td><code>dbm</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_RadioPowerStatus_Response  {#RadioInterfaceLayer_RadioPowerStatus_Response data-text="RadioInterfaceLayer_RadioPowerStatus_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=71)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#RadioPowerState'>RadioPowerState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_RawCommand_Response  {#RadioInterfaceLayer_RawCommand_Response data-text="RadioInterfaceLayer_RawCommand_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=95)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_RawCommand_Response.result">
            <td><code>result</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_StartNetwork_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RadioInterfaceLayer_StartNetwork_Response data-text="RadioInterfaceLayer_StartNetwork_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=78)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_StartNetwork_Response.conn">
            <td><code>conn</code></td>
            <td>
                <code><a class='link' href='#NetworkConnection'>NetworkConnection</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Setup_ConnectTransport_Response  {#Setup_ConnectTransport_Response data-text="Setup_ConnectTransport_Response"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=59)*




&lt;EMPTY&gt;



## **ENUMS**

### RadioPowerState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RadioPowerState}
Type: <code>uint8</code>

*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=9)*

<p>Power State of the radio</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RadioPowerState.OFF">
            <td><code>OFF</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="RadioPowerState.ON">
            <td><code>ON</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### RilError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RilError}
Type: <code>uint32</code>

*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=16)*

<p>Errors that the Radio Interface Layer presents to modem
management interfaces</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RilError.NO_RADIO">
            <td><code>NO_RADIO</code></td>
            <td><code>1</code></td>
            <td><p>The radio on this interface is unavailable.</p>

</td>
        </tr><tr id="RilError.NO_SIM">
            <td><code>NO_SIM</code></td>
            <td><code>2</code></td>
            <td><p>The request required a SIM card and none are unavailable.</p>

</td>
        </tr><tr id="RilError.UNSUPPORTED_NETWORK_TYPE">
            <td><code>UNSUPPORTED_NETWORK_TYPE</code></td>
            <td><code>3</code></td>
            <td><p>The baseband reported information for a type of cellular network
that is currently unsupported.</p>

</td>
        </tr><tr id="RilError.UNKNOWN_ERROR">
            <td><code>UNKNOWN_ERROR</code></td>
            <td><code>4</code></td>
            <td><p>An unknown error.</p>

</td>
        </tr><tr id="RilError.TRANSPORT_ERROR">
            <td><code>TRANSPORT_ERROR</code></td>
            <td><code>5</code></td>
            <td><p>An unknown transport error.</p>

</td>
        </tr></table>





## **UNIONS**

### RadioInterfaceLayer_GetDeviceIdentity_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RadioInterfaceLayer_GetDeviceIdentity_Result data-text="RadioInterfaceLayer_GetDeviceIdentity_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=66)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetDeviceIdentity_Response'>RadioInterfaceLayer_GetDeviceIdentity_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RadioInterfaceLayer_GetNetworkSettings_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RadioInterfaceLayer_GetNetworkSettings_Result data-text="RadioInterfaceLayer_GetNetworkSettings_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=83)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetNetworkSettings_Response'>RadioInterfaceLayer_GetNetworkSettings_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RadioInterfaceLayer_GetSignalStrength_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RadioInterfaceLayer_GetSignalStrength_Result data-text="RadioInterfaceLayer_GetSignalStrength_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=88)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetSignalStrength_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetSignalStrength_Response'>RadioInterfaceLayer_GetSignalStrength_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_GetSignalStrength_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RadioInterfaceLayer_RadioPowerStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RadioInterfaceLayer_RadioPowerStatus_Result data-text="RadioInterfaceLayer_RadioPowerStatus_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=71)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RadioPowerStatus_Response'>RadioInterfaceLayer_RadioPowerStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RadioInterfaceLayer_RawCommand_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RadioInterfaceLayer_RawCommand_Result data-text="RadioInterfaceLayer_RawCommand_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=95)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_RawCommand_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RawCommand_Response'>RadioInterfaceLayer_RawCommand_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_RawCommand_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RadioInterfaceLayer_StartNetwork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RadioInterfaceLayer_StartNetwork_Result data-text="RadioInterfaceLayer_StartNetwork_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=78)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_StartNetwork_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_StartNetwork_Response'>RadioInterfaceLayer_StartNetwork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RadioInterfaceLayer_StartNetwork_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Setup_ConnectTransport_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Setup_ConnectTransport_Result data-text="Setup_ConnectTransport_Result"}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=59)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Setup_ConnectTransport_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Setup_ConnectTransport_Response'>Setup_ConnectTransport_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Setup_ConnectTransport_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td>
</td>
        </tr></table>







