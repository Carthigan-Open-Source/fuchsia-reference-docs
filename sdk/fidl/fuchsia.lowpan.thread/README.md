<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.lowpan.thread



## **PROTOCOLS**

## LegacyJoining {#LegacyJoining}
*Defined in [fuchsia.lowpan.thread/legacy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.thread/legacy.fidl;l=12)*

<p>Protocol for supporting non-standard in-band commissioning protocols.
Only one instance of this protocol may be valid at a time: after the
first request all subsequent requests for this protocol will fail until
the first instance is closed.</p>


### MakeJoinable {#LegacyJoining.MakeJoinable}

<p>Makes the interface joinable for Thread devices that need to use a
non-standard in-band commissioning protocol. It is not used for
standard Thread commissioning.</p>
<p>When this call returns, the interface has been made joinable if
requested.</p>
<p>Subsequent calls to this method will override previous calls.
To force the interface to no longer be joinable immediately, call
this method with a duration of zero seconds and a port of zero (port
is ignored in this case).</p>
<p>This method must only be called when the interface is online
(Specifically, either attaching, attached, or isolated). If the
interface is in any other state, the channel will be closed with
<code>ZX_ERR_BAD_STATE</code>.</p>
<p><code>duration</code> specifies a minimum time the interface should be made
joinable, relative to the time the call is received. It may be rounded
up to the nearest second.</p>
<p><code>port</code> specifies the local port that TCP or UDP commissioning traffic
will be directed to.</p>


#### Request {#LegacyJoining.MakeJoinable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr><tr>
            <td><code>port</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#LegacyJoining.MakeJoinable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













