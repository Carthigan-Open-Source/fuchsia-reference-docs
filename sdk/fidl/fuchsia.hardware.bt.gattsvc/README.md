<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.bt.gattsvc



## **PROTOCOLS**

## BtGattNotificationValue {#BtGattNotificationValue}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=88)*

<p>Value change notification callback of the |EnableNotifications| function.</p>


### Callback {#BtGattNotificationValue.Callback}



#### Request {#BtGattNotificationValue.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#BtGattNotificationValue.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## BtGattSvc {#BtGattSvc}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=98)*



### Connect {#BtGattSvc.Connect}

<p>Connects to and starts characteristic discovery on the remote service.</p>
<p>|status| will contain the result of the characteristic discovery procedure if it was
initiated by |connect|. The service will be ready to receive further requests once this
has been called successfully and the |status| callback has been called with success.</p>


#### Request {#BtGattSvc.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BtGattSvc.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BtGattStatus'>BtGattStatus</a></code>
            </td>
        </tr><tr>
            <td><code>characteristic</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BtGattChr'>BtGattChr</a>&gt;</code>
            </td>
        </tr></table>

### EnableNotifications {#BtGattSvc.EnableNotifications}

<p>Enables notifications from the characteristic with the given ID. Returns
<code>ZX_ERR_BAD_STATE</code> if the service has not been started yet.</p>
<p>Returns <code>ZX_ERR_SHOULD_WAIT</code> if this request is already in progress.</p>
<p>The async callback will be called to asynchronously report the result
of this operation.</p>


#### Request {#BtGattSvc.EnableNotifications_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>value_cb</code></td>
            <td>
                <code><a class='link' href='#BtGattNotificationValue'>BtGattNotificationValue</a></code>
            </td>
        </tr></table>


#### Response {#BtGattSvc.EnableNotifications_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BtGattStatus'>BtGattStatus</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr></table>

### ReadCharacteristic {#BtGattSvc.ReadCharacteristic}

<p>Reads the value of the characteristic with the given ID.</p>


#### Request {#BtGattSvc.ReadCharacteristic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr></table>


#### Response {#BtGattSvc.ReadCharacteristic_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BtGattStatus'>BtGattStatus</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### ReadLongCharacteristic {#BtGattSvc.ReadLongCharacteristic}

<p>Reads the long value of the characteristic with the given ID.</p>


#### Request {#BtGattSvc.ReadLongCharacteristic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>max_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#BtGattSvc.ReadLongCharacteristic_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BtGattStatus'>BtGattStatus</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>

### Stop {#BtGattSvc.Stop}

<p>Stops this service and unregisters previously registered callbacks.</p>


#### Request {#BtGattSvc.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BtGattSvc.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WriteCharacteristic {#BtGattSvc.WriteCharacteristic}

<p>Writes a characteristic with the given ID. Automatically handles long writes
if required by the mtu size.</p>


#### Request {#BtGattSvc.WriteCharacteristic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr><tr>
            <td><code>buf</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#BtGattSvc.WriteCharacteristic_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BtGattStatus'>BtGattStatus</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BtGattChr  {#BtGattChr data-text="BtGattChr"}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=69)*

<p>Represents a GATT characteristic.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattChr.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtGattChr.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#BtGattUuid'>BtGattUuid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtGattChr.properties">
            <td><code>properties</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The bitmask of characteristic properties. The |extended_properties| field
is populated if the &quot;Characteristic Extended Properties&quot; descriptor is
present.</p>
<p>See enums |BtGattChrProp| and |BtGattChrExtProp| for possible bit values.</p>

</td>
            <td>No default</td>
        </tr><tr id="BtGattChr.extended_properties">
            <td><code>extended_properties</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtGattChr.descriptor">
            <td><code>descriptor</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BtGattDescriptor'>BtGattDescriptor</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BtGattDescriptor  {#BtGattDescriptor data-text="BtGattDescriptor"}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=63)*

<p>Represents a GATT characteristic descriptor.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattDescriptor.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtGattDescriptor.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#BtGattUuid'>BtGattUuid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### BtGattStatus  {#BtGattStatus data-text="BtGattStatus"}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=37)*

<p>Represents the status of a GATT operation.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattStatus.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Represents errors reported by the host (i.e. not over ATT).</p>

</td>
            <td>No default</td>
        </tr><tr id="BtGattStatus.att_ecode">
            <td><code>att_ecode</code></td>
            <td>
                <code><a class='link' href='#BtGattErr'>BtGattErr</a></code>
            </td>
            <td><p>ATT protocol error.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BtGattUuid  {#BtGattUuid data-text="BtGattUuid"}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattUuid.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BtGattChrExtProp [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtGattChrExtProp}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=57)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattChrExtProp.RELIABLE_WRITE">
            <td><code>RELIABLE_WRITE</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrExtProp.WRITABLE_AUXILIARIES">
            <td><code>WRITABLE_AUXILIARIES</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr></table>

### BtGattChrPropr [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtGattChrPropr}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=46)*

<p>Possible values for the characteristic properties bitfield.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattChrPropr.BROADCAST">
            <td><code>BROADCAST</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.READ">
            <td><code>READ</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.WRITE_WITHOUT_RESPONSE">
            <td><code>WRITE_WITHOUT_RESPONSE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.WRITE">
            <td><code>WRITE</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.NOTIFY">
            <td><code>NOTIFY</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.INDICATE">
            <td><code>INDICATE</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.AUTHENTICATED_SIGNED_WRITES">
            <td><code>AUTHENTICATED_SIGNED_WRITES</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="BtGattChrPropr.EXTENDED_PROPERTIES">
            <td><code>EXTENDED_PROPERTIES</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr></table>

### BtGattErr [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtGattErr}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=15)*

<p>ATT protocol error codes.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattErr.NO_ERROR">
            <td><code>NO_ERROR</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INVALID_HANDLE">
            <td><code>INVALID_HANDLE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.READ_NOT_PERMITTED">
            <td><code>READ_NOT_PERMITTED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.WRITE_NOT_PERMITTED">
            <td><code>WRITE_NOT_PERMITTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INVALID_PDU">
            <td><code>INVALID_PDU</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INSUFFICIENT_AUTHENTICATION">
            <td><code>INSUFFICIENT_AUTHENTICATION</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.REQUEST_NOT_SUPPORTED">
            <td><code>REQUEST_NOT_SUPPORTED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INVALID_OFFSET">
            <td><code>INVALID_OFFSET</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INSUFFICIENT_AUTHORIZATION">
            <td><code>INSUFFICIENT_AUTHORIZATION</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.PREPARE_QUEUE_FULL">
            <td><code>PREPARE_QUEUE_FULL</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.ATTRIBUTE_NOT_FOUND">
            <td><code>ATTRIBUTE_NOT_FOUND</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.ATTRIBUTENOTLONG">
            <td><code>ATTRIBUTENOTLONG</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INSUFFICIENT_ENCRYPTION_KEY_SIZE">
            <td><code>INSUFFICIENT_ENCRYPTION_KEY_SIZE</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INVALID_ATTRIBUTE_VALUE_LENGTH">
            <td><code>INVALID_ATTRIBUTE_VALUE_LENGTH</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.UNLIKELY_ERROR">
            <td><code>UNLIKELY_ERROR</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INSUFFICIENT_ENCRYPTION">
            <td><code>INSUFFICIENT_ENCRYPTION</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.UNSUPPORTED_GROUP_TYPE">
            <td><code>UNSUPPORTED_GROUP_TYPE</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="BtGattErr.INSUFFICIENT_RESOURCES">
            <td><code>INSUFFICIENT_RESOURCES</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr></table>











## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.fidl;l=8">BtGattId</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr></table>

