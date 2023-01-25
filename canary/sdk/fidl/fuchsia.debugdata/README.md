<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.debugdata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Publisher {#Publisher}
*Defined in [fuchsia.debugdata/publisher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.debugdata/publisher.fidl;l=13)*
<p>Publisher defines the interface for publishing instrumentation data.</p>


### Publish {#Publisher.Publish}

<p>The program runtime sends a string naming a <code>data_sink</code> and transfers
the handle to a VMO containing the <code>data</code> it wants published
there.  The <code>data_sink</code> string identifies a type of data, and the
VMO's object name can specifically identify the data set in this VMO.
The ZX_PROP_VMO_CONTENT_SIZE property should be set on the VMO to
indicate the precise size of the data in case that is not whole pages;
however, leaving it unset (i.e. 0) is acceptable when the whole-page
size of the VMO is the intended size of dump. Code instrumentation
runtimes use this to deliver large binary trace results. In such cases,
the client can resize the VMO and should use the <code>vmo_token</code> handle to
signal when the VMO is ready for processing by the recipient.  The
receiver will not process the VMO until the peer of <code>vmo_token</code> handle
is closed. Therefore, the client should retain the peer handle until
it has completed all writes to the VMO.</p>



#### Request {#Publisher.Publish_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data_sink</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr>
</table>








