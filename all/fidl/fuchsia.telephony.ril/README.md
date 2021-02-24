[TOC]

# fuchsia.telephony.ril


## **PROTOCOLS**

## NetworkConnection {#NetworkConnection}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=31)*


### Stop {#fuchsia.telephony.ril/NetworkConnection.Stop}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## RadioInterfaceLayer {#RadioInterfaceLayer}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=61)*

<p>The Standard Fuchsia RIL (FRIL)</p>

### GetDeviceIdentity {#fuchsia.telephony.ril/RadioInterfaceLayer.GetDeviceIdentity}

<p>Retrieve the identity of the modem (currently <code>imei</code> only).</p>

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
                <code><a class='link' href='#RadioInterfaceLayer_GetDeviceIdentity_Result'>RadioInterfaceLayer_GetDeviceIdentity_Result</a></code>
            </td>
        </tr></table>

### GetNetworkSettings {#fuchsia.telephony.ril/RadioInterfaceLayer.GetNetworkSettings}

<p>Network settings known to the modem.</p>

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
                <code><a class='link' href='#RadioInterfaceLayer_GetNetworkSettings_Result'>RadioInterfaceLayer_GetNetworkSettings_Result</a></code>
            </td>
        </tr></table>

### GetSignalStrength {#fuchsia.telephony.ril/RadioInterfaceLayer.GetSignalStrength}

<p>Signal Strength (dBm) for LTE networks (total received wideband power).</p>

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
                <code><a class='link' href='#RadioInterfaceLayer_GetSignalStrength_Result'>RadioInterfaceLayer_GetSignalStrength_Result</a></code>
            </td>
        </tr></table>

### RadioPowerStatus {#fuchsia.telephony.ril/RadioInterfaceLayer.RadioPowerStatus}

<p>Power state of the radio. Currently on On or Off.</p>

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
                <code><a class='link' href='#RadioInterfaceLayer_RadioPowerStatus_Result'>RadioInterfaceLayer_RadioPowerStatus_Result</a></code>
            </td>
        </tr></table>

### RawCommand {#fuchsia.telephony.ril/RadioInterfaceLayer.RawCommand}

<p>Raw string to send to modem for development.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RawCommand_Result'>RadioInterfaceLayer_RawCommand_Result</a></code>
            </td>
        </tr></table>

### StartNetwork {#fuchsia.telephony.ril/RadioInterfaceLayer.StartNetwork}

<p>Activate a network connection.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>apn</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_StartNetwork_Result'>RadioInterfaceLayer_StartNetwork_Result</a></code>
            </td>
        </tr></table>

## Setup {#Setup}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=46)*

<p>The Standard Fuchsia RIL (FRIL)</p>

### ConnectTransport {#fuchsia.telephony.ril/Setup.ConnectTransport}

<p>Hand a transport <code>channel</code> to the RIL service connecting it to the modem. Most
modems will require this to be the first method called, since they are dependent
on this. If a connection is already active, it will return false. If the channel
is set successfully, it will return true.</p>
<p>Called globaly per-modem, not per client connection.</p>
<p>Implementation Detail: current services speak QMI but others will most likely speak other
binary formats.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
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
                <code><a class='link' href='#Setup_ConnectTransport_Result'>Setup_ConnectTransport_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### NetworkSettings {#NetworkSettings}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NetworkSettings.ip_v4_addr">
            <td><code>ip_v4_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_subnet">
            <td><code>ip_v4_subnet</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_gateway">
            <td><code>ip_v4_gateway</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.ip_v4_dns">
            <td><code>ip_v4_dns</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NetworkSettings.mtu">
            <td><code>mtu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetDeviceIdentity_Response {#RadioInterfaceLayer_GetDeviceIdentity_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Response.imei">
            <td><code>imei</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetNetworkSettings_Response {#RadioInterfaceLayer_GetNetworkSettings_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Response.settings">
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#NetworkSettings'>NetworkSettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_GetSignalStrength_Response {#RadioInterfaceLayer_GetSignalStrength_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_GetSignalStrength_Response.dbm">
            <td><code>dbm</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_RadioPowerStatus_Response {#RadioInterfaceLayer_RadioPowerStatus_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#RadioPowerState'>RadioPowerState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_RawCommand_Response {#RadioInterfaceLayer_RawCommand_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_RawCommand_Response.result">
            <td><code>result</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RadioInterfaceLayer_StartNetwork_Response {#RadioInterfaceLayer_StartNetwork_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RadioInterfaceLayer_StartNetwork_Response.conn">
            <td><code>conn</code></td>
            <td>
                <code><a class='link' href='#NetworkConnection'>NetworkConnection</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Setup_ConnectTransport_Response {#Setup_ConnectTransport_Response}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### RadioPowerState {#RadioPowerState}
Type: <code>uint8</code>

*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=10)*

<p>Power State of the radio</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RadioPowerState.OFF">
            <td><code>OFF</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="RadioPowerState.ON">
            <td><code>ON</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### RilError {#RilError}
Type: <code>uint32</code>

*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=17)*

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

### RadioInterfaceLayer_GetDeviceIdentity_Result {#RadioInterfaceLayer_GetDeviceIdentity_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=63)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetDeviceIdentity_Response'>RadioInterfaceLayer_GetDeviceIdentity_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_GetDeviceIdentity_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### RadioInterfaceLayer_GetNetworkSettings_Result {#RadioInterfaceLayer_GetNetworkSettings_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=72)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetNetworkSettings_Response'>RadioInterfaceLayer_GetNetworkSettings_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_GetNetworkSettings_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### RadioInterfaceLayer_GetSignalStrength_Result {#RadioInterfaceLayer_GetSignalStrength_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=75)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_GetSignalStrength_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_GetSignalStrength_Response'>RadioInterfaceLayer_GetSignalStrength_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_GetSignalStrength_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### RadioInterfaceLayer_RadioPowerStatus_Result {#RadioInterfaceLayer_RadioPowerStatus_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=66)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RadioPowerStatus_Response'>RadioInterfaceLayer_RadioPowerStatus_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_RadioPowerStatus_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### RadioInterfaceLayer_RawCommand_Result {#RadioInterfaceLayer_RawCommand_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=78)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_RawCommand_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_RawCommand_Response'>RadioInterfaceLayer_RawCommand_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_RawCommand_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### RadioInterfaceLayer_StartNetwork_Result {#RadioInterfaceLayer_StartNetwork_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=69)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RadioInterfaceLayer_StartNetwork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RadioInterfaceLayer_StartNetwork_Response'>RadioInterfaceLayer_StartNetwork_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RadioInterfaceLayer_StartNetwork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>

### Setup_ConnectTransport_Result {#Setup_ConnectTransport_Result}
*Defined in [fuchsia.telephony.ril/ril.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.telephony.ril/ril.fidl;l=56)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Setup_ConnectTransport_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Setup_ConnectTransport_Response'>Setup_ConnectTransport_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Setup_ConnectTransport_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RilError'>RilError</a></code>
            </td>
            <td></td>
        </tr></table>







