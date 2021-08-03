<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.lowpan.spinel



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=82)*



### Close {#Device.Close}

<p>Close the Spinel connection.</p>
<p>This method will block until the Device has successfully
been put into a closed (preferably low-power) state. An
error may be indicated if a problem was encountered that
may indicate the device did not close cleanly.</p>
<p>Calling this method will always cause this interface to be
closed, even if an error is reported. Thus, the error may
be simply ignored or logged.</p>
<p>Calling this method when the device is already closed
will do nothing.</p>
<p>Possible error codes:</p>
<ul>
<li><code>Error::IO_ERROR</code>: An IO error occurred.</li>
<li><code>Error::UNSPECIFIED</code>: An unspecified error occurred.
See logs for more details.</li>
</ul>


#### Request {#Device.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Close_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Close_Result'>Device_Close_Result</a></code>
            </td>
        </tr></table>

### GetMaxFrameSize {#Device.GetMaxFrameSize}

<p>Fetch the max frame size.</p>
<p>This method may be called at any time. The returned
value is an implementation-specific constant.</p>
<p>@return The size of the largest frame that this implementation
supports being passed into <code>SendFrame()</code>.</p>


#### Request {#Device.GetMaxFrameSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetMaxFrameSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnError {#Device.OnError}

<p>The callback used to indicate that an error has occurred.</p>
<p>If the resulting error caused the device to automatically close,
this is indicated via the <code>did_close</code> argument.</p>




#### Response {#Device.OnError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
        </tr><tr>
            <td><code>did_close</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### OnReadyForSendFrames {#Device.OnReadyForSendFrames}

<p>Increases the number of additional frames that the Device is currently
ready to receive, as a method of outbound flow-control.</p>
<p>The Device uses this callback to regulate the speed at which
outbound frames are sent to it. This callback will be called
periodically to ensure low-latency frame delivery.</p>
<p>When this callback is invoked with a non-zero value, the device
is indicating that it is ready to receive the specified number
of additional frames.</p>
<p>This callback SHOULD NOT be invoked with a value of zero, and if
a zero value is received via this callback it MUST be ignored.</p>
<p>Frames MUST NOT be sent until this callback is first called
with a non-zero value.</p>
<p>A reasonable usage pattern would be for the device to first
invoke this callback with a value of 4, invoking it again with
a value of 2 after every second received outbound frame.</p>
<p>Inbound flow control is similarly accomplished via <code>ReadyToReceiveFrames()</code>.</p>




#### Response {#Device.OnReadyForSendFrames_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>number_of_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### OnReceiveFrame {#Device.OnReceiveFrame}

<p>The callback used to pass incoming Spinel frames to the LoWPAN
host stack.</p>
<p>See <code>ReadyToReceiveFrames()</code> for flow-control considerations.</p>




#### Response {#Device.OnReceiveFrame_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
        </tr></table>

### Open {#Device.Open}

<p>Opens the Spinel connection and performs initialization.</p>
<p>This method will block until the Device is ready to use or
an error has been encountered. If an error is indicated,
the device is still considered closed.</p>
<p>Calling this method will typically induce reset if
supported by the underlying hardware. It may be called
while the device is already open in order to trigger a
reset.</p>
<p>Possible error codes:</p>
<ul>
<li><code>Error::IO_ERROR</code>: An IO error occurred.</li>
<li><code>Error::UNSPECIFIED</code>: An unspecified error occurred.
See logs for more details.</li>
</ul>


#### Request {#Device.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Open_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_Open_Result'>Device_Open_Result</a></code>
            </td>
        </tr></table>

### ReadyToReceiveFrames {#Device.ReadyToReceiveFrames}

<p>Increases the number of additional frames that the caller is
currently ready to receive, as a method of inbound flow-control.</p>
<p>The caller can use this method to regulate the speed at which
inbound frames are handled. This method should be called periodically
to ensure low-latency frame delivery.</p>
<p>Calling this method with a non-zero value indicates to the
receiver that the caller is ready to receive the specified
additional number of frames.</p>
<p>This method SHOULD NOT be called with a value of zero. If the
receiver gets this call with a value of zero, it MUST be ignored.</p>
<p>Frames will not be received until this method is first called
with a non-zero value. Once received, the receiver will limit
the number of subsequent frames emitted via <code>-&gt;OnReceiveFrame()</code>
to the given number of frames.</p>
<p>Calling this method while the device is closed will do nothing.</p>
<p>A reasonable usage pattern would be to first call this method
with a value of 4, calling it again with a value of 2 after
every second received inbound frame.</p>
<p>Outbound flow control is similarly accomplished via <code>-&gt;OnReadyForSendFrames()</code>.</p>


#### Request {#Device.ReadyToReceiveFrames_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>number_of_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SendFrame {#Device.SendFrame}

<p>Sends a Spinel-formatted frame to the device.</p>
<p>Calling this method while the device is closed will cause
the frame to be dropped and <code>-&gt;OnError()</code> to emit <code>Error::CLOSED</code>.</p>
<p>See <code>-&gt;OnReadyForSendFrames()</code> for flow-control considerations.</p>


#### Request {#Device.SendFrame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
        </tr></table>



## DeviceSetup {#DeviceSetup}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=75)*



### SetChannel {#DeviceSetup.SetChannel}



#### Request {#DeviceSetup.SetChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#DeviceSetup.SetChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceSetup_SetChannel_Result'>DeviceSetup_SetChannel_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DeviceSetup_SetChannel_Response  {#DeviceSetup_SetChannel_Response data-text="DeviceSetup_SetChannel_Response"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=78)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_Close_Response  {#Device_Close_Response data-text="Device_Close_Response"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=120)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Device_Open_Response  {#Device_Open_Response data-text="Device_Open_Response"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=99)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.UNSPECIFIED">
            <td><code>UNSPECIFIED</code></td>
            <td><code>1</code></td>
            <td><p>An unspecified error has occurred. This error type should be
avoided unless the use of a more specific error would be misleading.</p>
<p>If this error is emitted, it is expected that a more descriptive error
will be present in the logs.</p>
<p>Run-time Remediation: Close and re-open the device and attempt to use it.
If the error persists, indicate trouble to a higher level and stop.</p>

</td>
        </tr><tr id="Error.OUTBOUND_FRAME_TOO_LARGE">
            <td><code>OUTBOUND_FRAME_TOO_LARGE</code></td>
            <td><code>2</code></td>
            <td><p><code>SendFrame()</code> was called with a frame that was larger than what
<code>GetMaxFrameSize()</code> indicated to be the maximum frame size.</p>
<p>Note that <code>MAX_FRAME_SIZE</code> indicates the largest frame size supported
by this protocol, whereas <code>GetMaxFrameSize()</code> returns the largest
frame size supported by the Device.</p>
<p>This error typically indicates a bug or logic-error in the use of the
<code>fuchsia.lowpan.spinel::Device</code> protocol.</p>
<p>This error is only emitted via <code>-&gt;OnError()</code>.</p>

</td>
        </tr><tr id="Error.INBOUND_FRAME_TOO_LARGE">
            <td><code>INBOUND_FRAME_TOO_LARGE</code></td>
            <td><code>3</code></td>
            <td><p>The remote device tried to send us a frame that was too large.</p>
<p>This error typically indicates either frame corruption or a
misconfiguration of some sort.</p>
<p>Run-time Remediation: The device should be reset and re-initialized.</p>
<p>This error is only emitted via <code>-&gt;OnError()</code>.</p>

</td>
        </tr><tr id="Error.INBOUND_FRAME_CORRUPT">
            <td><code>INBOUND_FRAME_CORRUPT</code></td>
            <td><code>4</code></td>
            <td><p>Garbage-bytes/corruption detected on inbound frame.</p>
<p>This error typically indicates that the connection between
the host and the Spinel device is unreliable. This may be caused
by hardware problems or implementation bugs.</p>
<p>Run-time Remediation: The device should be reset (by sending a
spinel reset frame or by closing and re-opening) and then
re-initialized.</p>
<p>This error is only emitted via <code>-&gt;OnError()</code>.</p>

</td>
        </tr><tr id="Error.IO_ERROR">
            <td><code>IO_ERROR</code></td>
            <td><code>5</code></td>
            <td><p>An I/O error has occurred.</p>
<p>When this error is encountered, the device automatically closes.</p>
<p>Run-time Remediation: Re-open the device and attempt to use it. If
the error persists, indicate trouble to a higher level (for example,
presenting a UI message indicating a malfunction) and stop.</p>

</td>
        </tr><tr id="Error.CLOSED">
            <td><code>CLOSED</code></td>
            <td><code>6</code></td>
            <td><p>This operation cannot be performed while the Spinel device is closed.</p>
<p>This error typically indicates a bug or logic-error in the use of the
<code>fuchsia.lowpan.spinel::Device</code> protocol.</p>
<p>This error is only emitted via <code>-&gt;OnError()</code>.</p>

</td>
        </tr></table>





## **UNIONS**

### DeviceSetup_SetChannel_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceSetup_SetChannel_Result data-text="DeviceSetup_SetChannel_Result"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceSetup_SetChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceSetup_SetChannel_Response'>DeviceSetup_SetChannel_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceSetup_SetChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_Close_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Close_Result data-text="Device_Close_Result"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=120)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_Close_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Close_Response'>Device_Close_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Close_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Device_Open_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Device_Open_Result data-text="Device_Open_Result"}
*Defined in [fuchsia.lowpan.spinel/spinel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_Open_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_Open_Response'>Device_Open_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Device_Open_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FRAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan.spinel/spinel.fidl;l=7">MAX_FRAME_SIZE</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



