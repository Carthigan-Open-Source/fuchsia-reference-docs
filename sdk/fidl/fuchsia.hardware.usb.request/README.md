<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.request



## **PROTOCOLS**

## UsbRequestCompleteCallback {#UsbRequestCompleteCallback}
*Defined in [fuchsia.hardware.usb.request/usb-request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.request/usb-request.fidl;l=95)*



### Callback {#UsbRequestCompleteCallback.Callback}



#### Request {#UsbRequestCompleteCallback.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#UsbRequest'>UsbRequest</a></code>
            </td>
        </tr></table>


#### Response {#UsbRequestCompleteCallback.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### UsbHeader  {#UsbHeader data-text="UsbHeader"}
*Defined in [fuchsia.hardware.usb.request/usb-request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.request/usb-request.fidl;l=11)*

<p>Should be set by the requestor.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbHeader.frame">
            <td><code>frame</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Frame number for scheduling isochronous transfers.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbHeader.device_id">
            <td><code>device_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHeader.ep_address">
            <td><code>ep_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>bEndpointAddress from endpoint descriptor.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbHeader.length">
            <td><code>length</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Number of bytes to transfer.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbHeader.send_zlp">
            <td><code>send_zlp</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Send zero length packet if length is multiple of max packet size.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### UsbRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#UsbRequest data-text="UsbRequest"}
*Defined in [fuchsia.hardware.usb.request/usb-request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.request/usb-request.fidl;l=38)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbRequest.header">
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#UsbHeader'>UsbHeader</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.setup">
            <td><code>setup</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.usb.descriptor/'>fuchsia.hardware.usb.descriptor</a>/<a class='link' href='../fuchsia.hardware.usb.descriptor/#UsbSetup'>UsbSetup</a></code>
            </td>
            <td><p>For control transactions.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.vmo_handle">
            <td><code>vmo_handle</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>VMO handle for payload.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.offset">
            <td><code>offset</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Offset of the start of data from first page address of the vmo.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.virt">
            <td><code>virt</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Mapped address of the first page of the vmo.
Add offset to get actual data.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.pmt">
            <td><code>pmt</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.phys">
            <td><code>phys</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>Phys addresses of the payload.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.sg">
            <td><code>sg</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../ddk.hw.physiter/'>ddk.hw.physiter</a>/<a class='link' href='../ddk.hw.physiter/#SgEntry'>SgEntry</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#UsbResponse'>UsbResponse</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.release_frees">
            <td><code>release_frees</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>usb_request_release() frees the request if this is true.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.alloc_size">
            <td><code>alloc_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.cb_on_error_only">
            <td><code>cb_on_error_only</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Set by the requester if the callback should be skipped on successful completion.
This is useful for isochronous requests, where the requester does not care about
most callbacks.
The requester is in charge of keeping track of the order of queued requests and
requeuing silently completed requests.</p>
<p>There may be cases where a request completes out of order. For example, errors
are reported as soon as possible, rather than preserving queue order.
Due to this, the requester may receive additional callbacks on top of those requested.</p>
<p>If the requester receives a callback, they should check the response's
|silent_completions_count| to know how many consecutive requests prior to this one
(in relation to queue order for the endpoint) have completed successfully.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.direct">
            <td><code>direct</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Direct mode -- if set to true, this packet is handled with high priority directly
in interrupt context. It will NOT be safe to block in any callbacks, and all layers
should take the most direct path to route the packet to the requesting driver from
hardware.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.reset">
            <td><code>reset</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, resets an endpoint and does not transfer any data.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbRequest.reset_address">
            <td><code>reset_address</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The address of the endpoint to reset.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### UsbResponse  {#UsbResponse data-text="UsbResponse"}
*Defined in [fuchsia.hardware.usb.request/usb-request.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.request/usb-request.fidl;l=25)*

<p>Response data.
(Filled in by processor before |UsbRequestComplete()| is called)</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbResponse.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Status of transaction.
ZX_ERR_IO_INVALID indicates that the device stalled the transfer.</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbResponse.actual">
            <td><code>actual</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#off'>off</a></code>
            </td>
            <td><p>Number of bytes actually transferred (on success).</p>

</td>
            <td>No default</td>
        </tr><tr id="UsbResponse.silent_completions_count">
            <td><code>silent_completions_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of consecutive requests that were silently completed immediately prior to this
request.
This only needs to be checked if the client has set |cb_on_error_only| on any requests,
otherwise it will always be zero.</p>

</td>
            <td>No default</td>
        </tr>
</table>













