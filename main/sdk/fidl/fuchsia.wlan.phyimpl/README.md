<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.phyimpl

<p>Acronyms <br />
Iface:  Interface <br />
Phy:    Physical <br />
Mac:    Medium Access Control <br />
Sta:    Station <br />
Addr:   Address</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


## **PROTOCOLS**

## WlanPhyImpl {#WlanPhyImpl}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=100)*


### ClearCountry {#WlanPhyImpl.ClearCountry}

<p>Set device to a world-safe country, i.e. a mode that conforms to all
regulatory constraints globally. <br />
Generally expected to succeed if the device is in a functional state.</p>



#### Request {#WlanPhyImpl.ClearCountry_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.ClearCountry_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_ClearCountry_Result'>WlanPhyImpl_ClearCountry_Result</a></code>
            </td>
        </tr>
</table>

### CreateIface {#WlanPhyImpl.CreateIface}

<p>Create a new interface with the specified role, returning the interface id. <br />
Some common error codes are: <br />
ZX_ERR_NO_RESOURCES: maximum number of interfaces have already been created. <br />
ZX_ERR_NOT_SUPPORTED: device does not support the specified role.</p>



#### Request {#WlanPhyImpl.CreateIface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplCreateIfaceRequest'>WlanPhyImplCreateIfaceRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.CreateIface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_CreateIface_Result'>WlanPhyImpl_CreateIface_Result</a></code>
            </td>
        </tr>
</table>

### DestroyIface {#WlanPhyImpl.DestroyIface}

<p>Destroy the interface with the matching id. <br />
Some common error codes are: <br />
ZX_ERR_NOT_FOUND: Specified iface does not exist or has already been removed. <br />
ZX_ERR_SHOULD_WAIT: Device is busy and cannot be removed, try again later.</p>



#### Request {#WlanPhyImpl.DestroyIface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplDestroyIfaceRequest'>WlanPhyImplDestroyIfaceRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.DestroyIface_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_DestroyIface_Result'>WlanPhyImpl_DestroyIface_Result</a></code>
            </td>
        </tr>
</table>

### GetCountry {#WlanPhyImpl.GetCountry}

<p>Read currently configured country. Implementations are advised to read the
country directly from the firmware, where possible. <br />
Generally expected to succeed if the device is in a functional state.</p>



#### Request {#WlanPhyImpl.GetCountry_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.GetCountry_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetCountry_Result'>WlanPhyImpl_GetCountry_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerSaveMode {#WlanPhyImpl.GetPowerSaveMode}

<p>Get current Power Save mode from device. In most implementation this
likely to be retrieved from Firmware.</p>



#### Request {#WlanPhyImpl.GetPowerSaveMode_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.GetPowerSaveMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetPowerSaveMode_Result'>WlanPhyImpl_GetPowerSaveMode_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerState {#WlanPhyImpl.GetPowerState}

<p>Returns the current power state of the wlan chip. After successful initialization
of the wlan driver, the state is set to true (power on) by default. power_on set to
true indicates that the wlan chip is powered on and false indicates the wlan chip
is powered off.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.GetPowerState_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.GetPowerState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetPowerState_Result'>WlanPhyImpl_GetPowerState_Result</a></code>
            </td>
        </tr>
</table>

### GetSupportedMacRoles {#WlanPhyImpl.GetSupportedMacRoles}

<p>MAC roles supported for ifaces on the physical device.</p>



#### Request {#WlanPhyImpl.GetSupportedMacRoles_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.GetSupportedMacRoles_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetSupportedMacRoles_Result'>WlanPhyImpl_GetSupportedMacRoles_Result</a></code>
            </td>
        </tr>
</table>

### GetTxPowerScenario {#WlanPhyImpl.GetTxPowerScenario}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.GetTxPowerScenario_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.GetTxPowerScenario_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetTxPowerScenario_Result'>WlanPhyImpl_GetTxPowerScenario_Result</a></code>
            </td>
        </tr>
</table>

### Init {#WlanPhyImpl.Init}

<p>This method can be used by the WlanPhyImpl client to send the client end of the
WlanPhyImplNotify endpoint for the WlanPhyImpl server to use. If the WlanPhyImpl client
never invokes this method that is an indirect implication that the WlanPhyImplNotify is not
supported. Some possible error codes are:
ZX_ERR_NOT_SUPPORTED: The WlanPhyImpl server does not support the WlanPhyImplNotify protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.Init_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplInitRequest'>WlanPhyImplInitRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.Init_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_Init_Result'>WlanPhyImpl_Init_Result</a></code>
            </td>
        </tr>
</table>

### PowerDown {#WlanPhyImpl.PowerDown}

<p>Power up/down/reset the wlan chip.
If supported, PowerDown will power down the wlan chip if it is currently powered on.
Any existing interfaces should have already been deleted before making this call or else the
driver will fail the call with error code ZX_ERR_INTERNAL.
Other possible error codes are: <br />
ZX_ERR_NOT_SUPPORTED: the feature is not supported by the driver.
ZX_ERR_BAD_STATE: the wlan chip is already powered down.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.PowerDown_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.PowerDown_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_PowerDown_Result'>WlanPhyImpl_PowerDown_Result</a></code>
            </td>
        </tr>
</table>

### PowerUp {#WlanPhyImpl.PowerUp}

<p>If supported, PowerUp will power up the wlan chip if it is currently powered down.
Possible error codes are: <br />
ZX_ERR_NOT_SUPPORTED: the feature is not supported by the driver.
ZX_ERR_BAD_STATE: the wlan chip is already powered up.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.PowerUp_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.PowerUp_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_PowerUp_Result'>WlanPhyImpl_PowerUp_Result</a></code>
            </td>
        </tr>
</table>

### Reset {#WlanPhyImpl.Reset}

<p>If supported, Reset functionality implements PowerDown then PowerUp in an attempt to
recover from an error state. For example, if an interface gets into a bad state or if
firmware crashes, the firmware/chip may be unable to perform some actions and Reset
may be able to clear the bad state.
Possible error codes are: <br />
ZX_ERR_NOT_SUPPORTED: the feature is not supported by the driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.Reset_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.Reset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_Reset_Result'>WlanPhyImpl_Reset_Result</a></code>
            </td>
        </tr>
</table>

### ResetTxPowerScenario {#WlanPhyImpl.ResetTxPowerScenario}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.ResetTxPowerScenario_Request}

&lt;EMPTY&gt;


#### Response {#WlanPhyImpl.ResetTxPowerScenario_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_ResetTxPowerScenario_Result'>WlanPhyImpl_ResetTxPowerScenario_Result</a></code>
            </td>
        </tr>
</table>

### SetBtCoexistenceMode {#WlanPhyImpl.SetBtCoexistenceMode}

<p>Set the Bluetooth coexistence mode.
Possible error codes are: <br />
ZX_ERR_NOT_SUPPORTED: device does not support the specified BT coexistence mode.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.SetBtCoexistenceMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplSetBtCoexistenceModeRequest'>WlanPhyImplSetBtCoexistenceModeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.SetBtCoexistenceMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetBtCoexistenceMode_Result'>WlanPhyImpl_SetBtCoexistenceMode_Result</a></code>
            </td>
        </tr>
</table>

### SetCountry {#WlanPhyImpl.SetCountry}

<p>Set country with a WlanPhyCountry. <br />
Some common error codes are: <br />
ZX_ERR_NOT_FOUND: Specified country code not supported. PHY state is left unchanged.</p>



#### Request {#WlanPhyImpl.SetCountry_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyCountry'>WlanPhyCountry</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.SetCountry_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetCountry_Result'>WlanPhyImpl_SetCountry_Result</a></code>
            </td>
        </tr>
</table>

### SetPowerSaveMode {#WlanPhyImpl.SetPowerSaveMode}

<p>Set Power Save mode on device. In most implementations this
likely to be set in Firmware. <br />
Some common error codes are: <br />
ZX_ERR_NOT_SUPPORTED: Specified Power Save mode not supported.</p>



#### Request {#WlanPhyImpl.SetPowerSaveMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplSetPowerSaveModeRequest'>WlanPhyImplSetPowerSaveModeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.SetPowerSaveMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetPowerSaveMode_Result'>WlanPhyImpl_SetPowerSaveMode_Result</a></code>
            </td>
        </tr>
</table>

### SetTxPowerScenario {#WlanPhyImpl.SetTxPowerScenario}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImpl.SetTxPowerScenario_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplSetTxPowerScenarioRequest'>WlanPhyImplSetTxPowerScenarioRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImpl.SetTxPowerScenario_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetTxPowerScenario_Result'>WlanPhyImpl_SetTxPowerScenario_Result</a></code>
            </td>
        </tr>
</table>

## WlanPhyImplNotify {#WlanPhyImplNotify}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=70)*
<p>This protocol is specifically meant for passing events/notifications from the WlanPhyImpl server
to its client.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### OnCountryCodeChange {#WlanPhyImplNotify.OnCountryCodeChange}

<p>Indicate to the receiver (wlanphy client) that the firmware running on wlan hardware
has detected a change in country code.  The client can decide to forward it to higher
layers of the wlan stack, handle it itself or ignore it.
The sender can decide to handle the error if the receiver responds with an error code.
Some possible error codes are:
NOT_SUPPORTED: receiver does not have support for handling the event.
INTERNAL: Error encountered during processing (including error returned by
a higher layer module if it was forwarded).
INVALID_ARGS: The country code is either missing or not in the correct format.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#WlanPhyImplNotify.OnCountryCodeChange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotifyOnCountryCodeChangeRequest'>WlanPhyImplNotifyOnCountryCodeChangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImplNotify.OnCountryCodeChange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotify_OnCountryCodeChange_Result'>WlanPhyImplNotify_OnCountryCodeChange_Result</a></code>
            </td>
        </tr>
</table>

### OnCriticalError {#WlanPhyImplNotify.OnCriticalError}

<p>Indicate to the receiver (wlanphy client) that the wlan PHY has encountered a critical
error specifying a reason code. The client can decide to forward it to higher layers of
the wlan stack, handle it itself or ignore it. The sender can decide to handle the
error if the receiver responds with an error code.
Some possible error codes are:
NOT_SUPPORTED: receiver does not have support for handling the event.
INTERNAL: Error encountered during processing (including error returned by
a higher layer module if it was forwarded).</p>



#### Request {#WlanPhyImplNotify.OnCriticalError_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotifyOnCriticalErrorRequest'>WlanPhyImplNotifyOnCriticalErrorRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#WlanPhyImplNotify.OnCriticalError_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotify_OnCriticalError_Result'>WlanPhyImplNotify_OnCriticalError_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### WlanPhyImplNotify_OnCountryCodeChange_Response  {#WlanPhyImplNotify_OnCountryCodeChange_Response data-text="WlanPhyImplNotify_OnCountryCodeChange_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=95)*

&lt;EMPTY&gt;

### WlanPhyImplNotify_OnCriticalError_Response  {#WlanPhyImplNotify_OnCriticalError_Response data-text="WlanPhyImplNotify_OnCriticalError_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=81)*

&lt;EMPTY&gt;

### WlanPhyImpl_ClearCountry_Response  {#WlanPhyImpl_ClearCountry_Response data-text="WlanPhyImpl_ClearCountry_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=155)*

&lt;EMPTY&gt;

### WlanPhyImpl_DestroyIface_Response  {#WlanPhyImpl_DestroyIface_Response data-text="WlanPhyImpl_DestroyIface_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=145)*

&lt;EMPTY&gt;

### WlanPhyImpl_GetTxPowerScenario_Response  {#WlanPhyImpl_GetTxPowerScenario_Response data-text="WlanPhyImpl_GetTxPowerScenario_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=230)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanPhyImpl_GetTxPowerScenario_Response.scenario">
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#TxPowerScenario'>TxPowerScenario</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### WlanPhyImpl_Init_Response  {#WlanPhyImpl_Init_Response data-text="WlanPhyImpl_Init_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=111)*

&lt;EMPTY&gt;

### WlanPhyImpl_PowerDown_Response  {#WlanPhyImpl_PowerDown_Response data-text="WlanPhyImpl_PowerDown_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=186)*

&lt;EMPTY&gt;

### WlanPhyImpl_PowerUp_Response  {#WlanPhyImpl_PowerUp_Response data-text="WlanPhyImpl_PowerUp_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=193)*

&lt;EMPTY&gt;

### WlanPhyImpl_ResetTxPowerScenario_Response  {#WlanPhyImpl_ResetTxPowerScenario_Response data-text="WlanPhyImpl_ResetTxPowerScenario_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=227)*

&lt;EMPTY&gt;

### WlanPhyImpl_Reset_Response  {#WlanPhyImpl_Reset_Response data-text="WlanPhyImpl_Reset_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=202)*

&lt;EMPTY&gt;

### WlanPhyImpl_SetBtCoexistenceMode_Response  {#WlanPhyImpl_SetBtCoexistenceMode_Response data-text="WlanPhyImpl_SetBtCoexistenceMode_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=219)*

&lt;EMPTY&gt;

### WlanPhyImpl_SetCountry_Response  {#WlanPhyImpl_SetCountry_Response data-text="WlanPhyImpl_SetCountry_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=150)*

&lt;EMPTY&gt;

### WlanPhyImpl_SetPowerSaveMode_Response  {#WlanPhyImpl_SetPowerSaveMode_Response data-text="WlanPhyImpl_SetPowerSaveMode_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=169)*

&lt;EMPTY&gt;

### WlanPhyImpl_SetTxPowerScenario_Response  {#WlanPhyImpl_SetTxPowerScenario_Response data-text="WlanPhyImpl_SetTxPowerScenario_Response"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=224)*

&lt;EMPTY&gt;


## **ENUMS**

### BtCoexistenceMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BtCoexistenceMode data-text="BtCoexistenceMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=40)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BtCoexistenceMode.MODE_AUTO">
<td><h3 id="BtCoexistenceMode.MODE_AUTO" class="add-link hide-from-toc">MODE_AUTO</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="BtCoexistenceMode.MODE_OFF">
<td><h3 id="BtCoexistenceMode.MODE_OFF" class="add-link hide-from-toc">MODE_OFF</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### CriticalErrorReason [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CriticalErrorReason data-text="CriticalErrorReason"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=58)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CriticalErrorReason.FW_CRASH">
<td><h3 id="CriticalErrorReason.FW_CRASH" class="add-link hide-from-toc">FW_CRASH</h3></td>
            <td><code>0</code></td>
            <td><p>Notifies the receiver (wlanphy client) that the wlan firmware running on the wlan PHY
has crashed.  Upon receiving this event, the client can decide to forward it to
higher layers of the wlan stack, handle it itself (for example by requesting a
reset of the PHY) or ignore it.</p>
</td>
        </tr>
</table>

### TxPowerScenario [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TxPowerScenario data-text="TxPowerScenario"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=22)*
<p>Specific absorption rate scenarios that can be applied to WLAN PHY devices.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TxPowerScenario.DEFAULT">
<td><h3 id="TxPowerScenario.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.VOICE_CALL">
<td><h3 id="TxPowerScenario.VOICE_CALL" class="add-link hide-from-toc">VOICE_CALL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.HEAD_CELL_OFF">
<td><h3 id="TxPowerScenario.HEAD_CELL_OFF" class="add-link hide-from-toc">HEAD_CELL_OFF</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.HEAD_CELL_ON">
<td><h3 id="TxPowerScenario.HEAD_CELL_ON" class="add-link hide-from-toc">HEAD_CELL_ON</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.BODY_CELL_OFF">
<td><h3 id="TxPowerScenario.BODY_CELL_OFF" class="add-link hide-from-toc">BODY_CELL_OFF</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.BODY_CELL_ON">
<td><h3 id="TxPowerScenario.BODY_CELL_ON" class="add-link hide-from-toc">BODY_CELL_ON</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="TxPowerScenario.BODY_BT_ACTIVE">
<td><h3 id="TxPowerScenario.BODY_BT_ACTIVE" class="add-link hide-from-toc">BODY_BT_ACTIVE</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>

### WlanPhyImplNotifyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanPhyImplNotifyError data-text="WlanPhyImplNotifyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=46)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanPhyImplNotifyError.INTERNAL">
<td><h3 id="WlanPhyImplNotifyError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>An unspecified internal error occurred.</p>
</td>
        </tr>
        <tr id="WlanPhyImplNotifyError.NOT_SUPPORTED">
<td><h3 id="WlanPhyImplNotifyError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>2</code></td>
            <td><p>Receiver does not have support for handling the event.</p>
</td>
        </tr>
        <tr id="WlanPhyImplNotifyError.SHOULD_WAIT">
<td><h3 id="WlanPhyImplNotifyError.SHOULD_WAIT" class="add-link hide-from-toc">SHOULD_WAIT</h3></td>
            <td><code>3</code></td>
            <td><p>Receiver not ready to handle event yet.</p>
</td>
        </tr>
        <tr id="WlanPhyImplNotifyError.INVALID_ARGS">
<td><h3 id="WlanPhyImplNotifyError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>4</code></td>
            <td><p>Invalid arguments.</p>
</td>
        </tr>
</table>


## **TABLES**

### WlanPhyImplCreateIfaceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanPhyImplCreateIfaceRequest data-text="WlanPhyImplCreateIfaceRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=123)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplCreateIfaceRequest.role">
<td><h3 id="WlanPhyImplCreateIfaceRequest.role" class="add-link hide-from-toc">1</h3></td>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanMacRole'>WlanMacRole</a></code>
            </td>
            <td><p>The station role for this interface. A device may support multiple roles,
but an interface is instantiated with a single role. This field is required.</p>
</td>
        </tr>
        <tr id="WlanPhyImplCreateIfaceRequest.mlme_channel">
<td><h3 id="WlanPhyImplCreateIfaceRequest.mlme_channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>mlme_channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>A handle to the direct MLME channel, if supported by the driver. This
channel should be used by SME to communicate with MLME via the MLME
protocol. This field is required.</p>
</td>
        </tr>
        <tr id="WlanPhyImplCreateIfaceRequest.init_sta_addr">
<td><h3 id="WlanPhyImplCreateIfaceRequest.init_sta_addr" class="add-link hide-from-toc">3</h3></td>
            <td><code>init_sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The initial station address set from configuration layer. This field is optional.</p>
</td>
        </tr>
</table>

### WlanPhyImplDestroyIfaceRequest  {#WlanPhyImplDestroyIfaceRequest data-text="WlanPhyImplDestroyIfaceRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=142)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplDestroyIfaceRequest.iface_id">
<td><h3 id="WlanPhyImplDestroyIfaceRequest.iface_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>This field is required.</p>
</td>
        </tr>
</table>

### WlanPhyImplInitRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WlanPhyImplInitRequest data-text="WlanPhyImplInitRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=107)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplInitRequest.notify_client">
<td><h3 id="WlanPhyImplInitRequest.notify_client" class="add-link hide-from-toc">1</h3></td>
            <td><code>notify_client</code></td>
            <td>
                <code>client_end:<a class='link' href='#WlanPhyImplNotify'>WlanPhyImplNotify</a></code>
            </td>
            <td><p>The WlanPhyImplNotify client end.
Required.</p>
</td>
        </tr>
</table>

### WlanPhyImplNotifyOnCountryCodeChangeRequest  {#WlanPhyImplNotifyOnCountryCodeChangeRequest data-text="WlanPhyImplNotifyOnCountryCodeChangeRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=93)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplNotifyOnCountryCodeChangeRequest.phy_country">
<td><h3 id="WlanPhyImplNotifyOnCountryCodeChangeRequest.phy_country" class="add-link hide-from-toc">1</h3></td>
            <td><code>phy_country</code></td>
            <td>
                <code><a class='link' href='#WlanPhyCountry'>WlanPhyCountry</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImplNotifyOnCriticalErrorRequest  {#WlanPhyImplNotifyOnCriticalErrorRequest data-text="WlanPhyImplNotifyOnCriticalErrorRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=79)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplNotifyOnCriticalErrorRequest.reason_code">
<td><h3 id="WlanPhyImplNotifyOnCriticalErrorRequest.reason_code" class="add-link hide-from-toc">1</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code><a class='link' href='#CriticalErrorReason'>CriticalErrorReason</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImplSetBtCoexistenceModeRequest  {#WlanPhyImplSetBtCoexistenceModeRequest data-text="WlanPhyImplSetBtCoexistenceModeRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=217)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplSetBtCoexistenceModeRequest.mode">
<td><h3 id="WlanPhyImplSetBtCoexistenceModeRequest.mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#BtCoexistenceMode'>BtCoexistenceMode</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImplSetPowerSaveModeRequest  {#WlanPhyImplSetPowerSaveModeRequest data-text="WlanPhyImplSetPowerSaveModeRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=166)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplSetPowerSaveModeRequest.ps_mode">
<td><h3 id="WlanPhyImplSetPowerSaveModeRequest.ps_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>ps_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
            <td><p>This field is required.</p>
</td>
        </tr>
</table>

### WlanPhyImplSetTxPowerScenarioRequest  {#WlanPhyImplSetTxPowerScenarioRequest data-text="WlanPhyImplSetTxPowerScenarioRequest"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=222)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplSetTxPowerScenarioRequest.scenario">
<td><h3 id="WlanPhyImplSetTxPowerScenarioRequest.scenario" class="add-link hide-from-toc">1</h3></td>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#TxPowerScenario'>TxPowerScenario</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_CreateIface_Response  {#WlanPhyImpl_CreateIface_Response data-text="WlanPhyImpl_CreateIface_Response"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=133)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_CreateIface_Response.iface_id">
<td><h3 id="WlanPhyImpl_CreateIface_Response.iface_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>This field is always present.</p>
</td>
        </tr>
</table>

### WlanPhyImpl_GetPowerSaveMode_Response  {#WlanPhyImpl_GetPowerSaveMode_Response data-text="WlanPhyImpl_GetPowerSaveMode_Response"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=173)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetPowerSaveMode_Response.ps_mode">
<td><h3 id="WlanPhyImpl_GetPowerSaveMode_Response.ps_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>ps_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
            <td><p>This field is required.</p>
</td>
        </tr>
</table>

### WlanPhyImpl_GetPowerState_Response  {#WlanPhyImpl_GetPowerState_Response data-text="WlanPhyImpl_GetPowerState_Response"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=209)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetPowerState_Response.power_on">
<td><h3 id="WlanPhyImpl_GetPowerState_Response.power_on" class="add-link hide-from-toc">1</h3></td>
            <td><code>power_on</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetSupportedMacRoles_Response  {#WlanPhyImpl_GetSupportedMacRoles_Response data-text="WlanPhyImpl_GetSupportedMacRoles_Response"}


*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=114)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetSupportedMacRoles_Response.supported_mac_roles">
<td><h3 id="WlanPhyImpl_GetSupportedMacRoles_Response.supported_mac_roles" class="add-link hide-from-toc">1</h3></td>
            <td><code>supported_mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#WlanMacRole'>WlanMacRole</a>&gt;:16</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### WlanPhyCountry [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyCountry data-text="WlanPhyCountry"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=32)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyCountry.alpha2">
<td><h3 id="WlanPhyCountry.alpha2" class="add-link hide-from-toc">1</h3></td>
            <td><code>alpha2</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;2&gt;</code>
            </td>
            <td><p>ISO Alpha-2 takes two octet alphabet characters.
This needs to be expanded if at least one WLAN device driver or firmware
requires more than two octets.</p>
</td>
        </tr>
</table>

### WlanPhyImplNotify_OnCountryCodeChange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImplNotify_OnCountryCodeChange_Result data-text="WlanPhyImplNotify_OnCountryCodeChange_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=95)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplNotify_OnCountryCodeChange_Result.response">
<td><h3 id="WlanPhyImplNotify_OnCountryCodeChange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotify_OnCountryCodeChange_Response'>WlanPhyImplNotify_OnCountryCodeChange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImplNotify_OnCountryCodeChange_Result.err">
<td><h3 id="WlanPhyImplNotify_OnCountryCodeChange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotifyError'>WlanPhyImplNotifyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImplNotify_OnCountryCodeChange_Result.framework_err">
<td><h3 id="WlanPhyImplNotify_OnCountryCodeChange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImplNotify_OnCriticalError_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImplNotify_OnCriticalError_Result data-text="WlanPhyImplNotify_OnCriticalError_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImplNotify_OnCriticalError_Result.response">
<td><h3 id="WlanPhyImplNotify_OnCriticalError_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotify_OnCriticalError_Response'>WlanPhyImplNotify_OnCriticalError_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImplNotify_OnCriticalError_Result.err">
<td><h3 id="WlanPhyImplNotify_OnCriticalError_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImplNotifyError'>WlanPhyImplNotifyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImplNotify_OnCriticalError_Result.framework_err">
<td><h3 id="WlanPhyImplNotify_OnCriticalError_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_ClearCountry_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_ClearCountry_Result data-text="WlanPhyImpl_ClearCountry_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=155)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_ClearCountry_Result.response">
<td><h3 id="WlanPhyImpl_ClearCountry_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_ClearCountry_Response'>WlanPhyImpl_ClearCountry_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_ClearCountry_Result.err">
<td><h3 id="WlanPhyImpl_ClearCountry_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_ClearCountry_Result.framework_err">
<td><h3 id="WlanPhyImpl_ClearCountry_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_CreateIface_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_CreateIface_Result data-text="WlanPhyImpl_CreateIface_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=133)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_CreateIface_Result.response">
<td><h3 id="WlanPhyImpl_CreateIface_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_CreateIface_Response'>WlanPhyImpl_CreateIface_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_CreateIface_Result.err">
<td><h3 id="WlanPhyImpl_CreateIface_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_CreateIface_Result.framework_err">
<td><h3 id="WlanPhyImpl_CreateIface_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_DestroyIface_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_DestroyIface_Result data-text="WlanPhyImpl_DestroyIface_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=145)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_DestroyIface_Result.response">
<td><h3 id="WlanPhyImpl_DestroyIface_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_DestroyIface_Response'>WlanPhyImpl_DestroyIface_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_DestroyIface_Result.err">
<td><h3 id="WlanPhyImpl_DestroyIface_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_DestroyIface_Result.framework_err">
<td><h3 id="WlanPhyImpl_DestroyIface_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetCountry_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_GetCountry_Result data-text="WlanPhyImpl_GetCountry_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=160)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetCountry_Result.response">
<td><h3 id="WlanPhyImpl_GetCountry_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyCountry'>WlanPhyCountry</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetCountry_Result.err">
<td><h3 id="WlanPhyImpl_GetCountry_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetCountry_Result.framework_err">
<td><h3 id="WlanPhyImpl_GetCountry_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetPowerSaveMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_GetPowerSaveMode_Result data-text="WlanPhyImpl_GetPowerSaveMode_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=173)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetPowerSaveMode_Result.response">
<td><h3 id="WlanPhyImpl_GetPowerSaveMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetPowerSaveMode_Response'>WlanPhyImpl_GetPowerSaveMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetPowerSaveMode_Result.err">
<td><h3 id="WlanPhyImpl_GetPowerSaveMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetPowerSaveMode_Result.framework_err">
<td><h3 id="WlanPhyImpl_GetPowerSaveMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetPowerState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_GetPowerState_Result data-text="WlanPhyImpl_GetPowerState_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=209)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetPowerState_Result.response">
<td><h3 id="WlanPhyImpl_GetPowerState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetPowerState_Response'>WlanPhyImpl_GetPowerState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetPowerState_Result.err">
<td><h3 id="WlanPhyImpl_GetPowerState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetPowerState_Result.framework_err">
<td><h3 id="WlanPhyImpl_GetPowerState_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetSupportedMacRoles_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_GetSupportedMacRoles_Result data-text="WlanPhyImpl_GetSupportedMacRoles_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=114)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetSupportedMacRoles_Result.response">
<td><h3 id="WlanPhyImpl_GetSupportedMacRoles_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetSupportedMacRoles_Response'>WlanPhyImpl_GetSupportedMacRoles_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetSupportedMacRoles_Result.err">
<td><h3 id="WlanPhyImpl_GetSupportedMacRoles_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetSupportedMacRoles_Result.framework_err">
<td><h3 id="WlanPhyImpl_GetSupportedMacRoles_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_GetTxPowerScenario_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_GetTxPowerScenario_Result data-text="WlanPhyImpl_GetTxPowerScenario_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=230)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_GetTxPowerScenario_Result.response">
<td><h3 id="WlanPhyImpl_GetTxPowerScenario_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_GetTxPowerScenario_Response'>WlanPhyImpl_GetTxPowerScenario_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetTxPowerScenario_Result.err">
<td><h3 id="WlanPhyImpl_GetTxPowerScenario_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_GetTxPowerScenario_Result.framework_err">
<td><h3 id="WlanPhyImpl_GetTxPowerScenario_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_Init_Result data-text="WlanPhyImpl_Init_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=111)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_Init_Result.response">
<td><h3 id="WlanPhyImpl_Init_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_Init_Response'>WlanPhyImpl_Init_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_Init_Result.err">
<td><h3 id="WlanPhyImpl_Init_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_Init_Result.framework_err">
<td><h3 id="WlanPhyImpl_Init_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_PowerDown_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_PowerDown_Result data-text="WlanPhyImpl_PowerDown_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=186)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_PowerDown_Result.response">
<td><h3 id="WlanPhyImpl_PowerDown_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_PowerDown_Response'>WlanPhyImpl_PowerDown_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_PowerDown_Result.err">
<td><h3 id="WlanPhyImpl_PowerDown_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_PowerDown_Result.framework_err">
<td><h3 id="WlanPhyImpl_PowerDown_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_PowerUp_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_PowerUp_Result data-text="WlanPhyImpl_PowerUp_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=193)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_PowerUp_Result.response">
<td><h3 id="WlanPhyImpl_PowerUp_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_PowerUp_Response'>WlanPhyImpl_PowerUp_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_PowerUp_Result.err">
<td><h3 id="WlanPhyImpl_PowerUp_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_PowerUp_Result.framework_err">
<td><h3 id="WlanPhyImpl_PowerUp_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_ResetTxPowerScenario_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_ResetTxPowerScenario_Result data-text="WlanPhyImpl_ResetTxPowerScenario_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=227)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_ResetTxPowerScenario_Result.response">
<td><h3 id="WlanPhyImpl_ResetTxPowerScenario_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_ResetTxPowerScenario_Response'>WlanPhyImpl_ResetTxPowerScenario_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_ResetTxPowerScenario_Result.err">
<td><h3 id="WlanPhyImpl_ResetTxPowerScenario_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_ResetTxPowerScenario_Result.framework_err">
<td><h3 id="WlanPhyImpl_ResetTxPowerScenario_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_Reset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_Reset_Result data-text="WlanPhyImpl_Reset_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=202)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_Reset_Result.response">
<td><h3 id="WlanPhyImpl_Reset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_Reset_Response'>WlanPhyImpl_Reset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_Reset_Result.err">
<td><h3 id="WlanPhyImpl_Reset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_Reset_Result.framework_err">
<td><h3 id="WlanPhyImpl_Reset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_SetBtCoexistenceMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_SetBtCoexistenceMode_Result data-text="WlanPhyImpl_SetBtCoexistenceMode_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=219)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_SetBtCoexistenceMode_Result.response">
<td><h3 id="WlanPhyImpl_SetBtCoexistenceMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetBtCoexistenceMode_Response'>WlanPhyImpl_SetBtCoexistenceMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetBtCoexistenceMode_Result.err">
<td><h3 id="WlanPhyImpl_SetBtCoexistenceMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetBtCoexistenceMode_Result.framework_err">
<td><h3 id="WlanPhyImpl_SetBtCoexistenceMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_SetCountry_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_SetCountry_Result data-text="WlanPhyImpl_SetCountry_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_SetCountry_Result.response">
<td><h3 id="WlanPhyImpl_SetCountry_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetCountry_Response'>WlanPhyImpl_SetCountry_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetCountry_Result.err">
<td><h3 id="WlanPhyImpl_SetCountry_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetCountry_Result.framework_err">
<td><h3 id="WlanPhyImpl_SetCountry_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_SetPowerSaveMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_SetPowerSaveMode_Result data-text="WlanPhyImpl_SetPowerSaveMode_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=169)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_SetPowerSaveMode_Result.response">
<td><h3 id="WlanPhyImpl_SetPowerSaveMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetPowerSaveMode_Response'>WlanPhyImpl_SetPowerSaveMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetPowerSaveMode_Result.err">
<td><h3 id="WlanPhyImpl_SetPowerSaveMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetPowerSaveMode_Result.framework_err">
<td><h3 id="WlanPhyImpl_SetPowerSaveMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanPhyImpl_SetTxPowerScenario_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#WlanPhyImpl_SetTxPowerScenario_Result data-text="WlanPhyImpl_SetTxPowerScenario_Result"}
*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=224)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanPhyImpl_SetTxPowerScenario_Result.response">
<td><h3 id="WlanPhyImpl_SetTxPowerScenario_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WlanPhyImpl_SetTxPowerScenario_Response'>WlanPhyImpl_SetTxPowerScenario_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetTxPowerScenario_Result.err">
<td><h3 id="WlanPhyImpl_SetTxPowerScenario_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WlanPhyImpl_SetTxPowerScenario_Result.framework_err">
<td><h3 id="WlanPhyImpl_SetTxPowerScenario_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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
        <tr id="WLANPHY_ALPHA2_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=18">WLANPHY_ALPHA2_LEN</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.wlan.phyimpl/phyimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=235)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="wlan_phy_impl">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.phyimpl/phyimpl.fidl;l=236">wlan_phy_impl</a></td>
            <td>
                <code>fuchsia.wlan.phyimpl/WlanPhyImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
