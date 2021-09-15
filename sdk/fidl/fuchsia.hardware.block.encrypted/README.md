<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.block.encrypted



## **PROTOCOLS**

## DeviceManager {#DeviceManager}
*Defined in [fuchsia.hardware.block.encrypted/devicemanager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.encrypted/devicemanager.fidl;l=20)*

<p>An interface to the zxcrypt driver, as bound to a single block device with
a zxcrypt superblock.  zxcrypt devices are encrypted, and before their
plaintext contents can be accessed, they must be unsealed with a key.
This protocol allows the caller to make requests to unseal the device (by
providing the appropriate key) and to seal the device (rendering its
contents inaccessible).</p>


### Format {#DeviceManager.Format}

<p>Formats the device, destroying any previously-secured data.  A new data
key is generated and wrapped with the provided <code>key</code> into key slot <code>slot</code>,
Returns <code>ZX_ERR_BAD_STATE</code> if the device is not currently sealed.
Returns <code>ZX_OK</code> on success.</p>


#### Request {#DeviceManager.Format_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
        </tr><tr>
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#DeviceManager.Format_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Seal {#DeviceManager.Seal}

<p>Seals the device, causing any previously-created child zxcrypt Device to
be removed some time later.  (Someday we'd like this to only return once
the unsealed child device is removed, but that's not straightforward today.)
Returns <code>ZX_ERR_BAD_STATE</code> if the device is already sealed.
Returns <code>ZX_OK</code> on success.</p>


#### Request {#DeviceManager.Seal_Request}
&lt;EMPTY&gt;


#### Response {#DeviceManager.Seal_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Shred {#DeviceManager.Shred}

<p>Shreds the device, permanently overwriting the keys that would allow
<code>Unseal()</code>ing the device again in the future.  This call does <em>not</em>
impact the current sealed/unsealed state of the device -- if currently
unsealed, the device will remain in that state until <code>Seal()</code> is called
or the device is unbound.
Returns <code>ZX_OK</code> on success.
Returns other errors if operations on the underlying block device return errors.</p>


#### Request {#DeviceManager.Shred_Request}
&lt;EMPTY&gt;


#### Response {#DeviceManager.Shred_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Unseal {#DeviceManager.Unseal}

<p>Attempts to unseal the device by using the provided master key to unwrap
the data key wrapped in the specified key slot.  If the key provided was
the correct key for this slot, then the device node responding to this
protocol will create an unsealed zxcrypt device as a child of itself in
the device tree before returning success.
Returns <code>ZX_ERR_INVALID_ARGS</code> if <code>slot</code> is invalid.
Returns <code>ZX_ERR_BAD_STATE</code> and keeps the device open if the device is already unsealed.
Returns other errors if operations on the underlying block device return errors.
Returns <code>ZX_OK</code> on success.</p>


#### Request {#DeviceManager.Unseal_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
        </tr><tr>
            <td><code>slot</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#DeviceManager.Unseal_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_KEY_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.block.encrypted/devicemanager.fidl;l=11">MAX_KEY_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>We require simple layout to use the simple C bindings, and simple layout
requires that we have non-maximal length bounds, so give some excessively
large key length here so we can use the simple layout.</p>

</td>
        </tr>
    
</table>



