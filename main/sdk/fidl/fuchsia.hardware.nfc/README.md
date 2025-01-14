<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.nfc

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=86)*
<p>Device protocol used to connect to an NFC device.</p>
<p>The data sent by clients to <code>Write</code> and returned by <code>Read</code> are NCI commands, responses and
and data messages. The detailed format is defined in NFC Controller Interface(NCI)
specification https://nfc-forum.org/our-work/specification-releases/.
The device is only capable of operating if there are pending Read calls with
available VMOs to receive data. Otherwise, data loss might occur.</p>


### CoreInitialize {#Device.CoreInitialize}

<p>Initialize or perform any required setup before reading/writing to the
device.</p>
<p>The API should be called only once after connecting to the protocol.
Calling it twice will return INVALID_STATE.
Error means that the specific initialization wasn't carried out.</p>



#### Request {#Device.CoreInitialize_Request}

&lt;EMPTY&gt;


#### Response {#Device.CoreInitialize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_CoreInitialize_Result'>Device_CoreInitialize_Result</a></code>
            </td>
        </tr>
</table>

### FactoryReset {#Device.FactoryReset}

<p>Performs a factory reset, which will erase any user data and returns the
device to default settings.</p>
<p>Error means that the factory reset failed.</p>



#### Request {#Device.FactoryReset_Request}

&lt;EMPTY&gt;


#### Response {#Device.FactoryReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_FactoryReset_Result'>Device_FactoryReset_Result</a></code>
            </td>
        </tr>
</table>

### HciNetworkReset {#Device.HciNetworkReset}

<p>Resets the session ids of all the Secure Elements in the HCI network.</p>
<p>Returns <code>UNSPECIFIED</code> when the operation fails.</p>



#### Request {#Device.HciNetworkReset_Request}

&lt;EMPTY&gt;


#### Response {#Device.HciNetworkReset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_HciNetworkReset_Result'>Device_HciNetworkReset_Result</a></code>
            </td>
        </tr>
</table>

### Read {#Device.Read}

<p>Reads NCI responses or data from device into vmo pointed by <code>vmo_id</code>.</p>
<p>This call will not return until data is read into the vmo. Clients can have
multiple calls to <code>Read</code> queued up to a maximum of <code>MAX_NUMBER_OF_OUTSTANDING_READS</code>.
Returns the number of bytes read on success.
Returns:
<code>TOO_MANY_OUTSTANDING_READS</code> when too many <code>Read</code> calls are queued.
<code>VMO_ALREADY_IN_USE</code> when the client queues more than 1 <code>Read</code> on the same vmo_id.</p>



#### Request {#Device.Read_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Result'>Device_Read_Result</a></code>
            </td>
        </tr>
</table>

### RegisterVmos {#Device.RegisterVmos}

<p>Registers multiple vmos <code>nfc_vmos</code> each with a <code>vmo_id</code> with an internal
vmo manager.</p>
<p>Success means the provided vmo list is registered successfully
and Read/Write can be performed.
Error means that no vmos were registered.
Returns:
<code>VMO_NOT_FOUND</code> when the provided vmo is not valid or found.
<code>VMO_ALREADY_EXISTS</code> when trying to register an already existing vmo.
<code>INVALID_ARGS</code> if the input parameters are invalid.</p>



#### Request {#Device.RegisterVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>nfc_vmos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NfcVmoRequest'>NfcVmoRequest</a>&gt;:32</code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmos_Result'>Device_RegisterVmos_Result</a></code>
            </td>
        </tr>
</table>

### Reset {#Device.Reset}

<p>Performs a reset of the device.</p>
<p><code>CoreInitialize</code> should be called after a <code>Reset</code>.
Error means that the HW was not reset properly, client should request
reset again.</p>



#### Request {#Device.Reset_Request}

&lt;EMPTY&gt;


#### Response {#Device.Reset_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Reset_Result'>Device_Reset_Result</a></code>
            </td>
        </tr>
</table>

### SetMode {#Device.SetMode}

<p>Sets Nfc device to <code>mode</code>.</p>
<p>Error means that the device may not be in the intended <code>mode</code>.</p>



#### Request {#Device.SetMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#NfcMode'>NfcMode</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.SetMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_SetMode_Result'>Device_SetMode_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterVmos {#Device.UnregisterVmos}

<p>Unregisters multiple vmos <code>nfc_vmos</code> each with a <code>vmo_id</code>.</p>
<p>Any subsequent read/writes to the vmos will fail until <code>RegisterVmos</code> is called
with that <code>vmo_id</code>.
Error means that no vmos were unregistered, so client should try UnregisterVmos again.</p>



#### Request {#Device.UnregisterVmos_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>nfc_vmos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoId'>VmoId</a>&gt;:32</code>
            </td>
        </tr>
</table>


#### Response {#Device.UnregisterVmos_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmos_Result'>Device_UnregisterVmos_Result</a></code>
            </td>
        </tr>
</table>

### WatchEvents {#Device.WatchEvents}

<p><code>WatchEvents</code> is a hanging get API which will return only if there is an event to
report.</p>
<p>The events will be delivered only if there is a hanging watcher.
The client should attach the watcher again whenever the event is
delivered, to continue getting events.</p>



#### Request {#Device.WatchEvents_Request}

&lt;EMPTY&gt;


#### Response {#Device.WatchEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WatchEvents_Result'>Device_WatchEvents_Result</a></code>
            </td>
        </tr>
</table>

### Write {#Device.Write}

<p>Writes <code>length</code> bytes of NCI commands or data in the vmo pointed by <code>vmo_id</code> to device.</p>
<p>Success means that the data was written to the HW device. If the payload
contains a command requiring a response, a subsequent response to Read will
contain the response. Multiple <code>Write</code> calls can be queued up to a maximum of
MAX_NUMBER_OF_OUTSTANDING_WRITES, but each call should be on a different <code>vmo_id</code>.
Writes are queued and executed in order.
On Error, the data provided was not written to the HW device.
Returns:
<code>OUT_OF_RANGE</code> when the data provided was too large.
<code>UNSPECIFIED</code> in specific cases.
<code>IO_NOT_PRESENT</code> when device is unavailable.
<code>REFUSED</code> for example, when performing a write to a read only vmo.
<code>TOO_MANY_OUTSTANDING_WRITES</code> when too many <code>Write</code> calls are queued.</p>



#### Request {#Device.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_id</code></td>
            <td>
                <code><a class='link' href='#VmoId'>VmoId</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Result'>Device_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_CoreInitialize_Response  {#Device_CoreInitialize_Response data-text="Device_CoreInitialize_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=101)*

&lt;EMPTY&gt;

### Device_FactoryReset_Response  {#Device_FactoryReset_Response data-text="Device_FactoryReset_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=107)*

&lt;EMPTY&gt;

### Device_HciNetworkReset_Response  {#Device_HciNetworkReset_Response data-text="Device_HciNetworkReset_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=175)*

&lt;EMPTY&gt;

### Device_Read_Response  {#Device_Read_Response data-text="Device_Read_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=126)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_Read_Response.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_RegisterVmos_Response  {#Device_RegisterVmos_Response data-text="Device_RegisterVmos_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=161)*

&lt;EMPTY&gt;

### Device_Reset_Response  {#Device_Reset_Response data-text="Device_Reset_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=114)*

&lt;EMPTY&gt;

### Device_SetMode_Response  {#Device_SetMode_Response data-text="Device_SetMode_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=93)*

&lt;EMPTY&gt;

### Device_UnregisterVmos_Response  {#Device_UnregisterVmos_Response data-text="Device_UnregisterVmos_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=170)*

&lt;EMPTY&gt;

### Device_Write_Response  {#Device_Write_Response data-text="Device_Write_Response"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=147)*

&lt;EMPTY&gt;

### NfcVmoRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NfcVmoRequest data-text="NfcVmoRequest"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=64)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NfcVmoRequest.vmo_id">
            <td><code>vmo_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="NfcVmoRequest.vmo">
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#NfcVmo'>NfcVmo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=31)*
<p>NFC specific error values</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INVALID_PARAMS">
<td><h3 id="Error.INVALID_PARAMS" class="add-link hide-from-toc">INVALID_PARAMS</h3></td>
            <td><code>1</code></td>
            <td><p>Invalid parameters to fidl</p>
</td>
        </tr>
        <tr id="Error.UNSPECIFIED">
<td><h3 id="Error.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>2</code></td>
            <td><p>Catch all error that is context specific.</p>
</td>
        </tr>
        <tr id="Error.OUT_OF_RANGE">
<td><h3 id="Error.OUT_OF_RANGE" class="add-link hide-from-toc">OUT_OF_RANGE</h3></td>
            <td><code>3</code></td>
            <td><p>Data transfer was too large to be handled by the transport.</p>
</td>
        </tr>
        <tr id="Error.IO_NOT_PRESENT">
<td><h3 id="Error.IO_NOT_PRESENT" class="add-link hide-from-toc">IO_NOT_PRESENT</h3></td>
            <td><code>4</code></td>
            <td><p>IO device not found.</p>
</td>
        </tr>
        <tr id="Error.REFUSED">
<td><h3 id="Error.REFUSED" class="add-link hide-from-toc">REFUSED</h3></td>
            <td><code>5</code></td>
            <td><p>Request was refused, because client is trying to perform an invalid/illegal
operation.</p>
</td>
        </tr>
        <tr id="Error.INVALID_STATE">
<td><h3 id="Error.INVALID_STATE" class="add-link hide-from-toc">INVALID_STATE</h3></td>
            <td><code>6</code></td>
            <td><p>NFC is in not in the correct state.</p>
</td>
        </tr>
        <tr id="Error.VMO_NOT_FOUND">
<td><h3 id="Error.VMO_NOT_FOUND" class="add-link hide-from-toc">VMO_NOT_FOUND</h3></td>
            <td><code>7</code></td>
            <td><p>The VMO ID passed to Write()/UnregisterVmo() was not found.</p>
</td>
        </tr>
        <tr id="Error.VMO_ALREADY_EXISTS">
<td><h3 id="Error.VMO_ALREADY_EXISTS" class="add-link hide-from-toc">VMO_ALREADY_EXISTS</h3></td>
            <td><code>8</code></td>
            <td><p>The VMO ID passed to RegisterVmo() is already in use.</p>
</td>
        </tr>
        <tr id="Error.TOO_MANY_OUTSTANDING_READS">
<td><h3 id="Error.TOO_MANY_OUTSTANDING_READS" class="add-link hide-from-toc">TOO_MANY_OUTSTANDING_READS</h3></td>
            <td><code>9</code></td>
            <td><p>Too many outstanding <code>Read</code> calls.</p>
</td>
        </tr>
        <tr id="Error.VMO_ALREADY_IN_USE">
<td><h3 id="Error.VMO_ALREADY_IN_USE" class="add-link hide-from-toc">VMO_ALREADY_IN_USE</h3></td>
            <td><code>10</code></td>
            <td><p>Vmo already in use by the driver.</p>
</td>
        </tr>
        <tr id="Error.TOO_MANY_OUTSTANDING_WRITES">
<td><h3 id="Error.TOO_MANY_OUTSTANDING_WRITES" class="add-link hide-from-toc">TOO_MANY_OUTSTANDING_WRITES</h3></td>
            <td><code>11</code></td>
            <td><p>Too many outstanding <code>Write</code> calls.</p>
</td>
        </tr>
</table>

### NfcMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NfcMode data-text="NfcMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=19)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NfcMode.ACTIVE">
<td><h3 id="NfcMode.ACTIVE" class="add-link hide-from-toc">ACTIVE</h3></td>
            <td><code>1</code></td>
            <td><p>Nfc device is in active mode.</p>
</td>
        </tr>
        <tr id="NfcMode.PASSIVE">
<td><h3 id="NfcMode.PASSIVE" class="add-link hide-from-toc">PASSIVE</h3></td>
            <td><code>2</code></td>
            <td><p>Nfc device is in passive mode.</p>
</td>
        </tr>
        <tr id="NfcMode.POWER_OFF">
<td><h3 id="NfcMode.POWER_OFF" class="add-link hide-from-toc">POWER_OFF</h3></td>
            <td><code>3</code></td>
            <td><p>Powers off the device.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Device_CoreInitialize_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_CoreInitialize_Result data-text="Device_CoreInitialize_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_CoreInitialize_Result.response">
<td><h3 id="Device_CoreInitialize_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_CoreInitialize_Response'>Device_CoreInitialize_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_CoreInitialize_Result.err">
<td><h3 id="Device_CoreInitialize_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_CoreInitialize_Result.framework_err">
<td><h3 id="Device_CoreInitialize_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_FactoryReset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_FactoryReset_Result data-text="Device_FactoryReset_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=107)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_FactoryReset_Result.response">
<td><h3 id="Device_FactoryReset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_FactoryReset_Response'>Device_FactoryReset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_FactoryReset_Result.err">
<td><h3 id="Device_FactoryReset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_FactoryReset_Result.framework_err">
<td><h3 id="Device_FactoryReset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_HciNetworkReset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_HciNetworkReset_Result data-text="Device_HciNetworkReset_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=175)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_HciNetworkReset_Result.response">
<td><h3 id="Device_HciNetworkReset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_HciNetworkReset_Response'>Device_HciNetworkReset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_HciNetworkReset_Result.err">
<td><h3 id="Device_HciNetworkReset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_HciNetworkReset_Result.framework_err">
<td><h3 id="Device_HciNetworkReset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Read_Result data-text="Device_Read_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=126)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Read_Result.response">
<td><h3 id="Device_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Read_Response'>Device_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Read_Result.err">
<td><h3 id="Device_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Read_Result.framework_err">
<td><h3 id="Device_Read_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RegisterVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RegisterVmos_Result data-text="Device_RegisterVmos_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=161)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RegisterVmos_Result.response">
<td><h3 id="Device_RegisterVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterVmos_Response'>Device_RegisterVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterVmos_Result.err">
<td><h3 id="Device_RegisterVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterVmos_Result.framework_err">
<td><h3 id="Device_RegisterVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Reset_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Reset_Result data-text="Device_Reset_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=114)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Reset_Result.response">
<td><h3 id="Device_Reset_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Reset_Response'>Device_Reset_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Reset_Result.err">
<td><h3 id="Device_Reset_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Reset_Result.framework_err">
<td><h3 id="Device_Reset_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_SetMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_SetMode_Result data-text="Device_SetMode_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=93)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_SetMode_Result.response">
<td><h3 id="Device_SetMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_SetMode_Response'>Device_SetMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetMode_Result.err">
<td><h3 id="Device_SetMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_SetMode_Result.framework_err">
<td><h3 id="Device_SetMode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_UnregisterVmos_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_UnregisterVmos_Result data-text="Device_UnregisterVmos_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=170)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_UnregisterVmos_Result.response">
<td><h3 id="Device_UnregisterVmos_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterVmos_Response'>Device_UnregisterVmos_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_UnregisterVmos_Result.err">
<td><h3 id="Device_UnregisterVmos_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_UnregisterVmos_Result.framework_err">
<td><h3 id="Device_UnregisterVmos_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WatchEvents_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WatchEvents_Result data-text="Device_WatchEvents_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=183)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WatchEvents_Result.response">
<td><h3 id="Device_WatchEvents_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NfcEvent'>NfcEvent</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WatchEvents_Result.framework_err">
<td><h3 id="Device_WatchEvents_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Device_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_Write_Result data-text="Device_Write_Result"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=147)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_Write_Result.response">
<td><h3 id="Device_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Write_Response'>Device_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Write_Result.err">
<td><h3 id="Device_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_Write_Result.framework_err">
<td><h3 id="Device_Write_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NfcEvent [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NfcEvent data-text="NfcEvent"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=74)*
<p>Asynchronous events sent by the driver when something goes wrong in the HW or
state machine.</p>
<p><code>error</code> is signalled when an internal error like a HW error occurs
which could be used by client to reset the HW and get it back into a good state.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NfcEvent.error">
<td><h3 id="NfcEvent.error" class="add-link hide-from-toc">1</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### NfcVmo [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NfcVmo data-text="NfcVmo"}
*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NfcVmo.write_vmo">
<td><h3 id="NfcVmo.write_vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>write_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="NfcVmo.read_vmo">
<td><h3 id="NfcVmo.read_vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>read_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_NUMBER_OF_OUTSTANDING_READS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=14">MAX_NUMBER_OF_OUTSTANDING_READS</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of outstanding reads allowed.</p>
</td>
        </tr>
        <tr id="MAX_NUMBER_OF_OUTSTANDING_WRITES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=17">MAX_NUMBER_OF_OUTSTANDING_WRITES</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of outstanding writes allowed.</p>
</td>
        </tr>
        <tr id="MAX_VMOS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=11">MAX_VMOS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of vmos that is registered with the driver for
read/write.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VmoId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=28">VmoId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.nfc/nfc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=186)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.nfc/nfc.fidl;l=187">device</a></td>
            <td>
                <code>fuchsia.hardware.nfc/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
