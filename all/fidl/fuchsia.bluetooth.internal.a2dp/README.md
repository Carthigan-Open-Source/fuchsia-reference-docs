<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.internal.a2dp



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.bluetooth.internal.a2dp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.internal.a2dp/controller.fidl;l=17)*

<p>Service provides clients a way to manage the state of media in A2DP.</p>


### Suspend {#Controller.Suspend}

<p>Request to suspend the A2DP media stream.</p>
<p>Any active stream with the specified peer will be suspended. No new streams can
be started with the peer until the <code>token</code> has been closed. It is valid to have multiple
outstanding tokens for a single peer. The restriction on streaming will be uplifted
when all outstanding handles have been closed.</p>
<p>This method will resolve when the <code>token</code> is closed and the server has processed the
close request.</p>
<ul>
<li>request <code>peer_id</code> is the unique identifier of the remote peer whose streaming
connection should be suspended. If no <code>peer_id</code> is provided, all active streams
will be suspended and no new streams can be started.</li>
<li>request <code>token</code> is used to manage the state of the streaming connection. The media
stream will remain suspended as long as the server end of the channel is open.
The streaming restrictions will be removed when <code>token</code> is closed with any
epitaph.</li>
</ul>
<p>If the suspend request cannot be processed due to an internal error, the server will close
the <code>token</code> channel with the zx::Status::INTERNAL signal and the method will resolve.</p>


#### Request {#Controller.Suspend_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a>?</code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StreamSuspender'>StreamSuspender</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Controller.Suspend_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## StreamSuspender {#StreamSuspender}
*Defined in [fuchsia.bluetooth.internal.a2dp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.internal.a2dp/controller.fidl;l=9)*

<p>Represents a hold on a media stream.</p>


### OnSuspended {#StreamSuspender.OnSuspended}

<p>An event produced by the server when the A2DP media stream has been suspended.
This event will only be generated once.</p>




#### Response {#StreamSuspender.OnSuspended_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













