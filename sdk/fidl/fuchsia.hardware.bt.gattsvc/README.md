[TOC]

# fuchsia.hardware.bt.gattsvc


## **PROTOCOLS**

## BtGattNotificationValue {#BtGattNotificationValue}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=87)*

<p>Value change notification callback of the |EnableNotifications| function.</p>

### Callback {#fuchsia.hardware.bt.gattsvc/BtGattNotificationValue.Callback}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## BtGattSvc {#BtGattSvc}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=92)*


### Connect {#fuchsia.hardware.bt.gattsvc/BtGattSvc.Connect}

<p>Connects to and starts characteristic discovery on the remote service.</p>
<p>|status| will contain the result of the characteristic discovery procedure if it was
initiated by |connect|. The service will be ready to receive further requests once this
has been called successfully and the |status| callback has been called with success.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### EnableNotifications {#fuchsia.hardware.bt.gattsvc/BtGattSvc.EnableNotifications}

<p>Enables notifications from the characteristic with the given ID. Returns
<code>ZX_ERR_BAD_STATE</code> if the service has not been started yet.</p>
<p>Returns <code>ZX_ERR_SHOULD_WAIT</code> if this request is already in progress.</p>
<p>The async callback will be called to asynchronously report the result
of this operation.</p>

#### Request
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


#### Response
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

### ReadCharacteristic {#fuchsia.hardware.bt.gattsvc/BtGattSvc.ReadCharacteristic}

<p>Reads the value of the characteristic with the given ID.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
        </tr></table>


#### Response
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

### ReadLongCharacteristic {#fuchsia.hardware.bt.gattsvc/BtGattSvc.ReadLongCharacteristic}

<p>Reads the long value of the characteristic with the given ID.</p>

#### Request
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


#### Response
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

### Stop {#fuchsia.hardware.bt.gattsvc/BtGattSvc.Stop}

<p>Stops this service and unregisters previously registered callbacks.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WriteCharacteristic {#fuchsia.hardware.bt.gattsvc/BtGattSvc.WriteCharacteristic}

<p>Writes a characteristic with the given ID. Automatically handles long writes
if required by the mtu size.</p>

#### Request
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


#### Response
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

### BtGattChr {#BtGattChr}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=70)*

<p>Represents a GATT characteristic.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattChr.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BtGattChr.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#BtGattUuid'>BtGattUuid</a></code>
            </td>
            <td></td>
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
            <td></td>
            <td>No default</td>
        </tr><tr id="BtGattChr.descriptor">
            <td><code>descriptor</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BtGattDescriptor'>BtGattDescriptor</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BtGattDescriptor {#BtGattDescriptor}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=64)*

<p>Represents a GATT characteristic descriptor.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattDescriptor.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#BtGattId'>BtGattId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BtGattDescriptor.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#BtGattUuid'>BtGattUuid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BtGattStatus {#BtGattStatus}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=38)*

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

### BtGattUuid {#BtGattUuid}
*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtGattUuid.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BtGattChrExtProp {#BtGattChrExtProp}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=58)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattChrExtProp.RELIABLE_WRITE">
            <td><code>RELIABLE_WRITE</code></td>
            <td><code>256</code></td>
            <td></td>
        </tr><tr id="BtGattChrExtProp.WRITABLE_AUXILIARIES">
            <td><code>WRITABLE_AUXILIARIES</code></td>
            <td><code>512</code></td>
            <td></td>
        </tr></table>

### BtGattChrPropr {#BtGattChrPropr}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=47)*

<p>Possible values for the characteristic properties bitfield.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattChrPropr.BROADCAST">
            <td><code>BROADCAST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.READ">
            <td><code>READ</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.WRITE_WITHOUT_RESPONSE">
            <td><code>WRITE_WITHOUT_RESPONSE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.WRITE">
            <td><code>WRITE</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.NOTIFY">
            <td><code>NOTIFY</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.INDICATE">
            <td><code>INDICATE</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.AUTHENTICATED_SIGNED_WRITES">
            <td><code>AUTHENTICATED_SIGNED_WRITES</code></td>
            <td><code>64</code></td>
            <td></td>
        </tr><tr id="BtGattChrPropr.EXTENDED_PROPERTIES">
            <td><code>EXTENDED_PROPERTIES</code></td>
            <td><code>128</code></td>
            <td></td>
        </tr></table>

### BtGattErr {#BtGattErr}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=16)*

<p>ATT protocol error codes.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattErr.NO_ERROR">
            <td><code>NO_ERROR</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INVALID_HANDLE">
            <td><code>INVALID_HANDLE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="BtGattErr.READ_NOT_PERMITTED">
            <td><code>READ_NOT_PERMITTED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="BtGattErr.WRITE_NOT_PERMITTED">
            <td><code>WRITE_NOT_PERMITTED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INVALID_PDU">
            <td><code>INVALID_PDU</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INSUFFICIENT_AUTHENTICATION">
            <td><code>INSUFFICIENT_AUTHENTICATION</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="BtGattErr.REQUEST_NOT_SUPPORTED">
            <td><code>REQUEST_NOT_SUPPORTED</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INVALID_OFFSET">
            <td><code>INVALID_OFFSET</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INSUFFICIENT_AUTHORIZATION">
            <td><code>INSUFFICIENT_AUTHORIZATION</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr id="BtGattErr.PREPARE_QUEUE_FULL">
            <td><code>PREPARE_QUEUE_FULL</code></td>
            <td><code>9</code></td>
            <td></td>
        </tr><tr id="BtGattErr.ATTRIBUTE_NOT_FOUND">
            <td><code>ATTRIBUTE_NOT_FOUND</code></td>
            <td><code>10</code></td>
            <td></td>
        </tr><tr id="BtGattErr.ATTRIBUTENOTLONG">
            <td><code>ATTRIBUTENOTLONG</code></td>
            <td><code>11</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INSUFFICIENT_ENCRYPTION_KEY_SIZE">
            <td><code>INSUFFICIENT_ENCRYPTION_KEY_SIZE</code></td>
            <td><code>12</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INVALID_ATTRIBUTE_VALUE_LENGTH">
            <td><code>INVALID_ATTRIBUTE_VALUE_LENGTH</code></td>
            <td><code>13</code></td>
            <td></td>
        </tr><tr id="BtGattErr.UNLIKELY_ERROR">
            <td><code>UNLIKELY_ERROR</code></td>
            <td><code>14</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INSUFFICIENT_ENCRYPTION">
            <td><code>INSUFFICIENT_ENCRYPTION</code></td>
            <td><code>15</code></td>
            <td></td>
        </tr><tr id="BtGattErr.UNSUPPORTED_GROUP_TYPE">
            <td><code>UNSUPPORTED_GROUP_TYPE</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="BtGattErr.INSUFFICIENT_RESOURCES">
            <td><code>INSUFFICIENT_RESOURCES</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr></table>











## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtGattId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.bt.gattsvc/bt-gatt-svc.banjo;l=9">BtGattId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr></table>

