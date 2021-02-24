[TOC]

# fuchsia.wlan.ap.policy


## **PROTOCOLS**

## ApPolicy {#ApPolicy}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=11)*


### OpenControlChannels {#fuchsia.wlan.ap.policy/ApPolicy.OpenControlChannels}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requests</code></td>
            <td>
                <code><a class='link' href='#Requests'>Requests</a></code>
            </td>
        </tr><tr>
            <td><code>updates</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StateUpdates'>StateUpdates</a>&gt;</code>
            </td>
        </tr></table>



## Requests {#Requests}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=16)*


### StartAccessPoint {#fuchsia.wlan.ap.policy/Requests.StartAccessPoint}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#AccessPointParams'>AccessPointParams</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request_status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### StopAccessPoint {#fuchsia.wlan.ap.policy/Requests.StopAccessPoint}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request_status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## StateUpdates {#StateUpdates}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=22)*


### OnAccessPointClientUpdate {#fuchsia.wlan.ap.policy/StateUpdates.OnAccessPointClientUpdate}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ap_band</code></td>
            <td>
                <code><a class='link' href='#ApBand'>ApBand</a></code>
            </td>
        </tr><tr>
            <td><code>frequency</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>clients</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ApClient'>ApClient</a>&gt;</code>
            </td>
        </tr></table>

### OnAccessPointStatusChange {#fuchsia.wlan.ap.policy/StateUpdates.OnAccessPointStatusChange}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ap_state</code></td>
            <td>
                <code><a class='link' href='#ApState'>ApState</a></code>
            </td>
        </tr><tr>
            <td><code>previous_ap_state</code></td>
            <td>
                <code><a class='link' href='#ApState'>ApState</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AccessPointParams {#AccessPointParams}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=33)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccessPointParams.ssid">
            <td><code>ssid</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AccessPointParams.passphrase">
            <td><code>passphrase</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="AccessPointParams.band">
            <td><code>band</code></td>
            <td>
                <code><a class='link' href='#ApBand'>ApBand</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ApClient {#ApClient}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=60)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ApClient.mac">
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Status {#Status}
*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Status.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#RequestStatus'>RequestStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Status.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ApBand {#ApBand}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ApBand.BAND_ANY">
            <td><code>BAND_ANY</code></td>
            <td><code>0</code></td>
            <td><p>allows the band to switch depending on device
operating mode and environment</p>
</td>
        </tr><tr id="ApBand.BAND_2_4GHZ">
            <td><code>BAND_2_4GHZ</code></td>
            <td><code>1</code></td>
            <td><p>restricted to 2.4ghz bands only</p>
</td>
        </tr><tr id="ApBand.BAND_5GHZ">
            <td><code>BAND_5GHZ</code></td>
            <td><code>2</code></td>
            <td><p>restricted to 5ghz bands only</p>
</td>
        </tr></table>

### ApState {#ApState}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ap.policy/wlan_ap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.ap/wlan_ap.fidl;l=51)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ApState.STARTING">
            <td><code>STARTING</code></td>
            <td><code>0</code></td>
            <td><p>confirmation that the softap interface will attempt to be
created (this can take seconds on some devices)</p>
</td>
        </tr><tr id="ApState.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="ApState.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











