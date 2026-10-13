<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.lowpan.thread

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CapabilitiesConnector {#CapabilitiesConnector}
*Defined in [fuchsia.lowpan.thread/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/capabilities.fidl;l=36)*
<p>Protocol for connecting to <a class='link' href='#Capabilities'>Capabilities</a> on a LoWPAN device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>


### Connect {#CapabilitiesConnector.Connect}

<p>Connects to the <a class='link' href='#ThreadCapabilities'>ThreadCapabilities</a> protocol on the
named LoWPAN device.</p>
<p>The name of the interface can be learned by calling
<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Lookup.GetDevices'>Lookup.GetDevices</a>.</p>
<p>If there is an error in processing this request
the given channel is closed and an epitaph code used
to describe the reason for the failure:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGUMENT</code>: The given interface name
was not formatted correctly or otherwise invalid.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: No interface was found with the
given name.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The interface exists but
does not support this protocol.</li>
</ul>



#### Request {#CapabilitiesConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#ThreadCapabilities'>ThreadCapabilities</a></code>
            </td>
        </tr>
</table>


## Dataset {#Dataset}
*Defined in [fuchsia.lowpan.thread/dataset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/dataset.fidl;l=51)*
<p>Thread Operational Dataset Protocol.</p>
<p>This protocol can expose PII.</p>
<p>This protocol provides methods related to the management of the
Thread operational dataset in raw TLV form.</p>


### AttachAllNodesTo {#Dataset.AttachAllNodesTo}

<p>Requests that all nodes on the current network attach to the thread
network described by given dataset. Returns the number of milliseconds
until the change takes effect.</p>
<p>Functionally equivalent to <code>ot-br-posix</code>'s <a class='link' href='#AttachAllNodesTo'>AttachAllNodesTo</a><a href="https://github.com/openthread/ot-br-posix/blob/f68c07702bef50f1cc4a153a59b5a3a8331ff43b/src/dbus/server/introspect.xml#L60-L72">4</a>.</p>
<p>If this device is not currently provisioned, then calling this method
is equivalent to calling <a class='link' href='#SetActiveTlvs()'>SetActiveTlvs()</a>.</p>
<p>The transition of all nodes to the new network may take as long as
five minutes. The exact amount of time until the network is
transitioned is returned by this method.</p>
<p>This method returns once the transition has been scheduled successfully.
Any error that prevents the scheduling of this operation from
completing successfully (such as being provided with an incomplete
dataset) will result in the protocol being closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 8</span></div>



#### Request {#Dataset.AttachAllNodesTo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dataset</code></td>
            <td>
                <code><a class='link' href='#OperationalDatasetTlvs'>OperationalDatasetTlvs</a></code>
            </td>
        </tr>
</table>


#### Response {#Dataset.AttachAllNodesTo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>delay_ms</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>

### GetActiveTlvs {#Dataset.GetActiveTlvs}

<p>Fetches and returns the active Thread operational dataset in raw
TLV form. Functionally equivalent to <a class='link' href='#otDatasetGetActiveTlvs()'>otDatasetGetActiveTlvs()</a><a href="https://openthread.io/reference/group/api-operational-dataset#otdatasetgetactivetlvs">2</a>.</p>
<p>This method returns the active dataset, or nothing in the case that
there is no active operational dataset.</p>
<p>Any error that prevents the operation from completing successfully
will result in the protocol being closed.</p>



#### Request {#Dataset.GetActiveTlvs_Request}

&lt;EMPTY&gt;


#### Response {#Dataset.GetActiveTlvs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dataset</code></td>
            <td>
                <code><a class='link' href='#OperationalDatasetTlvs'>OperationalDatasetTlvs</a></code>
            </td>
        </tr>
</table>

### SetActiveTlvs {#Dataset.SetActiveTlvs}

<p>Sets the active Thread Operational Dataset in raw TLV form.
Functionally equivalent to <a class='link' href='#otDatasetSetActiveTlvs()'>otDatasetSetActiveTlvs()</a><a href="https://openthread.io/reference/group/api-operational-dataset#otdatasetsetactivetlvs">3</a>.</p>
<p>This method returns once the operation has completed successfully.</p>
<p>Any error that prevents the operation from completing successfully
will result in the protocol being closed.</p>



#### Request {#Dataset.SetActiveTlvs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dataset</code></td>
            <td>
                <code><a class='link' href='#OperationalDatasetTlvs'>OperationalDatasetTlvs</a></code>
            </td>
        </tr>
</table>


#### Response {#Dataset.SetActiveTlvs_Response}

&lt;EMPTY&gt;

## DatasetConnector {#DatasetConnector}
*Defined in [fuchsia.lowpan.thread/dataset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/dataset.fidl;l=22)*
<p>Protocol for connecting to <a class='link' href='#Dataset'>Dataset</a> on a LoWPAN device.</p>


### Connect {#DatasetConnector.Connect}

<p>Connects to the <a class='link' href='#Dataset'>Dataset</a> protocol on the
named LoWPAN device.</p>
<p>The name of the interface can be learned by calling
<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Lookup.GetDevices'>Lookup.GetDevices</a>.</p>
<p>If there is an error in processing this request
the given channel is closed and an epitaph code used
to describe the reason for the failure:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGUMENT</code>: The given interface name
was not formatted correctly or otherwise invalid.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: No interface was found with the
given name.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The interface exists but
does not support this protocol.</li>
</ul>



#### Request {#DatasetConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Dataset'>Dataset</a></code>
            </td>
        </tr>
</table>


## Epskc {#Epskc}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=61)*
<p>ePSKc configuration protocol</p>
<p>This allows callers to interact with the Thread stack's ePSKc functionality
to produce or invalidate ephemeral keys.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


### StartEphemeralKey {#Epskc.StartEphemeralKey}

<p>Starts the ephemeral key handler.</p>
<p>The ePSKc functionality must first be enabled via
fuchsia.lowpan.thread/FeatureConnector.</p>
<p>The lifetime is in units of milliseconds.</p>
<p>From OpenThread:</p>
<p>When successfully set, the ephemeral key can be used only once by an
external commissioner candidate to establish a secure session. After the
commissioner candidate disconnects, the use of the ephemeral key is
stopped.</p>
<p>The maximum ephemeral key lifetime is 10 minutes.</p>
<p>If a lifetime of 0 is provided, OpenThread will use its default lifetime
of 2 minutes.</p>
<p>If the lifetime expires, the use of the ephemeral key is stopped, and
any connected session using the key is immediately disconnected.</p>
<p>The Ephemeral Key Manager limits the number of failed DTLS connections
to 10 attempts. After the 10th failed attempt, the use of the ephemeral
key is automatically stopped (even if the lifetime has not yet expired).</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code>: The specified lifetime is greater than allowed.</li>
<li><code>ZX_ERR_BAD_STATE</code>: The ePSKc functionality has not been enabled.</li>
<li><code>ZX_ERR_INTERNAL</code>: There was a failure in generating the ephemeral key.`</li>
</ul>



#### Request {#Epskc.StartEphemeralKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>lifetime</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Epskc.StartEphemeralKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Epskc_StartEphemeralKey_Result'>Epskc_StartEphemeralKey_Result</a></code>
            </td>
        </tr>
</table>

### StopEphemeralKey {#Epskc.StopEphemeralKey}

<p>Stops the ephemeral key use.</p>
<p>Existing sessions are terminated if retain_active_session is false.
If retain_active_session is true and there is an ongoing session, the
ephemeral key is not stopped.</p>
<p>The ePSKc functionality must first be enabled via
fuchsia.lowpan.thread/FeatureConnector.</p>
<ul>
<li><code>ZX_ERR_BAD_STATE</code>: The ePSKc functionality has not been enabled or
<code>retain_active_session</code> is true and there is an active session.</li>
</ul>



#### Request {#Epskc.StopEphemeralKey_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>retain_active_session</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Epskc.StopEphemeralKey_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Epskc_StopEphemeralKey_Result'>Epskc_StopEphemeralKey_Result</a></code>
            </td>
        </tr>
</table>

### WatchEphemeralKeyState {#Epskc.WatchEphemeralKeyState}

<p>Observes changes to the operational state of the Ephemeral Key Manager.</p>
<p>The first call returns the current <a class='link' href='#EphemeralKeyState'>EphemeralKeyState</a> immediately.
Subsequent calls block until the state differs from the value last
returned on this channel. Intermediate states are not queued: if the
state changes several times between calls, only the latest state is
returned, and a change that reverts to the last-returned value may not
be observed at all.</p>
<p>When ePSKc is disabled via <code>fuchsia.lowpan.thread/FeatureConnector</code>,
the state is reported as <code>DISABLED</code>.</p>
<p>Having more than one concurrent call to this method on the same channel
is an error and will cause the channel to be closed with a
<code>ZX_ERR_BAD_STATE</code> epitaph.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



#### Request {#Epskc.WatchEphemeralKeyState_Request}

&lt;EMPTY&gt;


#### Response {#Epskc.WatchEphemeralKeyState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Epskc_WatchEphemeralKeyState_Result'>Epskc_WatchEphemeralKeyState_Result</a></code>
            </td>
        </tr>
</table>

## EpskcConnector {#EpskcConnector}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=17)*
<p>Protocol for connecting to <a class='link' href='#Epskc'>Epskc</a> on a LoWPAN device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>


### Connect {#EpskcConnector.Connect}

<p>Connects to the <a class='link' href='#Epskc'>Epskc</a> protocol on the
named LoWPAN device.</p>
<p>The name of the interface can be learned by calling
<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Lookup.GetDevices'>Lookup.GetDevices</a>.</p>
<p>If there is an error in processing this request
the given channel is closed and an epitaph code used
to describe the reason for the failure:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGUMENT</code>: The given interface name
was not formatted correctly or otherwise invalid.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: No interface was found with the
given name.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The interface exists but
does not support this protocol.</li>
</ul>



#### Request {#EpskcConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Epskc'>Epskc</a></code>
            </td>
        </tr>
</table>


## Feature {#Feature}
*Defined in [fuchsia.lowpan.thread/feature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/feature.fidl;l=93)*
<p>Protocol for fetching and updating the OpenThread feature configuration
for a specific LoWPAN interface.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


### GetFeatureConfig {#Feature.GetFeatureConfig}

<p>Returns the current OpenThread feature configuration for this
interface.</p>
<p>A unset field in the returned value means that feature is not
supported.</p>



#### Request {#Feature.GetFeatureConfig_Request}

&lt;EMPTY&gt;


#### Response {#Feature.GetFeatureConfig_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#FeatureConfig'>FeatureConfig</a></code>
            </td>
        </tr>
</table>

### UpdateFeatureConfig {#Feature.UpdateFeatureConfig}

<p>Updates the current OpenThread feature configuration for this
interface.</p>
<p>Any unset field in <code>config</code> will leave that field unchanged.</p>



#### Request {#Feature.UpdateFeatureConfig_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#FeatureConfig'>FeatureConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#Feature.UpdateFeatureConfig_Response}

&lt;EMPTY&gt;

## FeatureConnector {#FeatureConnector}
*Defined in [fuchsia.lowpan.thread/feature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/feature.fidl;l=67)*
<p>Protocol for connecting to <a class='link' href='#Feature'>Feature</a> on a LoWPAN device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


### Connect {#FeatureConnector.Connect}

<p>Connects to the <a class='link' href='#Feature'>Feature</a> protocol on the
named LoWPAN device.</p>
<p>The name of the interface can be learned by calling
<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Lookup.GetDevices'>Lookup.GetDevices</a>.</p>
<p>If there is an error in processing this request
the given channel is closed and an epitaph code used
to describe the reason for the failure:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGUMENT</code>: The given interface name
was not formatted correctly or otherwise invalid.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: No interface was found with the
given name.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The interface exists but
does not support this protocol.</li>
</ul>



#### Request {#FeatureConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Feature'>Feature</a></code>
            </td>
        </tr>
</table>


## Meshcop {#Meshcop}
*Defined in [fuchsia.lowpan.thread/meshcop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/meshcop.fidl;l=34)*
<p>Methods associated with the Mesh Commissioning Protocol (Meshcop).</p>


### UpdateTxtEntries {#Meshcop.UpdateTxtEntries}

<p>Updates the TXT record information associated with the Meshcop border
agent DNS-SD entry. This allows additional information about the
device to be discoverable on the local network when acting as a
border agent.</p>
<p>Functionally equivalent to <code>ot-br-posix</code>'s
<a class='link' href='#UpdateVendorMeshCopTxtEntries'>UpdateVendorMeshCopTxtEntries</a><a href="https://github.com/openthread/ot-br-posix/blob/0b5c6e1ecb8152ef6cea57c09b8a37a020fc4d6f/src/dbus/server/introspect.xml#L196-L210">1</a>.</p>
<p>Typically, the following keys are updated:</p>
<ul>
<li><code>vn</code>: Vendor Name</li>
<li><code>mn</code>: Model Name</li>
<li><code>vo</code>: Vendor OUI</li>
<li><code>vd</code>/<code>vcd</code>: Vendor-specific Data</li>
</ul>
<p>See table 8-4 in section 8.4.1.1.2 of the Thread 1.2 specification for
a detailed explanation of all the keys and their values.</p>
<p>Any error that prevents the operation from completing successfully
(such as being provided with invalid keys) will result in the
protocol being closed.</p>



#### Request {#Meshcop.UpdateTxtEntries_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>txt_entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TxtEntries'>TxtEntries</a>&gt;:32</code>
            </td>
        </tr>
</table>


#### Response {#Meshcop.UpdateTxtEntries_Response}

&lt;EMPTY&gt;

## MeshcopConnector {#MeshcopConnector}
*Defined in [fuchsia.lowpan.thread/meshcop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/meshcop.fidl;l=10)*
<p>Protocol for connecting to <a class='link' href='#Meshcop'>Meshcop</a> on a LoWPAN device.</p>


### Connect {#MeshcopConnector.Connect}

<p>Connects to the <a class='link' href='#Meshcop'>Meshcop</a> protocol on the
named LoWPAN interface.</p>
<p>The name of the interface can be learned by calling
<a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#Lookup.GetDevices'>Lookup.GetDevices</a>.</p>
<p>If there is an error in processing this request
the given channel is closed and an epitaph code used
to describe the reason for the failure:</p>
<ul>
<li><code>ZX_ERR_INVALID_ARGUMENT</code>: The given interface name
was not formatted correctly or otherwise invalid.</li>
<li><code>ZX_ERR_NOT_FOUND</code>: No interface was found with the
given name.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The interface exists but
does not support this protocol.</li>
</ul>



#### Request {#MeshcopConnector.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.lowpan/'>fuchsia.lowpan</a>/<a class='link' href='../fuchsia.lowpan/#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Meshcop'>Meshcop</a></code>
            </td>
        </tr>
</table>


## ThreadCapabilities {#ThreadCapabilities}
*Defined in [fuchsia.lowpan.thread/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/capabilities.fidl;l=61)*
<p>Protocol for retrieving supported capabilities of the thread stack.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>


### GetCapabilities {#ThreadCapabilities.GetCapabilities}

<p>Returns the current capabilities of Openthread for this interface.</p>
<p>capabilities is not expected to change for the lifetime of the
interface.</p>



#### Request {#ThreadCapabilities.GetCapabilities_Request}

&lt;EMPTY&gt;


#### Response {#ThreadCapabilities.GetCapabilities_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>capabilities</code></td>
            <td>
                <code><a class='link' href='#Capabilities'>Capabilities</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Epskc_StartEphemeralKey_Response  {#Epskc_StartEphemeralKey_Response data-text="Epskc_StartEphemeralKey_Response"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=93)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Epskc_StartEphemeralKey_Response.key">
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Epskc_StopEphemeralKey_Response  {#Epskc_StopEphemeralKey_Response data-text="Epskc_StopEphemeralKey_Response"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=110)*

&lt;EMPTY&gt;

### Epskc_WatchEphemeralKeyState_Response  {#Epskc_WatchEphemeralKeyState_Response data-text="Epskc_WatchEphemeralKeyState_Response"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=128)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Epskc_WatchEphemeralKeyState_Response.state">
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#EphemeralKeyState'>EphemeralKeyState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TxtEntries  {#TxtEntries data-text="TxtEntries"}
*Defined in [fuchsia.lowpan.thread/meshcop.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/meshcop.fidl;l=59)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TxtEntries.key">
            <td><code>key</code></td>
            <td>
                <code>string:254</code>
            </td>
            <td><p>The key string for this TXT entry.</p>
<p>Must not contain the character <code>=</code>.
Maximum theoretical length is 254 bytes.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TxtEntries.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;:253</code>
            </td>
            <td><p>The binary value associated with this key.</p>
<p>Maximum theoretical length is 253 bytes, which is two bytes less
than the TXT record maximum length to account for a single-byte
key and key/value separator byte.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### DetailedLoggingLevel [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DetailedLoggingLevel data-text="DetailedLoggingLevel"}
Type: <code>uint32</code>

*Defined in [fuchsia.lowpan.thread/feature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/feature.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_UNSPECIFIED">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_UNSPECIFIED" class="add-link hide-from-toc">LOWPAN_LOG_UNSPECIFIED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_EMERG">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_EMERG" class="add-link hide-from-toc">LOWPAN_LOG_EMERG</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_ALERT">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_ALERT" class="add-link hide-from-toc">LOWPAN_LOG_ALERT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_CRIT">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_CRIT" class="add-link hide-from-toc">LOWPAN_LOG_CRIT</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_ERR">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_ERR" class="add-link hide-from-toc">LOWPAN_LOG_ERR</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_WARNING">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_WARNING" class="add-link hide-from-toc">LOWPAN_LOG_WARNING</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_NOTICE">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_NOTICE" class="add-link hide-from-toc">LOWPAN_LOG_NOTICE</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_INFO">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_INFO" class="add-link hide-from-toc">LOWPAN_LOG_INFO</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="DetailedLoggingLevel.LOWPAN_LOG_DEBUG">
<td><h3 id="DetailedLoggingLevel.LOWPAN_LOG_DEBUG" class="add-link hide-from-toc">LOWPAN_LOG_DEBUG</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
</table>

### EphemeralKeyState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EphemeralKeyState data-text="EphemeralKeyState"}
Type: <code>uint32</code>

*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=43)*
<p>Operational state of the Ephemeral Key Manager.
See https://openthread.io/reference/group/api-border-agent for more details.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EphemeralKeyState.DISABLED">
<td><h3 id="EphemeralKeyState.DISABLED" class="add-link hide-from-toc">DISABLED</h3></td>
            <td><code>1</code></td>
            <td><p>Ephemeral Key Manager is disabled.</p>
</td>
        </tr>
        <tr id="EphemeralKeyState.STOPPED">
<td><h3 id="EphemeralKeyState.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>2</code></td>
            <td><p>Enabled, but no ephemeral key is in use (not set or started).</p>
</td>
        </tr>
        <tr id="EphemeralKeyState.STARTED">
<td><h3 id="EphemeralKeyState.STARTED" class="add-link hide-from-toc">STARTED</h3></td>
            <td><code>3</code></td>
            <td><p>Ephemeral key is set. Listening to accept secure connections.</p>
</td>
        </tr>
        <tr id="EphemeralKeyState.CONNECTED">
<td><h3 id="EphemeralKeyState.CONNECTED" class="add-link hide-from-toc">CONNECTED</h3></td>
            <td><code>4</code></td>
            <td><p>Session is established with an external commissioner candidate.</p>
</td>
        </tr>
        <tr id="EphemeralKeyState.ACCEPTED">
<td><h3 id="EphemeralKeyState.ACCEPTED" class="add-link hide-from-toc">ACCEPTED</h3></td>
            <td><code>5</code></td>
            <td><p>Session is established and candidate is accepted as full commissioner.</p>
</td>
        </tr>
</table>


## **TABLES**

### Capabilities  {#Capabilities data-text="Capabilities"}


*Defined in [fuchsia.lowpan.thread/capabilities.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/capabilities.fidl;l=17)*
<p>Openthread capabilities.</p>
<p>Capabilities refers to features supported by openthread. For
instance, nat64 refers to, if openthread has the required
software support for nat64, which is determined by macros defined in openthread.
It doesn't refer to if the feature is enabled or disabled.
The table describes the capabilities of openthread that are supported/not-supported.
For every new feature that's added, the table below should be updated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Capabilities.nat64">
<td><h3 id="Capabilities.nat64" class="add-link hide-from-toc">1</h3></td>
            <td><code>nat64</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The fields cannot be absent. They are set to true or false.
Describes if nat64 is supported.
If nat64 is true, Openthread supports nat64, false otherwise.</p>
</td>
        </tr>
        <tr id="Capabilities.dhcpv6_pd">
<td><h3 id="Capabilities.dhcpv6_pd" class="add-link hide-from-toc">2</h3></td>
            <td><code>dhcpv6_pd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Describes if dhcpv6 prefix delegation is supported.
If dhcpv6_pd is true, Openthread supports dhcpv6pd, false otherwise.</p>
</td>
        </tr>
        <tr id="Capabilities.epskc">
<td><h3 id="Capabilities.epskc" class="add-link hide-from-toc">3</h3></td>
            <td><code>epskc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Describes if epskc is supported.
If epskc is true, Openthread supports epskc, false otherwise.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>

### FeatureConfig  {#FeatureConfig data-text="FeatureConfig"}


*Defined in [fuchsia.lowpan.thread/feature.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/feature.fidl;l=26)*
<p>OpenThread feature configuration.</p>
<p>This table describes what OpenThread features are enabled or disabled
for a given interface. See the <a class='link' href='#Feature'>Feature</a> protocol for more information.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FeatureConfig.trel_enabled">
<td><h3 id="FeatureConfig.trel_enabled" class="add-link hide-from-toc">1</h3></td>
            <td><code>trel_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if TREL is enabled or disabled.</p>
</td>
        </tr>
        <tr id="FeatureConfig.nat64_enabled">
<td><h3 id="FeatureConfig.nat64_enabled" class="add-link hide-from-toc">2</h3></td>
            <td><code>nat64_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if NAT64 is enabled or disabled.</p>
</td>
        </tr>
        <tr id="FeatureConfig.srp_replication_enabled">
<td><h3 id="FeatureConfig.srp_replication_enabled" class="add-link hide-from-toc">3</h3></td>
            <td><code>srp_replication_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if SRP replication is enabled or disabled.</p>
</td>
        </tr>
        <tr id="FeatureConfig.detailed_logging_enabled">
<td><h3 id="FeatureConfig.detailed_logging_enabled" class="add-link hide-from-toc">4</h3></td>
            <td><code>detailed_logging_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if detailed logging is enabled. If set to
false, default logging level set in config file should
be used in lowpan-ot-driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="FeatureConfig.detailed_logging_level">
<td><h3 id="FeatureConfig.detailed_logging_level" class="add-link hide-from-toc">5</h3></td>
            <td><code>detailed_logging_level</code></td>
            <td>
                <code><a class='link' href='#DetailedLoggingLevel'>DetailedLoggingLevel</a></code>
            </td>
            <td><p>Set target log level. The value will be used only if
<code>detailed_logging_enabled</code> is set to true.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="FeatureConfig.dhcpv6_pd_enabled">
<td><h3 id="FeatureConfig.dhcpv6_pd_enabled" class="add-link hide-from-toc">6</h3></td>
            <td><code>dhcpv6_pd_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if DHCPv6-PD is enabled or disabled.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="FeatureConfig.dns_upstream_query_enabled">
<td><h3 id="FeatureConfig.dns_upstream_query_enabled" class="add-link hide-from-toc">7</h3></td>
            <td><code>dns_upstream_query_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if DNS upstream query is enabled or disabled.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FeatureConfig.link_metrics_manager_enabled">
<td><h3 id="FeatureConfig.link_metrics_manager_enabled" class="add-link hide-from-toc">8</h3></td>
            <td><code>link_metrics_manager_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if Link Metrics Manager is enabled or disabled.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
        <tr id="FeatureConfig.epskc_enabled">
<td><h3 id="FeatureConfig.epskc_enabled" class="add-link hide-from-toc">9</h3></td>
            <td><code>epskc_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if ePSKc is enabled or disabled.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### Epskc_StartEphemeralKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Epskc_StartEphemeralKey_Result data-text="Epskc_StartEphemeralKey_Result"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=93)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Epskc_StartEphemeralKey_Result.response">
<td><h3 id="Epskc_StartEphemeralKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Epskc_StartEphemeralKey_Response'>Epskc_StartEphemeralKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Epskc_StartEphemeralKey_Result.err">
<td><h3 id="Epskc_StartEphemeralKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Epskc_StartEphemeralKey_Result.framework_err">
<td><h3 id="Epskc_StartEphemeralKey_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Epskc_StopEphemeralKey_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Epskc_StopEphemeralKey_Result data-text="Epskc_StopEphemeralKey_Result"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=110)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Epskc_StopEphemeralKey_Result.response">
<td><h3 id="Epskc_StopEphemeralKey_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Epskc_StopEphemeralKey_Response'>Epskc_StopEphemeralKey_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Epskc_StopEphemeralKey_Result.err">
<td><h3 id="Epskc_StopEphemeralKey_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Epskc_StopEphemeralKey_Result.framework_err">
<td><h3 id="Epskc_StopEphemeralKey_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Epskc_WatchEphemeralKeyState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Epskc_WatchEphemeralKeyState_Result data-text="Epskc_WatchEphemeralKeyState_Result"}
*Defined in [fuchsia.lowpan.thread/epskc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=128)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Epskc_WatchEphemeralKeyState_Result.response">
<td><h3 id="Epskc_WatchEphemeralKeyState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Epskc_WatchEphemeralKeyState_Response'>Epskc_WatchEphemeralKeyState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Epskc_WatchEphemeralKeyState_Result.framework_err">
<td><h3 id="Epskc_WatchEphemeralKeyState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DATASET_TLV_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/dataset.fidl;l=9">MAX_DATASET_TLV_LEN</a></td>
                <td>
                    <code>254</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="OT_BORDER_AGENT_MAX_EPHEMERAL_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/epskc.fidl;l=12">OT_BORDER_AGENT_MAX_EPHEMERAL_KEY_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the ephemeral key used by OpenThread Border Agent.
See https://openthread.io/reference/group/api-border-agent for more details.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OperationalDatasetTlvs">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/dataset.fidl;l=18">OperationalDatasetTlvs</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_DATASET_TLV_LEN'>MAX_DATASET_TLV_LEN</a></code>]</td>
            <td><p>Datatype for containing a Thread dataset in raw TLV form.
Functionally equivalent to type <a class='link' href='#otOperationalDatasetTlvs'>otOperationalDatasetTlvs</a><a href="https://openthread.io/reference/struct/ot-operational-dataset-tlvs#structot_operational_dataset_tlvs">1</a>.</p>
<p>The details of the Thread TLV format are documented in the
<a href="https://www.threadgroup.org/ThreadSpec">Thread Specification</a>.</p>
</td>
        </tr>
</table>
